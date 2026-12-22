# ADR index

ADRs are architecture decision records in the MADR format. Make each ADR
from the
[ADR template](https://github.com/OpenHATOS/zorva/blob/main/docs/templates/ADR-Template.md).
Use the next free number.

| ADR | Title | Status | Summary |
|-----|-------|--------|---------|
| [ADR-0001](ADR-0001-Use-MDM-as-the-Base-for-Zorva) | Use the MDM code as the base for Zorva | proposed | MDM gives enrolment, identity, policy and the server. The EEP engines become a protection module. |
| [ADR-0002](ADR-0002-Agent-Owns-the-Firewall-Table) | The agent owns one nftables table | proposed | Only the agent writes Zorva firewall rules, in the table `inet zorva`. |
| [ADR-0003](ADR-0003-Agent-Owns-the-DNS-Stub) | The agent owns one DNS stub | proposed | One local stub answers mesh names, applies block lists and forwards other queries. |
| [ADR-0004](ADR-0004-Set-the-Minimum-Supported-Rust-Version) | Set the minimum supported Rust version to 1.100 | proposed | One minimum version for the Cargo workspaces of Zorva. |
| [ADR-0005](ADR-0005-Send-Device-Telemetry-over-the-Management-Connection) | Send device telemetry over the management connection | accepted | Devices send telemetry over mutual TLS to the server, and the server forwards it to the store. |
| [ADR-0006](ADR-0006-Use-OpenObserve-as-the-Telemetry-Store) | Use OpenObserve as the telemetry store | accepted | One private OpenObserve container keeps device metrics and logs. |
| [ADR-0007](ADR-0007-Use-Firecracker-with-a-QEMU-Fallback-for-Analysis-VMs) | Use Firecracker with a QEMU fallback for analysis VMs | proposed | Firecracker is the primary VM backend for deep scan. QEMU/KVM is the fallback and the future Windows backend. |
| [ADR-0008](ADR-0008-Use-an-In-Process-Apple-MDM-Adapter-for-iPadOS) | Use an in-process Apple MDM adapter in zorva-server for iPadOS | proposed | Build `zorva-apple-mdm` in `server/crates/` rather than a companion Go MDM service, and use Device Enrollment for personal DNS filtering. |
