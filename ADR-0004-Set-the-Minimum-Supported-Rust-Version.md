# ADR-0004: Set the minimum supported Rust version to 1.100

- **Status:** proposed
- **Date:** 2026-12-08
- **Decision-makers:** OpenHATOS maintainers (names to be added)
- **Consulted:** None yet
- **Informed:** None yet

## Context and Problem Statement

The MDM workspace sets `rust-version = "1.100"` (commit `a5c817b`, 2026-12-08). The EEP workspace sets `rust-version = "1.96"`, and its toolchain file pins `1.100.1`. The EEP README still states 1.96. The EEP README sets an N-4 policy for the minimum version. [RFC-0001](RFC-0001-Unify-MDM-and-EEP-into-Zorva) needs one minimum version for the merged Cargo workspaces.

## Decision Drivers

* One minimum version for the `client/` and `server/` workspaces
* The version that CI already checks in both projects
* Few version bumps during the migration
* No releases exist yet, so older toolchains do not need support

## Considered Options

* Rust 1.96, the value of EEP
* Rust 1.100, the value of MDM and the EEP toolchain pin
* A later version, chosen at the freeze

## Decision Outcome

Chosen option: "Rust 1.100", because it is the higher of the two values and both projects already build with it. Choosing 1.96 lowers the minimum version of MDM, which changes a build that is already tested.

### Consequences

* Good, because both workspaces use one minimum version.
* Good, because the CI of both projects already builds with this version.
* Bad, because a toolchain older than 1.100 cannot build Zorva. This has no effect on users, because Zorva has no release yet.
* Bad, because the N-4 policy of EEP must be replaced by a Zorva policy.

### Confirmation

CI checks the minimum version of each workspace. The MDM AGENTS file describes this check.

## Pros and Cons of the Options

### Rust 1.96

* Good, because it matches the EEP workspace
* Bad, because the MDM workspace must lower its minimum version

### Rust 1.100

* Good, because both projects already build with it
* Good, because it is the newest value in either project
* Bad, because it is a higher minimum than EEP requires

### A later version

* Good, because the team can use the newest language features at the freeze
* Bad, because the choice is delayed and the projects keep different values until then

## More Information

* [RFC-0001](RFC-0001-Unify-MDM-and-EEP-into-Zorva), section 6.7 (tooling)
* Related decision: [ADR-0001](ADR-0001-Use-MDM-as-the-Base-for-Zorva)
