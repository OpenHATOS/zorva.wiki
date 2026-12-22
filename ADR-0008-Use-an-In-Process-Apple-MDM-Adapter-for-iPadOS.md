# Use an in-process Apple MDM adapter in zorva-server for iPadOS

- **Status:** proposed
- **Date:** 2026-12-21
- **Decision-makers:** OpenHATOS maintainers
- **Consulted:** Zorva contributors
- **Informed:** Zorva users and administrators

## Context and Problem Statement

Zorva manages Fedora and Windows computers with an on-device Rust agent.
iPadOS does not allow a background agent to enforce device policy, so Zorva must use the Apple MDM protocol ([RFC-0011](RFC-0011-iPadOS-Management)).
We must decide whether to implement an Apple MDM adapter crate inside `zorva-server` or deploy an open-source Apple MDM server as a companion process.

The phase 1 spike ([Zorva #154](https://github.com/OpenHATOS/zorva/issues/154)) also confirmed three Apple platform constraints that affect this decision:

- User Enrollment does not allow the `com.apple.dnsSettings.managed` payload (`Allowed in User Enrollment: N/A`) and requires a Managed Apple Account from Apple Business Manager or Apple School Manager. Personal and family iPads that need DNS filtering must use profile-based Device Enrollment instead.
- Apple's Push Certificates Portal rejects raw self-signed CSRs for MDM and requires a CSR signed by an Apple MDM Vendor Certificate. Self-hosted servers must use an organization's own vendor certificate, the free community signer `mdmcert.download`, or a free Zorva CSR signer. In all three paths, the server keeps its private key locally and connects directly to APNs.
- Apple recommends ACME (`com.apple.security.acme`) over SCEP (`com.apple.security.scep`) for device identity certificates, and supports both alongside PKCS#12. Zorva's internal tenant CA can back SCEP or ACME with no external CA.

## Decision Drivers

* Keep self-hosted deployment simple for small administrators (`docs/MISSION.md` principle 2 and principle 4): one server binary, one PostgreSQL database, one console.
* Respect the license boundary (`docs/MISSION.md` principle 6): server code stays AGPL-3.0-only, and client crates stay MIT OR Apache-2.0 with zero dependency on server code.
* Support personal and family iPads with visible DNS filtering (UC1 and UC2) and supervised company iPads through Automated Device Enrollment (UC3).
* Keep device records, tenant isolation ([RFC-0008](RFC-0008-Tenant-Isolation-and-Authorization)), audit logs, and expiry warnings unified in one data model and console.
* Minimize external runtime services, language runtimes, and ongoing third-party maintenance risk.

## Considered Options

* Build a new `zorva-apple-mdm` crate inside `server/crates/` (`zorva-server` in-process adapter)
* Run an open-source Apple MDM server as a companion service (`micromdm/nanomdm`, or legacy `micromdm/micromdm`)

## Decision Outcome

Chosen option: "Build a new `zorva-apple-mdm` crate inside `server/crates/` (`zorva-server` in-process adapter)", because it keeps self-hosted deployment to one server binary and one PostgreSQL database, shares Zorva's tenant isolation and audit log directly, avoids operating a second Go service and webhook bridge, and keeps full control over minimal data collection (RFC-0011-R10).

In addition, based on the spike findings in [Zorva #154](https://github.com/OpenHATOS/zorva/issues/154):

- Personal iPad enrolment uses profile-based Device Enrollment (visible in Settings and removable by the user) so DNS filtering (`com.apple.dnsSettings.managed`) works for families without Managed Apple Accounts. Zorva limits `DeviceInformation` queries strictly to the minimum fields documented in RFC-0011-R10.
- The server supports any valid Apple-signed APNs push certificate and documents the three CSR signing paths (own Apple MDM Vendor Certificate, `mdmcert.download`, or a future free OpenHATOS CSR signer). Maintainers must confirm that this Apple-imposed CSR step is acceptable under `docs/MISSION.md` principle 2 before changing this ADR from `proposed` to `accepted`.
- Device identity certificates use Zorva's internal tenant CA through SCEP in phase 1, with ACME (`com.apple.security.acme`) as the preferred path for iPadOS 16+ hardware attestation.

### Consequences

* Good, because self-hosted administrators deploy and back up one server and one database, with no second MDM daemon or bridge secret to operate.
* Good, because iPad device records, push certificate expiry warnings, DNS policies, tenant boundaries, and audit records share one PostgreSQL transaction and one Rust codebase.
* Good, because `zorva-apple-mdm` lives in `server/crates/` (AGPL-3.0-only) and adds no dependency from `client/` to `server/` (RFC-0011-R14).
* Bad, because Zorva must implement and maintain the Apple MDM plist check-in parser, command queue, APNs HTTP/2 client, SCEP/ACME endpoint, and Automated Device Enrollment client in Rust.
* Bad, because Apple can change MDM protocol payloads or APNs requirements, which requires direct maintenance in `zorva-apple-mdm`.
* Bad, because obtaining an Apple MDM push certificate still requires a once-per-year vendor-signed CSR step outside the self-hosted binary.

### Confirmation

Implementation compliance is confirmed by:

- Running `just license-boundary` to verify no `client/` crate depends on `zorva-apple-mdm` or `server/`.
- Running unit and replay integration tests for Authenticate, TokenUpdate, CheckOut, DeviceInformation, ProfileList, InstallProfile, and RemoveProfile against Apple's documented message schemas.
- Running the physical iPad qualification test matrix ([Zorva #135](https://github.com/OpenHATOS/zorva/issues/135)) across the current and previous major iPadOS versions.
- Recording maintainer acceptance of this ADR (and the Apple CSR signing trade-off) before starting [Zorva #128](https://github.com/OpenHATOS/zorva/issues/128).

## Pros and Cons of the Options

### Build a new `zorva-apple-mdm` crate inside `server/crates/` (`zorva-server` in-process adapter)

A dedicated Rust crate in `server/crates/zorva-apple-mdm` (AGPL-3.0-only) handles Apple MDM check-ins, command queueing, enrolment profiles, APNs pushes, and Automated Device Enrollment, mounted directly in `zorva-server`.

* Good, because self-hosting stays simple: no extra container, Go binary, or internal webhook service.
* Good, because the server shares `DeviceStore`, PostgreSQL migrations, RFC-0008 tenant checks, and `AdminAuditEvent` directly.
* Good, because all new crates pass Zorva's existing `cargo deny`, `cargo audit`, and `cargo vet` gates in one workspace.
* Neutral, because the initial scope is narrow (enrolment, check-in, `DeviceInformation`, `ProfileList`, `InstallProfile`, `RemoveProfile`, and `DNSSettings`).
* Bad, because Zorva owns the Apple plist, SCEP/ACME, and APNs protocol implementation and must track Apple protocol updates directly.

### Run an open-source Apple MDM server as a companion service (`micromdm/nanomdm`, or legacy `micromdm/micromdm`)

Deploy an existing Go Apple MDM server alongside `zorva-server` and synchronize commands and device state over HTTP webhooks and API calls.

Evaluated projects:

- **`micromdm/nanomdm`:** MIT license. Actively maintained Go server with modern Apple MDM check-in, storage, and declarative device management support. It is the official successor in the Nano-suite (`nanomdm`, `nanodep`).
- **`micromdm/micromdm` (MicroMDM v1):** MIT license. End-of-life / maintenance mode since the end of 2025; upstream maintainers advise migrating to NanoMDM. Not suitable as a new dependency.

* Good, because NanoMDM is MIT-licensed (compatible with AGPL-3.0-only server deployment) and already implements Apple's MDM check-in and command protocol.
* Good, because upstream maintainers track Apple protocol changes in NanoMDM.
* Bad, because small administrators must run, upgrade, back up, and secure a second service (plus `nanodep` for supervised enrolment) and manage shared webhook credentials.
* Bad, because state is split across two databases, complicating RFC-0008 tenant isolation, atomic audit logging, and backup/restore.
* Bad, because adding a Go build and supply-chain pipeline alongside Rust increases CI and security-audit overhead.

## More Information

- [RFC-0011: iPadOS Management](RFC-0011-iPadOS-Management)
- [Zorva #126: Epic: Manage iPads with Zorva](https://github.com/OpenHATOS/zorva/issues/126)
- [Zorva #127: Accept the Apple MDM adapter design in an ADR](https://github.com/OpenHATOS/zorva/issues/127)
- [Zorva #154: Spike: verify APNs push cert, identity PKI and DNS payload](https://github.com/OpenHATOS/zorva/issues/154)
- RFC-0011 unresolved question 4 (on-device Network Extension app) is out of scope for this ADR and is tracked in [Zorva #136](https://github.com/OpenHATOS/zorva/issues/136).
