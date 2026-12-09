# ADR-0004: Set the minimum supported Rust version to 1.100

- **Status:** proposed
- **Date:** 2026-12-08
- **Decision-makers:** OpenHATOS maintainers (names to be added)
- **Consulted:** None yet
- **Informed:** None yet

## Context and Problem Statement

The MDM workspace sets `rust-version = "1.100"` (commit `a5c817b`, 2026-12-08). The EEP workspace sets `rust-version = "1.96"`, and its toolchain file pins `1.100.1`. EEP CI sets the MSRV job override to `1.96`. [EEP #70](https://github.com/OpenHATOS/EEP/pull/70) sets the toolchain setup input to `1.100`. The job name, job override and manifest still specify `1.96` at `eep-final`. The [freeze CI run](https://github.com/OpenHATOS/EEP/actions/runs/48363274692) shows a failure in the MSRV job. The EEP README sets an N-4 policy for the minimum version. [RFC-0001](RFC-0001-Unify-MDM-and-EEP-into-Zorva) needs one minimum version for the merged Cargo workspaces.

## Decision Drivers

* One minimum version for the `client/` and `server/` workspaces
* An exact minimum version check in CI
* Few version bumps during the migration
* No releases exist yet, so older toolchains do not need support

## Considered Options

* Rust 1.96, the value of EEP
* Rust 1.100, the MDM minimum
* A later version, chosen at the freeze

## Decision Outcome

Chosen option: "Rust 1.100", because it keeps the MDM minimum. MDM CI checks `1.100.0`. EEP uses `1.100.1` for development. Choosing 1.96 lowers the minimum version of MDM, which changes a build that is already tested.

### Consequences

* Good, because both workspaces use one minimum version.
* Good, because the two workspaces can use the same exact minimum version check.
* Bad, because a toolchain older than 1.100 cannot build Zorva. This has no effect on users, because Zorva has no release yet.
* Bad, because Zorva needs a version policy to replace the EEP N-4 policy. Update the imported README and contributor guidance to match.

### Confirmation

In CI, compile each workspace with locked dependencies and Rust `1.100.0`. Make sure that the CI job uses this exact toolchain.

## Pros and Cons of the Options

### Rust 1.96

* Good, because it matches the EEP workspace
* Bad, because the MDM workspace must lower its minimum version

### Rust 1.100

* Good, because it keeps the minimum that MDM CI checks
* Good, because it is the newest value in either project
* Bad, because it is a higher minimum than EEP requires

### A later version

* Good, because the team can use the newest language features at the freeze
* Bad, because the choice is delayed and the projects keep different values until then

## More Information

* [RFC-0001](RFC-0001-Unify-MDM-and-EEP-into-Zorva), section 6.7 (tooling)
* Related decision: [ADR-0001](ADR-0001-Use-MDM-as-the-Base-for-Zorva)
