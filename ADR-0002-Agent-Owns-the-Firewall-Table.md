# ADR-0002: The agent owns one nftables table for Zorva firewall rules

- **Status:** proposed
- **Date:** 2026-12-08
- **Decision-makers:** OpenHATOS maintainers (names to be added)
- **Consulted:** None yet
- **Informed:** None yet

## Context and Problem Statement

Both projects change the firewall. MDM uses firewalld for its firewall check and emergency host isolation (MDM #24, closed). MDM mesh writes its grant rules to its own nftables table, `inet mdm_mesh`, on `wg-mdm0` (MDM #36, merged in MDM #98). EEP uses an nftables table for isolation and for blocking DNS bypass. Two owners of one firewall can overwrite each other's rules. [RFC-0001](RFC-0001-Unify-MDM-and-EEP-into-Zorva) requires one owner (RFC-0001-R7).

## Decision Drivers

* One owner for the Zorva firewall rules (RFC-0001-R7)
* Isolation keeps the connection to the Zorva server open (RFC-0001-R6)
* The mesh interface (MDM #36) needs its own rules
* Rule changes take effect in one step
* Fedora Workstation 45 has nftables by default

## Considered Options

* The agent owns one nftables table, `inet zorva`. Each module has its own chains.
* firewalld owns the rules. The agent adds rules through firewalld.
* Each module keeps its own nftables table.

## Decision Outcome

Chosen option: "The agent owns one nftables table", because one table with one owner gives one place for each rule and one replacement step for each change. The EEP isolation code already uses nftables, so the change is smaller. This decision changes the plan in MDM #24. Zorva does not use firewalld for its own rules.

### Consequences

* Good, because only the agent writes Zorva firewall rules.
* Good, because the agent replaces the whole table in one step.
* Bad, because the firewalld policy plan in MDM #24 must be rewritten for nftables.
* Bad, because an administrator who changes firewalld rules by hand must check how those rules interact with `inet zorva`.

### Confirmation

A VM test checks that isolation keeps the server connection open (RFC-0001 section 9). A CI check makes sure that only the agent writes the `inet zorva` table.

The Fedora package test checks that the agent owns the `inet zorva` table.
Local requests, signed server commands, and ransomware detection use the same isolation path.
The agent keeps the verified management address available during isolation.
Mesh filters allow traffic for active grants and their replies.
The Fedora test checks that mesh and protection updates keep each other's rules in `inet zorva`.
When the agent stops, it removes the Zorva table and keeps unrelated tables.

The Fedora test uses the packaged CLI to isolate and release the device.
During isolation, the verified management address stays available for authenticated sync.

## Pros and Cons of the Options

### The agent owns one nftables table

* Good, because it has one owner and one table
* Good, because it works without a server
* Bad, because the firewalld plan in MDM #24 must change

### firewalld owns the rules

* Good, because firewalld is the default on Fedora Workstation
* Bad, because the mesh and isolation rules need firewalld rich rules and zones, which add a second service to every rule change
* Bad, because a firewalld reload can affect rules that the agent did not write

### Each module keeps its own table

* Good, because each module is independent
* Bad, because the modules can conflict, which RFC-0001-R7 forbids

## More Information

* [RFC-0001](RFC-0001-Unify-MDM-and-EEP-into-Zorva), section 6.3 (firewall, isolation and DNS)
* MDM #24, MDM #36 and EEP isolation work
* Related decisions: [ADR-0001](ADR-0001-Use-MDM-as-the-Base-for-Zorva) and [ADR-0003](ADR-0003-Agent-Owns-the-DNS-Stub)
