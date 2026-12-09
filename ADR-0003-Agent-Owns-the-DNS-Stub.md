# ADR-0003: The agent owns one local DNS stub

- **Status:** proposed
- **Date:** 2026-12-08
- **Decision-makers:** OpenHATOS maintainers (names to be added)
- **Consulted:** None yet
- **Informed:** None yet

## Context and Problem Statement

EEP runs a DNS sinkhole on `127.0.0.55` and blocks DNS over HTTPS and DNS over TLS. MDM configures split DNS for mesh names in systemd-resolved on `wg-mdm0` (MDM #38, merged). The code does not fix the stub address. Two stubs would compete for the resolver settings. [RFC-0001](RFC-0001-Unify-MDM-and-EEP-into-Zorva) requires one owner for the Zorva DNS configuration (RFC-0001-R7).

## Decision Drivers

* One owner for the Zorva DNS configuration (RFC-0001-R7)
* Mesh names resolve on the device
* Block lists apply to every query
* The client works without a server (MISSION principle 1)
* The DNS bypass block must still permit the stub

## Considered Options

* The agent runs one stub. The stub answers mesh names, applies block lists and forwards other queries to the upstream resolver in the policy.
* Keep two stubs, as in the two projects today.
* systemd-resolved only. The agent writes the split DNS configuration. Block lists are not applied in the resolver.

## Decision Outcome

Chosen option: "The agent runs one stub", because one stub is the only place for mesh names and block lists. Each query follows one path. The stub works without a server, because the local policy sets the upstream resolver.

### Consequences

* Good, because there is one place for DNS logic and one set of block lists.
* Good, because the DNS bypass block permits one stub address.
* Bad, because a stub failure stops name resolution on the device. The agent must restart the stub and test the restart.

### Confirmation

A VM test checks that the stub answers a mesh name and blocks a name from a threat feed (RFC-0001 section 9).

The packaged agent uses one DNS stub for the protection filter and signed mesh names.
Protection block rules take precedence over mesh names.
The Fedora package test checks systemd-resolved forwarding, URL rules, DNS bypass rules, and removal of names after a mesh grant ends.
When the agent stops, it removes its resolver configuration and keeps unrelated files.

## Pros and Cons of the Options

### The agent runs one stub

* Good, because it has one owner and one set of rules
* Good, because it works offline with a local policy
* Bad, because the stub is a single point of failure on the device

### Keep two stubs

* Good, because each project keeps its current design
* Bad, because the two stubs use different addresses and the resolver settings conflict

### systemd-resolved only

* Good, because systemd-resolved is the default on Fedora Workstation
* Bad, because block lists and feed rules are not applied in the resolver

## More Information

* [RFC-0001](RFC-0001-Unify-MDM-and-EEP-into-Zorva), section 6.3 (firewall, isolation and DNS)
* MDM #38 and the EEP DNS sinkhole
* Related decisions: [ADR-0001](ADR-0001-Use-MDM-as-the-Base-for-Zorva) and [ADR-0002](ADR-0002-Agent-Owns-the-Firewall-Table)
