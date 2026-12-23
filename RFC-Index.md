# RFC index

RFCs are design proposals. Make each RFC from the
[RFC template](https://github.com/OpenHATOS/zorva/blob/main/docs/templates/RFC-Template.md).
Use the next free number.

| RFC | Title | Status | Summary |
|-----|-------|--------|---------|
| [RFC-0001](RFC-0001-Unify-MDM-and-EEP-into-Zorva) | Unify MDM and EEP into Zorva | draft | Move `OpenHATOS/mdm` and `OpenHATOS/EEP` into one agent, one server and one console in this repository. |
| [RFC-0002](RFC-0002-Check-Packs-Security-Baselines) | Check Packs for Security Baselines | draft | Apply common device checks, verify enforcement, and report compliance. |
| [RFC-0003](RFC-0003-Private-Access-Mesh-MagicDNS-and-TLS) | Private Access Mesh, MagicDNS, and TLS | draft | Document private access, signed mesh maps, relay, DNS, and internal certificate scope. |
| [RFC-0004](RFC-0004-Device-Telemetry-Metrics-and-Log-Search) | Device telemetry, metrics and log search | implemented | Send OTel metrics and logs over mutual TLS to OpenObserve, and show device health and log search in the console. |
| [RFC-0005](RFC-0005-USB-Device-Enforcement) | USB Device Enforcement | implemented | Define opt-in USB authorization and verified read-only storage controls. |
| [RFC-0006](RFC-0006-File-Integrity-and-RPM-Transactions) | File Integrity and RPM Transactions | implemented | Define per-file evidence for package changes and preserve alerts when evidence is incomplete. |
| [RFC-0007](RFC-0007-Bootstrap-Address-and-Management-Peer) | Bootstrap Address and Management Peer | draft | Keep one device address and preserve private management access across mesh changes. |
| [RFC-0008](RFC-0008-Tenant-Isolation-and-Authorization) | Tenant Isolation and Authorization | implemented | Define tenant scope, role permissions, migration, and audit requirements. |
| [RFC-0009](RFC-0009-Process-Network-Attribution) | Process Network Attribution | implemented | Define private, local process attribution and per-application egress policy. |
| [RFC-0010](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs) | Deep Scan: Sample Analysis in Isolated VMs | draft | Send unknown files and install scripts to a separate service that examines them in disposable VMs, and put verdicts in fleet hash lists. |
| [RFC-0011](RFC-0011-iPadOS-Management) | iPadOS Management | draft | Manage iPads through the Apple MDM protocol in the server: personal enrolment, DNS filtering profile, supervised enrolment. |
| [RFC-0012](RFC-0012-Deep-Scan-for-Windows) | Deep Scan for Windows | draft | Start Windows samples in a disposable Windows VM that the operator builds, and let Windows agents use deep scan. |
