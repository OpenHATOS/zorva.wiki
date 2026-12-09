# Core Capabilities & Detection Techniques

[Source page](https://github.com/OpenHATOS/EEP/wiki/Core-Capabilities-and-Detection-Techniques) in `OpenHATOS/EEP.wiki` at revision `02393ca68c3482d794129f4491f102f0dd2589a3`.

Enterprise endpoint protection platforms layer multiple defensive controls across the entire cyber kill chain—from pre-execution prevention and attack-surface hardening to post-compromise detection, containment, and recovery.

---

## 1. Pre-Execution & Runtime Prevention (EPP / NGAV)

### Static & Signature-Based Scanning
* **Cryptographic Hashes & Byte Patterns:** Fast exact-match lookups (MD5/SHA-256, PE section hashes) and wildcard byte-sequence rules (e.g., ClamAV `.hdb`/`.ndb`/`.ldb`). Effective for known commodity malware with near-zero false positives, but brittle against polymorphic or freshly compiled binaries.
* **File Decomposition & Normalization:** Unpacking nested archives (ZIP, RAR, TAR, OLE2, PDF) with decompression-bomb protection and normalizing obfuscated HTML/JS/text prior to scanning.
* **YARA & Sandboxed Bytecode:** Flexible rule engines (YARA) and sandboxed bytecode routines (e.g., ClamAV `.cbc`) for matching complex malware families and unpacker patterns.

### Next-Gen AI / Machine Learning (Pre-Execution)
* **Static ML / Deep Learning Models:** Analyze hundreds of structural file features (PE headers, entropy, import tables, section characteristics, certificate validity) in milliseconds before execution to classify unknown or zero-day binaries without daily signature updates (used by CrowdStrike, SentinelOne, Sophos Deep Learning).

### Exploit & Memory Protection
* **Anti-Exploit Controls:** Detect and block exploitation techniques rather than specific payloads—stopping ROP chains, heap spraying, process hollowing, reflective DLL injection, and credential dumping from sensitive processes (such as Windows `lsass.exe`).
* **Script & In-Memory Inspection:** Intercepting de-obfuscated scripts (PowerShell, VBScript, JScript, Office VBA macros, .NET assemblies) at runtime via interfaces like Windows **AMSI** to catch fileless malware that never touches disk.

### Attack Surface Reduction (ASR) & System Hardening
* **Behavioral Block Policies:** Proactive rules (pioneered in Microsoft Defender ASR) that block high-risk legitimate software abuse, such as Microsoft Office spawning child processes, untrusted executables running from removable media, or scripts launching obfuscated payloads.
* **Application Control (Allowlisting):** A "default-deny" positive security model (e.g., Carbon Black App Control, Windows WDAC/AppLocker) that permits only cryptographically signed or approved binaries—critical for servers, POS terminals, and regulated environments.
* **Device / USB Control:** Granular policies restricting removable storage, Bluetooth, and peripheral devices (read-only, encrypted-only, or block by vendor/device ID) to prevent data exfiltration and BadUSB attacks.
* **Host Firewall & Web/DNS Filtering:** Managing local firewall rules centrally and blocking outbound connections to known command-and-control (C2) domains, phishing URLs, and malicious IP addresses.

---

## 2. Detection, Telemetry & Behavioral Analytics (EDR)

### Indicators of Compromise (IOCs) vs. Indicators of Attack (IOAs)
* **IOCs** are forensic artifacts observed *after* an intrusion (file hashes, C2 IPs, registry keys).
* **IOAs** (championed by CrowdStrike and modern EDRs) track *real-time behavioral sequences and intent* regardless of the binary used—for example, a web server process (`w3wp.exe` or `nginx`) spawning a command shell that performs network reconnaissance and archives sensitive directories.

### Attack Storyline & Process Tree Correlation
* Rather than flooding analysts with thousands of isolated log events, modern EDRs stitch related events (parent/child process lineage, thread injections, file writes, registry edits, DNS lookups, network sockets) into a single correlated **Attack Story** (e.g., SentinelOne *Storyline*, CrowdStrike *Falcon Signal*, Cortex *Attack Chain*).

### Persistence & Living-off-the-Land (LotL) Detection
* **Persistent Foothold Auditing:** Continuous monitoring of common persistence vectors—Windows Run keys, Scheduled Tasks, WMI event subscriptions, Windows Services, Linux `systemd` units / `cron` / `/etc/ld.so.preload`, and macOS `LaunchAgents` / `LaunchDaemons` (a core strength of Huntress and osquery).
* **LotL Detection:** Flagging anomalous use of built-in administrative binaries (`powershell.exe`, `certutil.exe`, `rundll32.exe`, `curl`, `bash`, `python`) when invoked with suspicious arguments or unusual parent processes.

### Ransomware-Specific Defenses
* **Behavioral Encryption Detection:** Monitoring rapid mass file reads, high-entropy writes, file renaming bursts, and attempts to delete Volume Shadow Copies (`vssadmin delete shadows`).
* **Ransomware Canaries (Deception):** Deploying hidden, randomly named decoy files in user directories (e.g., Huntress Ransomware Canaries). Legitimate software never touches them, so any modification acts as an immediate, near-zero-false-positive tripwire.

### File Integrity Monitoring (FIM)
* Tracking unauthorized creation, modification, permission changes, or deletion of critical OS binaries, configuration files, and web roots (core to Wazuh and compliance standards like PCI-DSS).

---

## 3. Response, Containment & Recovery

| Capability | Purpose | Typical Enterprise Implementation |
| :--- | :--- | :--- |
| **Automated Process Kill & Quarantine** | Stop active malicious execution immediately | Agent terminates process tree, deletes/quarantines payload, and blocks hash fleet-wide |
| **Network Host Isolation (Containment)** | Prevent lateral movement and C2 communication | Agent applies strict local firewall policy blocking all traffic *except* the encrypted channel to the management console |
| **Live Response / Remote Shell** | Deep triage and surgical remediation without VPN/RDP | Cloud-brokered administrative shell (CrowdStrike RTR, MDE Live Response, Velociraptor VQL) to pull files, inspect memory, or run signed remediation scripts |
| **Autonomous Ransomware Rollback** | Recover encrypted files without reimaging or paying ransom | Reverses file/registry changes tied to a malicious process chain using tamper-protected snapshots/shadow copies (SentinelOne Rollback, Sophos CryptoGuard) |
| **Automated Playbooks (SOAR)** | Eliminate repetitive Tier-1 SOC tasks | Event-driven workflows that enrich alerts with threat intel, open tickets (ServiceNow/Jira), disable compromised IAM accounts, and isolate hosts automatically |

---

## 4. Proactive Posture & Threat Hunting

* **Threat & Vulnerability Management (TVM):** Continuous real-time inventory of installed software and OS patch levels, prioritizing CVEs based on active exploitation in the wild rather than raw CVSS score alone (e.g., Microsoft Defender TVM, Wazuh Vulnerability Detection).
* **Security Configuration Assessment (SCA):** Automated auditing against hardening baselines such as **CIS Benchmarks** (password policies, disk encryption status, firewall state, SSH config).
* **Proactive Threat Hunting & MDR:** Combining fleet-wide historical telemetry queries (KQL, VQL, SQL via osquery) with 24/7 human threat hunters (CrowdStrike OverWatch, Huntress ThreatOps) to uncover stealthy adversaries that evade automated alerts.
