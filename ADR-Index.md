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
