# OS Telemetry & Agent Architecture

[Source page](https://github.com/OpenHATOS/EEP/wiki/OS-Telemetry-and-Agent-Architecture) in `OpenHATOS/EEP.wiki` at revision `02393ca68c3482d794129f4491f102f0dd2589a3`.

An enterprise endpoint agent must simultaneously achieve **deep system visibility**, **low resource overhead**, **tamper resistance**, and **operating system stability**. Understanding how modern agents hook into Windows, Linux, and macOS reveals the core engineering trade-offs behind EPP/EDR design.

---

## 1. Operating System Telemetry & Enforcement Hooks

| Operating System | Primary Observability / Telemetry | Inline Blocking / Enforcement |
| :--- | :--- | :--- |
| **Windows** | **ETW** (Event Tracing for Windows), **AMSI**, Kernel Callbacks, **WESP** (User-Mode) | **Filesystem Minifilter Drivers** (`FltMgr`), **WFP** (Windows Filtering Platform), **AMSI**, **ELAM** |
| **Linux** | **eBPF** (Tracepoints, Kprobes, Raw Syscalls), `auditd` (legacy) | **eBPF LSM** (Linux Security Modules), **`fanotify`** (Permission Events), Netfilter / XDP |
| **macOS** | **Endpoint Security Framework (ESF)**, Unified Logging System (ULS), TCC monitoring | **Endpoint Security Framework (ESF)** (`AUTH` events), Network Extensions |

### Windows
* **ETW (Event Tracing for Windows):** High-performance kernel and user-mode tracing facility. EDRs subscribe to providers such as `Microsoft-Windows-Kernel-Process`, `Microsoft-Windows-Kernel-Network`, `Microsoft-Windows-Threat-Intelligence` (ETW-TI, restricted to Early Launch Anti-Malware / Protected Process Light consumers), and PowerShell/CLR providers.
* **Filesystem Minifilter Drivers (`FltMgr.sys`):** Kernel drivers that intercept file I/O synchronously before operations commit to disk—enabling on-access malware scanning, ransomware blocking, and file integrity protection.
* **AMSI (Antimalware Scan Interface):** User-mode API allowing script hosts (PowerShell, VBScript, JScript, Office VBA, .NET) to send de-obfuscated in-memory payloads to the registered security engine right before execution.
* **WFP (Windows Filtering Platform):** Used for host-based firewalling, network telemetry, and enforcing **Network Host Isolation** during containment.
* **ELAM & PPL:** *Early Launch Anti-Malware* drivers start before other third-party drivers to block rootkits; *Protected Process Light* prevents even local administrators or malware from terminating or injecting into the EDR service.

### Linux
* **eBPF (Extended Berkeley Packet Filter):** The modern standard for Linux EDR and cloud-native security (used by Falco, Cilium Tetragon, Microsoft Defender, CrowdStrike). Sandboxed bytecode programs attach to kernel tracepoints, kprobes, and **LSM hooks** (`BPF_PROG_TYPE_LSM`) after passing a strict in-kernel static verifier that guarantees memory safety and bounded execution—eliminating the kernel-panic risks of traditional Loadable Kernel Modules (LKMs).
* **`fanotify` (File Access Notification):** Kernel subsystem supporting synchronous *permission events* (`FAN_OPEN_PERM`, `FAN_OPEN_EXEC_PERM`). The kernel pauses file execution or access until the userspace security daemon returns an allow/deny verdict (used by ClamOnAcc and Linux AV/EDR agents).
* **`auditd`:** Legacy Linux Audit subsystem still used for compliance logging, though largely superseded by eBPF for high-throughput EDR due to lower overhead and richer container/namespace context.

### macOS
* **Endpoint Security Framework (ESF):** Apple deprecated third-party Kernel Extensions (KEXTs) in favor of ESF—a supported C API running in user space (as a System Extension). ESF delivers structured `NOTIFY` (observability) and `AUTH` (inline allow/deny) events for process `exec`/`fork`, file writes, mounts, signals, and code-signing checks.
* **TCC & ULS:** Security agents also monitor *Transparency, Consent, and Control (TCC)* databases for privacy-bypass attempts and ingest *Unified Logging System* streams for authentication and system context.

---

## 2. The Post-2024 Shift: Kernel Resiliency & User-Mode Security

Historically, Windows EPP/EDR vendors ran significant detection and parsing logic inside **Ring 0 (kernel mode)** to guarantee visibility and prevent tampering. The July 2024 global CrowdStrike outage—where a malformed content update parsed by a kernel driver crashed ~8.5 million Windows systems—marked an architectural turning point for the industry:

1. **Windows Endpoint Security Platform (WESP) & Windows Resiliency Initiative:** Microsoft accelerated the shift of third-party security engines **out of the Windows kernel** into protected user-mode processes backed by OS-provided security APIs for file, process, registry, and object monitoring.
2. **Verified Sandboxed Execution (eBPF / LSM Model):** Both Linux (eBPF + LSM) and Windows (`ebpf-for-windows` with static verification) demonstrate that high-speed kernel telemetry and enforcement do not require unchecked Ring 0 native code.
3. **Staged Content & Sensor Rollouts:** Enterprises now treat security sensor and rule/content updates like production software deployments—requiring canary rings, N-1 / N-2 version pinning, cryptographic signing, and automated crash-loop rollback.

---

## 3. Enterprise Agent Design Imperatives

* **Single Unified Lightweight Agent:** Enterprises strongly reject "agent bloat" (running separate agents for AV, EDR, FIM, vulnerability scanning, and DLP). Leading platforms deploy a single modular sensor targeting minimal steady-state CPU (<1–2%) and memory footprint, with configurable throttling during full scans.
* **Offline Autonomy:** Laptops, air-gapped networks, and field devices frequently lose internet connectivity. Prevention (ML models, behavioral rules, ransomware blocking) must execute locally on the endpoint, buffering telemetry locally until connectivity resumes.
* **Tamper Protection (Self-Defense):** Attackers routinely attempt to disable security agents first (BYOVD — Bring Your Own Vulnerable Driver, service stops, registry edits). Enterprise agents enforce self-defense via OS process protection (PPL on Windows, SIP/System Extensions on macOS, LSM/immutable configs on Linux) and require time-bound, console-issued uninstall tokens.
* **Zero-Reboot Deployment & Upgrades:** Large server fleets and workstations cannot tolerate frequent reboots; modern sensors install, enable modules, and update detection logic dynamically without restarting the OS.
