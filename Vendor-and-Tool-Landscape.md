# Vendor & Tool Landscape

[Source page](https://github.com/OpenHATOS/EEP/wiki/Vendor-and-Tool-Landscape) in `OpenHATOS/EEP.wiki` at revision `02393ca68c3482d794129f4491f102f0dd2589a3`.

Large enterprises typically deploy a commercial **EPP/EDR/XDR** platform as their primary endpoint defense, often complemented by specialized open-source or gateway tools for Linux workloads, containers, forensic triage, and mail/file scanning.

---

## Commercial Enterprise Platforms

### 1. CrowdStrike Falcon
* **Category:** Cloud-native EPP / EDR / XDR / MDR
* **Architecture:** Single lightweight **Falcon Sensor** agent (Windows, macOS, Linux, containers) streaming telemetry to the cloud-scale **Threat Graph** (graph database + AI/ML correlating indicators globally).
* **Signature Capabilities:**
  * **Indicators of Attack (IOAs):** Focuses on adversary *behavior and intent* (e.g., credential dumping, suspicious parent-child process trees) rather than static file hashes.
  * **Modular Platform:** One agent enables *Falcon Prevent* (NGAV), *Falcon Insight* (EDR/XDR), *Falcon Identity Protection* (Active Directory / lateral movement), *Falcon Cloud Security* (CNAPP), *Falcon Fusion* (SOAR automation), and *Falcon OverWatch* (24/7 human threat hunting).
  * **Real Time Response (RTR):** Remote administrative shell for live investigation, script execution, and remediation, paired with one-click **Host Containment**.

### 2. SentinelOne Singularity Endpoint
* **Category:** Autonomous EPP / EDR / XDR
* **Architecture:** On-agent behavioral and static AI engines capable of making real-time prevention and remediation decisions locally—even when endpoints are completely offline.
* **Signature Capabilities:**
  * **Storyline®:** Assigns a unique tracking ID to every related chain of OS events (processes, threads, files, registry, network), automatically assembling an end-to-end attack narrative.
  * **Autonomous Remediation:** Machine-speed process termination, quarantine, and network isolation without waiting for cloud round-trips or human analysts.
  * **Autonomous Rollback:** Tracks every system modification linked to a malicious Storyline and leverages protected shadow copies/snapshots to restore encrypted files and registry keys to their pre-infection state.

### 3. Huntress Managed EDR
* **Category:** Managed EDR / MDR (widely used by mid-market enterprises and MSPs, alongside or augmenting existing AV)
* **Architecture:** Lightweight endpoint agent backed by a 24/7 human-led Security Operations Center (ThreatOps/SOC) that validates detections before escalating.
* **Signature Capabilities:**
  * **Persistent Footholds:** Systematically audits autoruns, scheduled tasks, services, and registry persistence mechanisms to catch attackers dwelling in the environment.
  * **Process Insights:** Continuous behavioral telemetry tracing process lineages and living-off-the-land tool abuse.
  * **Ransomware Canaries:** Places hidden, randomly named decoy files in high-value user directories; any modification or rename trips an immediate high-confidence encryption alert and triggers managed host isolation.
  * **Assisted Remediation:** Delivers human-vetted incident reports with one-click remediation plans to minimize false positives.

### 4. Microsoft Defender for Endpoint (MDE)
* **Category:** Integrated OS-native EPP / EDR / XDR
* **Architecture:** Deeply embedded in Windows (with cross-platform agents for Linux, macOS, iOS, and Android) and unified under Microsoft Defender XDR.
* **Signature Capabilities:**
  * **Attack Surface Reduction (ASR) Rules:** Proactive behavioral policies (Audit, Warn, or Block) that block risky patterns such as Office apps spawning child processes, credential stealing from LSASS, or obfuscated scripts.
  * **Threat & Vulnerability Management (TVM):** Continuous, risk-based software inventory and misconfiguration scanning prioritized against active in-the-wild exploits.
  * **Advanced Hunting:** Kusto Query Language (KQL) interface for querying historical endpoint, identity, and email telemetry.
  * **Live Response & Automated Investigation (AIR):** Remote interactive shell plus automated playbook-driven triage and remediation.

### 5. Palo Alto Networks Cortex XDR
* **Category:** Native Cross-Domain XDR
* **Architecture:** Unified lightweight agent combining NGAV, EDR, host firewall, device control, and disk encryption, natively stitched with Palo Alto NGFW network telemetry, cloud workloads, and identity providers.
* **Signature Capabilities:**
  * **Cross-Layer Root-Cause Analysis:** Reconstructs attack chains across both network and endpoint data to eliminate blind spots.
  * **Behavioral Analytics & Automated Playbooks:** ML-based anomaly detection paired with automated containment scripts.

### 6. Sophos Intercept X
* **Category:** Prevention-first EPP / EDR / MDR
* **Architecture:** Cloud-managed via Sophos Central with synchronized telemetry sharing across Sophos firewalls and endpoints.
* **Signature Capabilities:**
  * **Deep Learning Neural Network:** Pre-execution static analysis trained on hundreds of millions of samples to detect unknown/zero-day files.
  * **CryptoGuard Anti-Ransomware:** Runtime detection of unauthorized file encryption with automatic rollback of affected files.
  * **Anti-Exploit Engine:** Blocks exploit techniques (credential theft, memory spraying, browser exploits) rather than just payloads.

### 7. Broadcom Carbon Black Endpoint
* **Category:** Continuous Telemetry EDR & Application Control
* **Architecture:** Consolidated cloud-native agent focused on unfiltered endpoint recording and strict execution control.
* **Signature Capabilities:**
  * **Continuous Event Recording:** Acts as a forensic "system of record" for deep threat hunting and MITRE ATT&CK watchlists.
  * **App Control (Allowlisting):** Positive security model ("deny by default") allowing only explicitly trusted binaries—heavily used on locked-down servers, POS terminals, ATMs, and regulated/air-gapped systems.

---

## Open-Source & Self-Hosted Security Tools

Enterprises rarely replace a full commercial EDR with a single open-source tool; instead, they compose specialized open-source components into a defense-in-depth stack.

### 1. ClamAV
* **Role:** Open-source (GPLv2) antivirus scanning engine maintained by Cisco Talos.
* **Architecture:** Shared engine (`libclamav`), multi-threaded memory-resident daemon (`clamd`), CLI scanner (`clamscan`), updater (`freshclam`), and Linux on-access scanner (`ClamOnAcc`).
* **Strengths:** Deep file decomposition/unpacking (ZIP, RAR, OLE2, PDF, HTML/JS normalization), broad signature formats (hashes, hex/body patterns, boolean logical rules, sandboxed **bytecode** `.cbc` routines), and native **YARA** rule support (with subset limitations: no external modules, no global/private rules, max 64 strings per rule).
* **Enterprise Limitations:** Strictly a file/gateway/mail scanner. It does **not** perform behavioral process monitoring, memory injection detection, lateral movement tracking, or automated incident response.

### 2. Wazuh
* **Role:** All-in-one self-hosted SIEM + XDR + Compliance platform (GPLv2, evolved from OSSEC).
* **Capabilities:** File Integrity Monitoring (FIM), Rootkit detection, Security Configuration Assessment (SCA), CVE vulnerability detection, log collection, active response scripts, and out-of-the-box compliance dashboards (PCI-DSS, HIPAA, GDPR, NIST).

### 3. osquery (with FleetDM)
* **Role:** Cross-platform endpoint visibility and state inspection (Apache 2.0, created by Meta).
* **Capabilities:** Exposes OS state (processes, kernel modules, open sockets, startup items, installed packages) as SQL tables. Paired with **FleetDM**, teams run scheduled and ad-hoc queries across thousands of hosts for inventory, compliance, and threat hunting. Not an inline blocking EDR on its own.

### 4. Falco (and Cilium Tetragon)
* **Role:** Cloud-native and Linux runtime security (CNCF / Apache 2.0).
* **Capabilities:** Uses **eBPF** to observe Linux kernel syscalls with Kubernetes/container awareness, alerting on (or, with Tetragon, enforcing against) anomalous runtime behavior such as shells spawned inside containers or sensitive file reads.

### 5. Velociraptor
* **Role:** High-speed Digital Forensics and Incident Response (DFIR) and fleet hunting (AGPLv3).
* **Capabilities:** Uses **Velociraptor Query Language (VQL)** to collect deep forensic artifacts (NTFS/MFT, registry hives, memory dumps, browser history) across an entire fleet in minutes during active incident response.

### 6. Elastic Defend (Elastic Security)
* **Role:** Unified SIEM + Endpoint Security built on the Elastic Stack.
* **Capabilities:** Rich host telemetry via Elastic Agent with fast search and visualization in Kibana. Core telemetry is available in free/basic tiers, while advanced automated prevention (malware/ransomware blocking, behavioral ML) requires paid commercial tiers.

---

## Comparison Matrix

| Tool | Primary Category | License / Model | Offline Prevention | Behavioral EDR | Ransomware Rollback | Remote Shell / DFIR | Primary Sweet Spot |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CrowdStrike Falcon** | EPP / EDR / XDR | Commercial | Yes (local ML/IOA) | Best-in-class | Limited / Remediation | Yes (RTR) | Large enterprises, cloud-scale threat graph & MDR |
| **SentinelOne Singularity** | Autonomous EPP / EDR | Commercial | Strong (on-agent AI) | Best-in-class (Storyline) | Yes (Automated) | Yes | High-autonomy prevention & instant ransomware recovery |
| **Huntress** | Managed EDR / MDR | Commercial | Complementary | Yes (Process Insights) | Canary + Isolation | SOC-managed | 24/7 human-vetted persistence & ransomware defense |
| **Microsoft Defender (MDE)** | OS-Native EPP / XDR | Commercial | Yes | Best-in-class | Controlled Folder Access | Yes (Live Response) | Windows-heavy enterprises, ASR hardening & TVM |
| **Palo Alto Cortex XDR** | Cross-Domain XDR | Commercial | Yes | Strong | Remediation | Yes | Unified network (NGFW) + endpoint + cloud SOCs |
| **Sophos Intercept X** | EPP / EDR | Commercial | Strong (Deep Learning) | Strong | Yes (CryptoGuard) | Yes | Out-of-the-box prevention & anti-ransomware |
| **Carbon Black** | EDR & App Control | Commercial | Yes | Strong | Remediation | Yes | Strict application allowlisting & unfiltered telemetry |
| **ClamAV** | Antivirus Scanner | Open Source (GPLv2) | Yes (Signatures) | No | No | No | Mail gateways, file-upload scanning, Linux AV |
| **Wazuh** | SIEM / XDR / FIM | Open Source (GPLv2) | Active Response | Log/FIM-based | No | Limited | Self-hosted SIEM, compliance, FIM & vulnerability checks |
| **osquery** | Host Telemetry / Inventory | Open Source (Apache 2.0) | No | Query-based | No | Query-only | Fleet-wide SQL visibility & configuration auditing |
| **Falco** | Runtime Security | Open Source (Apache 2.0) | Alerting (Tetragon enforces) | Syscall-based (eBPF) | No | No | Linux servers, Docker containers & Kubernetes |
| **Velociraptor** | DFIR & Hunting | Open Source (AGPLv3) | No | Artifact hunting | No | Best-in-class (VQL) | Deep forensic collection & rapid incident response |
