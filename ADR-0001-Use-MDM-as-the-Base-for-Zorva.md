# ADR-0001: Use the MDM code as the base for Zorva

- **Status:** proposed
- **Date:** 2026-12-08
- **Decision-makers:** OpenHATOS maintainers (names to be added)
- **Consulted:** None yet
- **Informed:** None yet

## Context and Problem Statement

Zorva combines two projects, OpenHATOS/mdm and OpenHATOS/EEP. Both projects have an agent, a command-line tool, a desktop application, a server and a console. Each project has its own enrolment, local IPC and Polkit set-up. One project must be the base, or the code must start again. [RFC-0001](RFC-0001-Unify-MDM-and-EEP-into-Zorva) proposes MDM as the base.

## Decision Drivers

* One agent on each device, with one local IPC API (RFC-0001-R1 and RFC-0001-R2)
* Keep tested code and the git history of both projects (RFC-0001-R11 and RFC-0001-R12)
* Enrolment, device identity and admin authentication already work in MDM
* A small migration effort

## Considered Options

* MDM is the base. The EEP engines become a protection module.
* EEP is the base. The MDM features are ported into it.
* Start Zorva from new code.

## Decision Outcome

Chosen option: "MDM is the base", because MDM has enrolment, device identity, signed policy, admin authentication, a check framework and a PostgreSQL server. EEP has none of these. Replacing them costs more than moving the EEP engines.

### Consequences

* Good, because the enrolment, policy and server code of MDM does not change.
* Good, because the EEP detection engines keep their tests and move as one module.
* Bad, because the agent becomes larger. A failure in one module must not stop the other modules.

### Confirmation

Migration steps 1 and 2 in RFC-0001 section 6.6 keep the unit tests of both projects. The VM tests of both projects must pass after each phase in RFC-0001 section 15.

## Pros and Cons of the Options

### MDM is the base

Use `mdm-service` as the basis of `zorva-agent`. Add the EEP engines as `zorva-protect`.

* Good, because it has enrolment, identity, signed policy and admin authentication
* Good, because its server has PostgreSQL and enrolment
* Bad, because the EEP engines must be started through a new module structure

### EEP is the base

Port the MDM features into the EEP agent.

* Good, because EEP has more detection engines
* Bad, because EEP has no enrolment, no database and no admin authentication

### Start from new code

* Good, because there is no legacy design
* Bad, because tested code and history are lost

## More Information

* [RFC-0001](RFC-0001-Unify-MDM-and-EEP-into-Zorva), section 11 (rationale and alternatives) and section 15 (implementation plan)
* Related decisions: [ADR-0002](ADR-0002-Agent-Owns-the-Firewall-Table), [ADR-0003](ADR-0003-Agent-Owns-the-DNS-Stub) and [ADR-0004](ADR-0004-Set-the-Minimum-Supported-Rust-Version)
