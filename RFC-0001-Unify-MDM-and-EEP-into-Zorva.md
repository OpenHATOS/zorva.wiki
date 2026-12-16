# RFC-0001: Unify MDM and EEP into Zorva

- **Status:** draft
- **Date:** 2026-12-08
- **Source review (2026-12-09 16:05 UTC):** [MDM `67fda5a`](https://github.com/OpenHATOS/mdm/commit/67fda5aa7a95e72a35cea7cf260e1001f01707a9), [EEP `012f81d`](https://github.com/OpenHATOS/EEP/commit/012f81d30027945c1281e0667d4c7ffece32f1a5)
- **Authors:** OpenHATOS maintainers
- **Reviewers:** {names}
- **PRD:** None. [Mission, vision and purpose](https://github.com/OpenHATOS/zorva/blob/main/docs/MISSION.md) gives the product need.
- **Target milestones:** to be made in `OpenHATOS/zorva` (see section 15)
- **Tracking issues:** [Check packs epic](https://github.com/OpenHATOS/zorva/issues/5)
- **Background research:** [OpenHATOS/mdm wiki](https://github.com/OpenHATOS/mdm/wiki), [OpenHATOS/EEP wiki](https://github.com/OpenHATOS/EEP/wiki)
- **Related ADRs:** ADR-0001 to ADR-0004 (proposed)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

## 1. Summary

This RFC moves two projects into `OpenHATOS/zorva`: `OpenHATOS/mdm` (device management and compliance) and `OpenHATOS/EEP` (endpoint protection). The result is one product. Each device has one agent, one CLI and one GUI. The administrator has one server, one console, one enrolment and one policy. The MDM code gives the shared base: identity, enrolment, signed policy, check framework, server and console. The EEP detection engines become a protection module in the same agent. The WireGuard mesh work from MDM becomes the VPN module.

## 2. Motivation

The two projects started separately, but they overlap in most of their infrastructure. Each project has, or plans, its own version of these items:

| Item | MDM | EEP |
|------|-----|-----|
| Root agent service | `mdm-serviced` | `eep-service` |
| Local IPC | axum over a Unix socket, SO_PEERCRED, Polkit | axum over a Unix socket, SO_PEERCRED, Polkit |
| CLI and GUI | `mdm`, `mdm-gui` (Iced 0.13) | `eep-cli`, `eep-gui` (Iced 0.13) |
| Server API | `mdm-api` (axum, PostgreSQL) | `eep-api` (axum, memory only) |
| Admin console | Nuxt 4 (MDM #5, merged) | Nuxt 4 |
| Enrolment and device identity | mTLS, Ed25519 CSR, TPM-sealed seed (done) | mTLS and PKI (planned, EEP #29) |
| Admin authentication | Passkey, OIDC, roles, audit (done) | OIDC, RBAC, tenancy (planned, EEP #32) |
| Signed content | Ed25519 signed policy bundles | Ed25519 signed feed bundles |
| Fleet policy and rollout rings | Done (MDM #33) | Planned (EEP #31) |
| Remote commands | Done (MDM #32) | Planned (EEP #30) |
| Host isolation | firewalld (MDM #24, done) | nftables (done) |
| USB control | usbguard (MDM #25, done) | Planned (EEP #21) |
| Execution allowlisting and file integrity | AIDE, fapolicyd (MDM #75, done) | Planned (EEP #22, #23) |
| CIS and security posture | Check packs (MDM #23, #68, done; epic #61 open) | Planned (EEP #25) |
| DNS control | DoT and MagicDNS (MDM #29, #38, done) | DNS sinkhole and DNS-bypass block (done) |

Two agents on one device would compete for the firewall, DNS, Polkit and system resources. Two servers and two consoles would double the work of the administrator, who is often one person in a family or a small business. The EEP research ("one light agent") and MDM RFC-0001 ("single-agent imperative") both recommend one agent. The [mission](https://github.com/OpenHATOS/zorva/blob/main/docs/MISSION.md) asks for a tool that is simple for the small administrator.

## 3. Goals and non-goals

### Goals

- One agent, one IPC API, one CLI and one GUI on each device.
- One server, one database, one console, one enrolment and one signed policy.
- Keep all implemented features of MDM and EEP, and the tests for them.
- Keep the git history of both projects, so that `git blame` and authorship stay correct.
- Move the open issues, the milestones and the wiki research into `OpenHATOS/zorva`.
- Remove the duplicate items in the table in section 2.

### Non-goals

- New features. This RFC moves and merges code. New features follow in their own RFCs.
- Support for operating systems other than Fedora Workstation 45. Both projects support only Fedora 45 at this time.
- A final design for the security event model (for example OCSF). This RFC keeps the EEP event model and makes it available to the server.

## 4. Requirements

| ID | Requirement | Implements |
|----|-------------|------------|
| RFC-0001-R1 | The Zorva client SHALL install one privileged agent service on a device. | Section 3 |
| RFC-0001-R2 | The agent SHALL give the device management, compliance, protection and VPN functions through one local IPC API. | Section 3 |
| RFC-0001-R3 | While the agent is not enrolled, the agent SHALL apply a local policy file and SHALL operate all protection functions. | MISSION principle 1 |
| RFC-0001-R4 | While the agent has no connection to the server, the agent SHALL apply the last verified policy bundle and SHALL keep reports until the connection is available. | MISSION principle 1 |
| RFC-0001-R5 | The agent SHALL verify the signature of each policy bundle and each threat feed bundle with one signing library before it applies the bundle. | Section 2 |
| RFC-0001-R6 | When the agent isolates the host, the agent SHALL keep the connection to the Zorva server open. | Section 2 |
| RFC-0001-R7 | The agent SHALL be the only component that writes Zorva firewall rules and Zorva DNS configuration on the device. | Section 2 |
| RFC-0001-R8 | The server SHALL keep devices, check results, security events and policy in one database. | Section 3 |
| RFC-0001-R9 | The server SHALL accept device data only from devices that have an enrolled mTLS identity. | Section 2 |
| RFC-0001-R10 | Crates in `client/` SHALL NOT depend on crates in `server/`. | AGENTS.md rule 2 |
| RFC-0001-R11 | The migration SHALL keep the git history of `OpenHATOS/mdm` and `OpenHATOS/EEP`. | Section 3 |
| RFC-0001-R12 | Each migrated feature SHALL keep its unit tests and its VM end-to-end tests. | Section 3 |

## 5. Guide-level explanation

### For a user

A user installs one package, `zorva`. The package installs the agent `zorvad`, the command `zorva-cli` and the desktop application `zorva`. The user does not need a server. The agent protects the device and checks it against a local check pack immediately.

```text
$ zorva-cli status
Agent:        running (not enrolled, local policy)
Compliance:   Essentials pack, 2 checks failed
Protection:   on (feeds updated 2026-12-08)
Isolation:    off
VPN:          not configured
```

The commands of the two previous CLIs become subcommands of `zorva-cli`:

| Previous command | New command |
|------------------|-------------|
| `mdm status` | `zorva-cli status` |
| `mdm enroll`, `mdm sync`, `mdm unenroll` | `zorva-cli enroll`, `zorva-cli sync`, `zorva-cli unenroll` |
| `mdm packages`, `mdm flatpaks`, `mdm firmware` | `zorva-cli inventory packages`, `... flatpaks`, `... firmware` |
| `eep-cli scan`, `eep-cli quarantine ...` | `zorva-cli protect scan`, `zorva-cli protect quarantine ...` |
| `eep-cli rules ...`, `eep-cli feeds update` | `zorva-cli protect rules ...`, `zorva-cli protect feeds update` |
| `eep-cli isolate`, `eep-cli unisolate` | `zorva-cli isolate`, `zorva-cli unisolate` |
| `eep-cli rollback ...` | `zorva-cli protect rollback ...` |
| `eep-cli events`, `eep-cli persistence` | `zorva-cli protect events`, `zorva-cli protect persistence` |

The GUI has one window with the tabs Overview, Compliance, Protection (events, quarantine, rules), Network and Settings. The GNOME notifier and tray icon from EEP stay.

### For an administrator

The administrator installs one server, `zorva-server`, with one PostgreSQL database and one console. A device enrols one time. After that, the console shows the compliance state, the security events and the VPN state of the device on one page. One policy bundle sets the check packs, the protection settings and the network access of each device.

## 6. Reference-level explanation

### 6.1 Repository layout and crates

All crates are published to crates.io. On 2026-12-08, no crate on crates.io had any of these names.

| New crate | Workspace | Source | Binary |
|-----------|-----------|--------|--------|
| `zorva-core` | `client/` | `mdm-core` and `eep-core` | none |
| `zorva-ipc` | `client/` | `mdm-ipc` and the EEP local and upstream clients | none |
| `zorva-protect` | `client/` | Engines from `eep-service`: `scanner/`, `feeds.rs`, `feed_store.rs`, `detection/`, `recovery/`, `network/` | none |
| `zorva-mesh` | `client/` | Agent parts of the MDM mesh in `main` (MDM #98) | none |
| `zorva-agent` | `client/` | `mdm-service`, with `zorva-protect` and `zorva-mesh` as modules | `zorvad` |
| `zorva-cli` | `client/` | `mdm-cli` and `eep-cli` | `zorva-cli` |
| `zorva` | `client/` | `mdm-gui` and `eep-gui` | `zorva` |
| `zorva-server` | `server/` | `mdm-api`, plus the fleet status view of `eep-api` | `zorva-server` |
| `zorva-relay` | `server/` | `mdm-relay` (MDM #37, in `main` since MDM #98) | `zorva-relay` |
| Console | `server/console/` | MDM `web/` (Nuxt), plus the EEP dashboard | static files |

Other parts move as follows:

- `client/deploy/`: the systemd unit, the Polkit policy, the SELinux module and the `.desktop` files. The Polkit actions merge into the `org.openhatos.zorva.*` namespace. The systemd unit gets the union of the capabilities of the two services. The SELinux module from MDM gets the rules that the EEP engines need (nftables, tracefs, Btrfs, fanotify).
- `server/deploy/`: one Dockerfile, one Helm chart, and the single-host Compose and Quadlet deployment (MDM #96).
- `tests/vm/`: the MDM two-VM test (server and client) and the 13 EEP guest tests in one harness.
- Runtime paths: `/run/zorva/zorva.sock`, `/var/lib/zorva/`, `/etc/zorva/`.

### 6.2 Agent

`zorva-agent` starts from `mdm-service`, because `mdm-service` already has enrolment, identity, signed policy, offline reconciliation and the check engine. The agent adds these parts from EEP:

- **Protection module.** The agent starts the EEP engines from `zorva-protect`: the download scanner, fanotify on-access blocking (EEP #58), YARA, archive scan, quarantine, threat feeds, process lineage, ransomware canaries, Btrfs rollback and persistence audit (EEP #57). The policy bundle gets a `protection` section that sets the engines. A local policy file can set the same section (RFC-0001-R3).
- **Local store.** The agent keeps all its local data in SQLite (`rusqlite`, from EEP): state, policy bundles, check results, security events, quarantine records and feed versions. Local data that MDM keeps in other files at this time moves into SQLite. The agent sends new events to the server in the sync call. This replaces the unauthenticated EEP heartbeat (RFC-0001-R9).
- **Feeds.** EEP signed feed bundles and MDM signed policy bundles use one Ed25519 signing and verification module in `zorva-core` (RFC-0001-R5). Feeds keep their versioned snapshots and rollback.
- **IPC.** The IPC routes of the two services merge under `/v1/`. The EEP routes move under `/v1/protect/`. The authorization model (SO_PEERCRED and `pkcheck`) is the same in both projects and does not change.

### 6.3 Firewall, isolation and DNS

The two projects change the same system settings in different ways. A single owner for each setting is necessary (RFC-0001-R7):

- **Firewall.** The agent owns one nftables table, `inet zorva`. Each module (protection, isolation, mesh) has its own chains in the table. The agent replaces the table atomically. The agent does not use firewalld for its own rules. ADR-0002 records this decision and its effect on MDM #24. MDM mesh (MDM #36) writes its grant rules to a separate table, `inet mdm_mesh`, on `wg-mdm0`. The migration moves these rules into `inet zorva`.
- **Isolation.** One isolation function replaces the EEP nftables isolation and the MDM firewalld isolation. While a host is isolated, the agent permits loopback traffic, the connection to the Zorva server and the mesh interface, and blocks all other traffic (RFC-0001-R6). The ransomware canary and an administrator command can both start isolation.
- **DNS.** One local DNS stub replaces the EEP sinkhole (`127.0.0.55`) and the MDM MagicDNS split DNS on `wg-mdm0` (MDM #38). The stub answers mesh names, applies the block lists, and sends other queries to the upstream resolver that the policy sets. The DNS-bypass rules from EEP stay, but they permit the stub and the mesh DNS. ADR-0003 records this decision.

### 6.4 Server and console

`zorva-server` starts from `mdm-api`, because `mdm-api` has the PostgreSQL store, enrolment, admin authentication and the check results. The server adds:

- tables and API routes for security events, quarantine summaries and threat feed versions,
- the `protection` section of the policy bundle,
- the fleet status data that `eep-api` gives at this time.

The console starts from the MDM console, because it has login, setup and device pages. The EEP dashboard data (alerts per endpoint) goes into the fleet list and the device page. MDM moved the console to Nuxt 4 in MDM PR #5, which is merged. The console keeps Nuxt 4 when the EEP pages merge into it.

### 6.5 Overlap of planned features

The planned features that both projects have become one issue each in `OpenHATOS/zorva`:

| Feature | MDM issue | EEP issue | Result |
|---------|-----------|-----------|--------|
| Host isolation | #24 (done) | done in EEP | One isolation function (section 6.3) |
| USB control | #25 (done) | #21 | One check provider and one enforcement through usbguard |
| Allowlisting and file integrity | #75 (done) | #22, #23 | One check provider for AIDE and fapolicyd, plus EEP FIM events |
| CIS and SELinux posture | #23, #68 (done) | #25 | Check packs and the SELinux denial count check. EEP #25 closed. |
| Package vulnerabilities | #18, #19 (completed) | #24 | One inventory, and CVE matching as a new check |
| Fleet policy and rollout rings | #33 (done) | #31 | One issue |
| Remote commands | #32 (done) | #30 | One signed command queue |
| Enrolment and PKI | done (#14) | #29 | EEP #29 closed. |
| Admin authentication | done (#62) | #32 | Keep tenancy from EEP #32 as a new issue |

The table covers only the overlapping features. The EEP issues #19, #20, #26, #27, #28 and #33 to #48 have no row. Section 13 gives the proposed disposition of each issue.

### 6.6 Migration procedure

1. **Freeze.** The freeze started on 2026-12-09. Both source repositories had clean local worktrees and no open pull requests.
   - [MDM `mdm-final`](https://github.com/OpenHATOS/mdm/tree/mdm-final) points to `6bfb7fb296dc3f2fe47a248fde157feb5d086f8a`.
   - [EEP `eep-final`](https://github.com/OpenHATOS/EEP/tree/eep-final) points to `4d7366d84ab20a918d56efc59b44c5ef74f81949`.
   - EEP has a remote release branch without an open pull request. The branch stays in the source repository.
   - The MDM posture branch is absent from the remote. A Git bundle preserves commit `129094d` for the comparison in section 13.
2. **Import the history.** Zorva imported the two tags as merge parents. Git added each source tree under its import directory. Each tree has the same Git tree ID as its source tag. The merge parents retain the original commit IDs.
   - [MDM import](https://github.com/OpenHATOS/zorva/commit/2893f4b) is in `import/mdm/`.
   - [EEP import](https://github.com/OpenHATOS/zorva/commit/244e460) is in `import/eep/`.
   - The next step is to move the crates into the Zorva workspaces. The imports retain their source licenses.
   - The documentation build and workflow lint passed. The product workspaces are not present yet.
   - Trivy found 2 Cargo and 24 npm advisory matches in the frozen MDM lockfiles. It found no secrets. Resolve these advisories when the dependencies move to their Zorva workspaces.
3. **Move the code.** Use `git mv` to move each crate into `client/` or `server/` as section 6.1 shows. Rename the crates and binaries in separate commits, so that the history of each file stays easy to follow.
4. **Merge the code.** Merge the crates in the sequence of section 15. After each step, `just ci` and the VM tests must pass.
5. **Move the issues.** Move the open issues with `gh issue transfer`. This keeps the comments. At the freeze, `OpenHATOS/mdm` had one open epic to move (#61). Its issue #7 is a Renovate dependency dashboard, which must be closed and not moved. `OpenHATOS/EEP` has 30 open feature issues (#19 to #48). Use sections 6.5 and 13 to decide which issues to transfer. Its issue #61 is a Renovate dependency dashboard. Make the milestones again in `zorva` (milestones do not transfer). Add area labels: `area:compliance`, `area:protection`, `area:mesh`, `area:server`, `area:console`. Close the duplicate issues of section 6.5 with a link to the issue that stays.
   - The MDM check packs epic moved to [Zorva #5](https://github.com/OpenHATOS/zorva/issues/5). Its milestone is [Foundations](https://github.com/OpenHATOS/zorva/milestone/1).
   - EEP issues #21 to #24 and #30 to #32 moved to Zorva [#6](https://github.com/OpenHATOS/zorva/issues/6), [#7](https://github.com/OpenHATOS/zorva/issues/7), [#8](https://github.com/OpenHATOS/zorva/issues/8), [#9](https://github.com/OpenHATOS/zorva/issues/9), [#10](https://github.com/OpenHATOS/zorva/issues/10), [#11](https://github.com/OpenHATOS/zorva/issues/11), [#12](https://github.com/OpenHATOS/zorva/issues/12).
6. **Move the wiki.** Copy the research pages, the `Ref-` pages and `compliance/pdfs/` to the Zorva wiki. Give MDM RFC-0001 (mesh) and RFC-0002 (check packs) new Zorva numbers, and add the line "Previously OpenHATOS/mdm RFC-000N" to each. Compare each RFC with the code at the source tag. Record which parts remain proposals for Zorva. Reconcile firewall ownership with ADR-0002. Use the Zorva RFC template for both pages. Add the pages to `RFC-Index`.
7. **Archive.** Replace the README of `mdm` and `EEP` with a link to `zorva`, then archive the two repositories on GitHub.

### 6.7 Tooling

- **Rust.** Edition 2024, resolver 3, and one MSRV for the two workspaces. EEP sets `rust-version` to 1.96 and pins its toolchain to 1.100.1. MDM sets 1.100. The higher value, 1.100, is the proposal (ADR-0004). Set the same minimum in both Zorva manifests after acceptance of ADR-0004. The MDM tag uses Iced 0.13. The EEP tag uses Iced 0.14 after EEP #63. Select the common version and features before the GUI merge.
- **Lints.** `unsafe_code = "forbid"` and clippy `pedantic` in both workspaces (the two projects have the same settings).
- **Supply chain.** Merge the two `deny.toml` files and the two `supply-chain/` (cargo-vet) folders. Keep the `openssl-sys` ban.
- **CI.** One set of workflows with jobs for `client/`, `server/`, `server/console/` and `web/`. Keep bessemer, zizmor, CodeQL, the PR title check, release-plz and the release workflow. Keep Sonar, Snyk and CodeRabbit from MDM, and use them for all of `zorva`. Use one Renovate configuration. Remove the Dependabot configuration, because both projects run Renovate and Dependabot today.
- **Agent skills.** Merge `mdm-backlog` and `eep-backlog` into one `zorva-backlog` skill.
- **Root `justfile`.** Recipes that call the recipes of each workspace.

## 7. Mission alignment

- **Client without a server:** EEP already operates without a server. MDM operates offline from the last bundle, but it needs a first enrolment. RFC-0001-R3 adds a local policy file, so that the full client operates without a server.
- **Self-hosting:** The unified server needs one PostgreSQL database and one process. This is less than two servers. The single-host deployment (MDM #79) applies to all functions.
- **Transparency to the device user:** The GUI and `zorva-cli status` show the enrolment state, the policy, the protection state and the isolation state in one place.
- **License zone:**
  - `client/`: `zorva-core`, `zorva-ipc`, `zorva-protect`, `zorva-mesh`, `zorva-agent`, `zorva-cli`, `zorva`. All are MIT OR Apache-2.0 at this time in the source projects.
  - `server/`: `zorva-server`, `zorva-relay`, the console, the Helm chart and the Dockerfile. These use AGPL-3.0-only.
  - Changes: `eep-api` and the EEP console are AGPL-3.0-only already. `mdm-api` and the MDM console change from AGPL-3.0-or-later to AGPL-3.0-only. `mdm-relay` changes from MIT OR Apache-2.0 to AGPL-3.0-only.
  - No client crate depends on a server crate (RFC-0001-R10). The server uses `zorva-core` for the shared types.

## 8. Security and privacy

- **Smaller attack surface.** One privileged service is less code with root access than two. The merged systemd unit has more capabilities than each previous unit. The SELinux module and the systemd hardening must limit each capability to the module that needs it. Do a review of the capability list before the release.
- **Unauthenticated data.** The EEP heartbeat has no authentication. The merge removes it. All device data goes through the mTLS sync of MDM (RFC-0001-R9).
- **Signing keys.** Policy bundles and feed bundles use one verification module, but they SHOULD use different signing keys, so that a feed key cannot sign a policy.
- **Isolation.** Isolation that blocks the server connection prevents remote recovery. RFC-0001-R6 prevents this.
- **Collected data.** Security events can contain file paths, process command lines and host names. Blocked DNS query events contain the source IP address that the DNS listener sees. The server keeps them for a time that the administrator sets. The console shows the user what data the agent sends.

## 9. Testing

- Each migration step keeps the unit tests of the moved code. `just ci` runs for both workspaces.
- The VM harness runs the MDM server-and-client test and the 13 EEP guest tests. New VM tests:
  - Isolation with a server connection that stays open (RFC-0001-R6).
  - DNS: the stub answers a mesh name and blocks a name from a feed.
  - An unenrolled agent applies a local policy file (RFC-0001-R3).
  - Events go from the agent to the server through the mTLS sync (RFC-0001-R9).
- A CI check makes sure that no crate in `client/` depends on a crate in `server/` (RFC-0001-R10).

## 10. Drawbacks

- The freeze stops feature work for some time. MDM has a large quantity of work in local branches that must be pushed, merged or ported first.
- The rename of crates, binaries, paths and Polkit actions breaks existing test installations. There are no releases and no tags at this time, so the effect is small.
- A larger agent has more failure modes in one process. A failure in a protection engine must not stop the compliance engine. The agent must isolate each module in its own task, and restart a module that fails.

## 11. Rationale and alternatives

- **Keep two products that share crates.** This removes duplicate code, but the device still gets two agents that compete for the firewall and DNS. The administrator still has two consoles. Rejected.
- **Use EEP as the base.** EEP has more detection engines, but it has no enrolment, no database and no admin authentication. MDM has the infrastructure that is more difficult to replace. Rejected.
- **Start Zorva from new code.** This loses tested code and history. Rejected.
- **Copy the code without history.** This is easier, but it loses authorship and blame. `git filter-repo` keeps the history at a small cost. Rejected.
- **If the project does not merge:** each planned feature in section 6.5 is done two times, and the two agents must coordinate the firewall and DNS through a new interface.

## 12. Prior art

- **Microsoft Intune and Defender for Endpoint** started as two products and became one onboarding, one portal and one device record. Device compliance uses the Defender risk level. This shows the value of one device record for compliance and protection.
- **CrowdStrike Falcon and SentinelOne** use one agent with modules that the administrator turns on with policy. The research in the EEP wiki recommends this model.
- **Wazuh** combines file integrity, configuration assessment and threat detection in one agent and one server.
- **FleetDM with osquery** combines device management and security queries in one agent.
- **Tailscale** shows how device posture can control network access. MDM RFC-0001 uses this.

## 13. Unresolved questions

Decisions made on 2026-12-08:

- **Names.** The GUI crate and binary are `zorva`. The CLI crate and binary are `zorva-cli`. The other crates and binaries use the `zorva-*` names of section 6.1. The agent binary is `zorvad`.
- **Publication.** The project publishes the crates to crates.io.
- **Server license.** All server components use AGPL-3.0-only. This applies to `zorva-server`, `zorva-relay`, the console and the server deployment files.
- **Local store.** The agent keeps all its local data in SQLite.
- **Services.** Zorva uses Sonar, Snyk and CodeRabbit.

Questions that stay open:

- **Mesh (answered on 2026-12-09).** The mesh work (MDM #34 to #40) is merged in `mdm` `main` by MDM #98. The freeze does not depend on this question. Phase 6 ports the code from `main`.
- **EEP issue migration.** The maintainers approved the actions below. The table preserves the source issue links and milestone versions.

| EEP issues | Source milestone | Result |
|------------|------------------|----------------------|
| [19](https://github.com/OpenHATOS/EEP/issues/19), [20](https://github.com/OpenHATOS/EEP/issues/20) | v0.4 | Moved to [Zorva #13](https://github.com/OpenHATOS/zorva/issues/13) and [#14](https://github.com/OpenHATOS/zorva/issues/14). |
| [25](https://github.com/OpenHATOS/EEP/issues/25) | v0.5 | Closed. The Zorva Fedora VM reported recent SELinux denials. |
| [26](https://github.com/OpenHATOS/EEP/issues/26) | v0.5 | Moved to [Zorva #15](https://github.com/OpenHATOS/zorva/issues/15). |
| [27](https://github.com/OpenHATOS/EEP/issues/27), [28](https://github.com/OpenHATOS/EEP/issues/28) | v0.5 | Moved to [Zorva #16](https://github.com/OpenHATOS/zorva/issues/16) and [#17](https://github.com/OpenHATOS/zorva/issues/17). |
| [29](https://github.com/OpenHATOS/EEP/issues/29) | v0.6 | Closed. The Zorva Fedora revocation test passed. |
| [33](https://github.com/OpenHATOS/EEP/issues/33) | v0.6 | Moved to [Zorva #18](https://github.com/OpenHATOS/zorva/issues/18). |
| [34](https://github.com/OpenHATOS/EEP/issues/34), [35](https://github.com/OpenHATOS/EEP/issues/35), [36](https://github.com/OpenHATOS/EEP/issues/36), [37](https://github.com/OpenHATOS/EEP/issues/37), [38](https://github.com/OpenHATOS/EEP/issues/38) | v0.7 | Keep for a future sample collection and storage proposal. |
| [39](https://github.com/OpenHATOS/EEP/issues/39), [40](https://github.com/OpenHATOS/EEP/issues/40), [41](https://github.com/OpenHATOS/EEP/issues/41), [42](https://github.com/OpenHATOS/EEP/issues/42), [43](https://github.com/OpenHATOS/EEP/issues/43) | v0.8 | Keep for a future server analysis proposal. |
| [44](https://github.com/OpenHATOS/EEP/issues/44) | v0.9 | Keep with the server analysis proposal. |
| [45](https://github.com/OpenHATOS/EEP/issues/45), [46](https://github.com/OpenHATOS/EEP/issues/46), [47](https://github.com/OpenHATOS/EEP/issues/47), [48](https://github.com/OpenHATOS/EEP/issues/48) | v0.9 | Keep for future fleet response, investigation, and threat intelligence proposals. |

EEP issues #34 through #48 remain open for future proposals.
The [MDM dashboard](https://github.com/OpenHATOS/mdm/issues/7) and [EEP dashboard](https://github.com/OpenHATOS/EEP/issues/61) stay with their source repositories.
The [Zorva dashboard](https://github.com/OpenHATOS/zorva/issues/4) tracks current dependency updates.

- **Mesh firewall table.** Mesh grant rules use `inet zorva` on main. The Fedora VM test checks that mesh and protection updates keep each other's rules.
- **MDM posture branch (answered on 2026-12-10).** The Zorva agent uses the check providers from `mdm-final` for Secure Boot, SELinux, lockdown, and kernel sysctl settings.
  Commit `129094d` also checks reverse-path filtering, IPv4 forwarding, and TCP SYN cookies.
  Administrators can check these values in report mode with the settings list of `kernel.hardening_sysctl`.
  The built-in packs keep their current settings because routing devices can require IPv4 forwarding.
  The current check engine reports compliance through the check catalog and policy packs.

## 14. Future possibilities

- An event model based on OCSF, and Sigma rules mapped to MITRE ATT&CK (EEP #27, #28).
- Device risk from protection events as an input to compliance and to mesh access grants.
- The server-side analysis pipeline of EEP v0.7 to v0.9 (sample vault, sandbox, threat graph) as optional server modules.
- Other operating systems.

## 15. Implementation plan

Each phase is one milestone in `OpenHATOS/zorva`. See the [CI migration plan](CI-Migration-Plan) for the source checks and acceptance criteria.

| Phase | Work | Done when |
|-------|------|-----------|
| 0. Decisions and freeze | Answer the open questions in section 13. Compare this RFC with the current state of `mdm` and `EEP`, and update it. Accept ADR-0001 to ADR-0004. They cover the base, the firewall owner, the DNS owner and the MSRV. Resolve or preserve work outside `main`. Record the source commits. Tag `mdm-final` and `eep-final`. | ADRs accepted. Tags exist. |
| 1. Repository and backlog | Import the two histories. Move the crates into `client/` and `server/` with the old names. Set up CI, `deny.toml`, cargo-vet and the `justfile`. Move issues, milestones and wiki pages. | `just ci` passes for both workspaces. Issues are in `zorva`. |
| 2. Core and agent base | Rename the MDM crates to `zorva-*`. Merge `eep-core` into `zorva-core` and the EEP local client into `zorva-ipc`. Merge the CLIs and GUIs. Merge the Polkit, systemd and SELinux files. | The MDM VM test passes with the new names. |
| 3. Protection module | Move the EEP engines into `zorva-protect`. Start them from `zorvad`. Add the `protection` policy section, the local policy file and the event sync. Move `eep-api` fleet status into `zorva-server`. | The EEP VM tests pass against `zorvad`. |
| 4. Shared system settings | One `inet zorva` table, one isolation function, one DNS stub, one signing module. Close the duplicate issues of section 6.5. | VM tests for isolation and DNS pass. |
| 5. Console | Nuxt 4, the protection pages and the event views. | The administrator can see compliance and events of a device on one page. |
| 6. Mesh | Port the MDM mesh code, now in `mdm` `main`, into `zorva-mesh`, `zorva-relay` and the server. | The mesh tests below pass. |
| 7. Archive | Archive `mdm` and `EEP`. Publish the user and administrator documentation on the website. | The two repositories are archived. |

### Integration on main

The `zorva-agent` crate builds the `zorvad` executable. The Fedora agent runs as `zorvad.service`. The legacy unit name remains an alias. The Fedora RPM upgrade test verifies the device ID, certificate, cached policy, service enablement, and existing systemd drop-in.

[The integrated source](https://github.com/OpenHATOS/zorva/tree/bed2debd2e0fe5d31efe65d369948016bacb5b67) includes the Fedora agent and server RPMs.
The packaged agent uses `/run/zorva/zorva.sock` for device management and endpoint protection.
The default service links `/run/mdm-serviced/ipc.sock` to the new socket for older tools.
The Fedora upgrade test verifies access through both paths.
The packaged agent stores its state in `/var/lib/zorva`.
The embedded agent stores its device snapshot and protection data in one SQLite database.
On upgrade, it imports the legacy JSON snapshot once.
The database stores the signed policy bundle and the verified management address.
The database also stores the last local check results and their check configuration.
The agent shows the saved results after an offline restart if the configuration still agrees.
The agent reports results to the server after a new evaluation.
The agent reads standalone policy from `/etc/zorva/agent-policy.json` by default.
The packaged service reads optional settings from `/etc/zorva/agent.env`.
The Fedora test verifies the default policy and an explicit path override.
The packaged agent uses the `org.openhatos.zorva.*` Polkit actions.
Administrators must update custom rules that match the old action names.
The Fedora test verifies desktop enrolment with the new Polkit action.
An upgrade moves the old state and makes `/var/lib/mdm-service` an alias.
The Fedora test restores a file that the old package put in quarantine.
It applies a local policy before enrolment and verifies signed server policy after enrolment.
The server verifies device certificates on HTTPS sync and stores protection events in PostgreSQL.

The [Fedora VM test](https://github.com/OpenHATOS/zorva/commit/8c0f2a5) verifies that the server rejects sync after device revocation.
The agent shows the revoked state and continues to apply its local DNS rules.
The certificate tests cover enrolment, renewal, and revocation.
The same HTTPS endpoint serves the administrator console.
The console device page shows compliance, endpoint protection state, private mesh configuration state, and protection events.
The protection and mesh states come from the last authenticated device sync.
The device page shows the active signed feed version and the number of files in quarantine.
The fleet list shows the protection state and the quarantine count.
The device sends this data during authenticated sync.
The Fedora RPM and server image install the `zorva-server` and `zorva-relay` executables.
The `mdm-api` and `mdm-relay` executable names remain aliases.

The Helm chart deploys the Zorva server and an optional relay on Kubernetes.
The server uses a PostgreSQL database and TLS keys from Kubernetes Secrets.
The server terminates TLS and verifies device certificates.

The Fedora agent RPM installs the unified command as `zorva-cli`.
The `mdm` command name remains available for existing scripts.
The status command shows enrolment, policy checks and protection.
The Fedora test compares the old package inventory command with the new `inventory packages` command.

The Fedora agent RPM installs the Zorva desktop app as `zorva` and adds it to the application menu.
The `mdm-gui` command name remains an alias.
The desktop app reads device, compliance and protection status through the same local socket.
The Fedora test opens the installed app as the device user before enrolment.

The Fedora package tests cover download quarantine, CLI restore, Btrfs snapshot restore, and kernel process lineage.
They also cover execution blocking, startup file audit, DNS rules, and isolation from local, remote, and automatic requests.
During isolation, the agent keeps access to the verified management address.
Process lineage stays on the device.
The agent, desktop app, and CLI share the `zorva-ipc` crate.
The legacy EEP client library exports its local and upstream clients from `zorva-ipc`.
Both Rust workspaces use `zorva-core` for device management and endpoint protection types.
The agent uses `zorva-protect` for the embedded protection engines.
The `standalone` feature builds the legacy EEP executable and enables its upstream heartbeat.
The Fedora test verifies that `zorva-cli protect processes` lists observed processes for root and denies access to other users.

The `zorva-mesh` crate configures the WireGuard interface, applies grant rules, answers MagicDNS requests, and carries relay traffic.
The agent enrolls the device and verifies the signed network map before it applies the map.
The mesh tests cover direct WireGuard traffic, MagicDNS, private HTTPS, grant revocation, and operation through the authenticated relay.
The relay uses expiring device credentials.
The release test blocks direct WireGuard traffic to verify use of the packaged relay.
The release test exports the two RPMs, their SHA-256 checksums, and the source commit only after a pass.

### Crate publication

A local Cargo test built the archives for the nine unified crates.
The server archive test used a local copy of `zorva-core`.
The EEP compatibility crates stay private.
The contribution guide gives the order for the first publish.
Each crate needs a manual first publish before trusted publishing can start.

All nine crates have version `0.1.0` on crates.io.
A local Release-plz dry run with publication enabled found those versions on the registry.
A staged `0.1.1` dry run did not upload a package or verify a build.
In that staged checkout, `cargo package` verified `zorva-core` version `0.1.1`.
The `zorva-ipc` package did not build with its allowed `zorva-core` version `0.1.0`.
The source at that time used types not in the published `0.1.0` core crate.
[Commit a2eedfc](https://github.com/OpenHATOS/zorva/commit/a2eedfc) checks internal dependency versions in CI and before a release.
The check rejects the staged `0.1.0` requirements and accepts the `0.1.1` requirements.
With aligned requirements, local package checks passed for `zorva-ipc`, `zorva-protect`, `zorva-mesh`, and `zorva-cli`.
The checks used local source patches for the staged `0.1.1` dependencies.
They did not check packages from the registry or trusted publishing.
The first `zorva` package check stopped when host I/O pressure increased.
After host pressure decreased, the `zorva`, `zorva-agent`, `zorva-server`, and `zorva-relay` package checks passed.
The checks used source from commit `17fb2c6` with staged version and dependency changes.
The `client` and `server` source did not change between that commit and `a2eedfc`.
The `zorva-agent` and `zorva-server` package checks also passed with source from commit `2952b57`.
Those checks used local patches that point to extracted staged dependency archives.
The four dependency crate sources did not change between commits `17fb2c6` and `2952b57`.
Cargo used the crates.io index for other dependencies. The checks did not upload a package.
[Commit d5b0c25](https://github.com/OpenHATOS/zorva/commit/d5b0c25) adds a CI gate to the push release workflow.
For publishable packages, the gate waits for CI to pass on the same commit.
The gate stops if `main` changes, CI fails, or the wait reaches 30 minutes.
Local tests cover a pass, a failed test, timeout, API error, and a changed `main`.
A local read of the GitHub API found the current CI test in the queue.
At that time, an end-to-end test of the hosted gate and trusted publishing was necessary.
The dependency check does not prove that a complete release works.
[Commit 87e040f](https://github.com/OpenHATOS/zorva/commit/87e040f) enables publication for the nine unified crates.
The EEP compatibility crates stay private.
All nine enabled crates have version `0.1.0`, which is on the registry.
At that time, the hosted gate and trusted publisher had no end-to-end verification.
[Commit 3e0e705](https://github.com/OpenHATOS/zorva/commit/3e0e705) adds a token exchange to the manual release dry run.
The authentication action requests and revokes a temporary crates.io token.
The dry run does not upload a package.
A token exchange does not prove that each crate has the correct publisher settings.

On 2026-12-16, [CI](https://github.com/OpenHATOS/zorva/actions/runs/49738190334) passed for commit `ac8465e`.
The [release workflow](https://github.com/OpenHATOS/zorva/actions/runs/49738190296) passed its CI gate for that commit.
The workflow obtained temporary trusted-publishing tokens and published all nine crates at `0.2.0`.
It revoked the tokens after publication.
All nine downloads matched the registry checksums and were not yanked.
Each crate has a GitHub release with notes and a tag that identifies `ac8465e`.
These checks do not cover all targets or optional features.

### First Fedora release

[Zorva 0.1.0](https://github.com/OpenHATOS/zorva/releases/tag/v0.1.0) contains the Fedora 45 x86-64 agent and server RPMs.
The two-VM test passed at source commit `9479158bee7e54aac434f55aa302fd79e0ddcfeb`.
The release includes the source commit and SHA-256 checksums for the two RPMs.
The hosted checks passed after updates to the CI scan and README.
The release uses the same source and test inputs as the VM run.

### Fedora tests after 0.1.0

The packaged standalone CLI can create and list Btrfs snapshots and restore a file.
The [Fedora test](https://github.com/OpenHATOS/zorva/blob/6d6db00/tests/e2e/qemu/run-e2e.sh) checks all three actions.
It also checks that the agent rejects snapshot listing and restore for a user without root access.

The [packaged event CLI](https://github.com/OpenHATOS/zorva/commit/4777cc9) shows local events with a result limit and JSON output.
The Fedora test reads process lineage, execution blocks, and startup file changes with this command.
It checks that a user without root access cannot read the local events.

[Commit 801f926](https://github.com/OpenHATOS/zorva/commit/801f926) extends execution lineage to 64 observed ancestors.
The event shows when the walk did not reach a parentless process.
The agent does not collect ancestor command lines for this event.
Local tests cover long, missing, and cyclic ancestor chains.
A Fedora 45 cloud guest tested source commit `801f926a460c6f9d3525ff70222d6c53de7a3afe`.
The test used one guest with one virtual CPU and 1.5 GiB of memory.
The agent and CLI were debug binaries, not RPM packages.
The test blocked a binary and recorded 15 root-first ancestors with a complete lineage flag.
The test then allowed the binary with a SHA-256 rule and ran it again.
The agent SHA-256 was `b2202739a1d7dc15f7f07a0090af3e61d21175c157a3fa00a2282b7ec104a22f`.
The CLI SHA-256 was `25ccf41a526d7896d921d994c3ef678f8deb61f82e7b671a96f4b5676e8b9e92`.
[Commit 4e18e3e](https://github.com/OpenHATOS/zorva/commit/4e18e3e) adds a reusable version of the test.
The reusable script passed static checks. It was not run again during memory pressure.
A second Fedora 45 guest installed an agent RPM built from source `4e18e3ebbfc15eabe3e30f97be9b5a0374a800cf`.
The client source is the same as the source in the first test.
The RPM used debug builds. Its SHA-256 was `c35c6891b5a780c9d91ed34de11a7aac590f0240332e167de85576c660d1b168`.
The guest used one virtual CPU and 1.5 GiB of memory.
The packaged unit used a `PrivateTmp=no` drop-in for the system `/tmp` test.
The unit blocked the binary and recorded 15 ordered ancestors with a complete lineage flag.
The unit then allowed the binary with a SHA-256 rule.
[Commit fd6db39](https://github.com/OpenHATOS/zorva/commit/fd6db39) adds the RPM test mode to the script.
The test did not install the optional SELinux policy RPM or cover chains beyond the safety limit.

A later Fedora guest built and installed the current optional SELinux policy RPM.
The agent ran in `mdm_serviced_t` while SELinux and that domain were enforcing.
The agent blocked the binary and recorded an ordered chain, but the chain did not reach a parentless process.
The event correctly reported `lineage_complete: false`. The strict test did not pass.
The test did not capture an AVC that explains the missing ancestor.
A second run used an experimental process reader and had the same result. That code did not merge.
The clean-code agent RPM SHA-256 was `c35c6891b5a780c9d91ed34de11a7aac590f0240332e167de85576c660d1b168`.
The policy RPM SHA-256 was `cdc0ad32e4f87f7ab94b4bbd0c2f58cc58cc35e6536ad7396c37b160d60ed194`.
[Commit 111fcb9](https://github.com/OpenHATOS/zorva/commit/111fcb9) adds the enforcing-policy test mode.
A diagnostic guest repeated the test with the same clean-code agent RPM and enforcing policy.
The test disabled SELinux `dontaudit` rules only in the disposable guest.
The missing parent was an `sshd-session` process in `sshd_session_t`.
The audit log showed no agent domain AVC and reported zero lost events.
This result does not identify the cause of the incomplete chain.
[Commit fb8b9e2](https://github.com/OpenHATOS/zorva/commit/fb8b9e2) adds this diagnostic mode.
The RPM was built from code at commit `111fcb9`, before later changes to `main`.
A later guest confirmed that the missing parent was still active after the event.
Its `comm` and `stat` files were visible in the agent mount namespace.
The test could not run a file-read probe in the agent domain.
The probe failed when it tried to start `cat`, before it could read the files.
[Commit 679c5e4](https://github.com/OpenHATOS/zorva/commit/679c5e4) adds the namespace check.
An instrumented agent reported `Permission denied` for the missing parent `comm` file.
A second test used a candidate agent that read the name from `stat`.
That agent reported `Permission denied` for the same parent `stat` file.
The candidate did not complete the lineage and did not merge.
Both agents ran in the enforcing `mdm_serviced_t` domain.
The second test replaced the RPM agent binary and recorded its SHA-256.
The audit log reported zero lost events in each test.
[Commit 18326e1](https://github.com/OpenHATOS/zorva/commit/18326e1) adds debug logs and replacement binary support for diagnosis.
A later test recorded the agent credentials and the `/proc` mount.
The agent had UID and GID zero and shared the parent user namespace.
The agent effective capability mask was `000001ffffffffff`.
The `/proc` mount options did not show a `hidepid` setting.
The test again reported `Permission denied` for the parent `comm` file.
These observations do not identify the access cause.
[Commit abb3d18](https://github.com/OpenHATOS/zorva/commit/abb3d18) adds these guest diagnostic checks.
A later guest test recorded the credentials of the thread that read the parent.
The thread had UID and GID zero and effective capability mask `000001ffffffffff`.
The thread ran in the enforcing `mdm_serviced_t` domain.
The read of the parent `comm` file again returned `Permission denied`.
The captured audit output reported zero lost events and no agent domain AVC.
The replacement agent binary SHA-256 was `ea8fc4daa6354120374997aff5d149cd90a7d9f58724f87014a969556a2a5453`.
The strict lineage check did not pass.
The access cause and a correction still need investigation.
The access limit needs diagnosis. Do not claim a complete lineage for that confined case.

### Fedora enforcing FIM check

A Fedora 45 guest tested the descriptor-based FIM scanner from commit `1bc348e`.
The guest used one virtual CPU and 1.5 GiB of memory.
The test installed the agent RPM and optional SELinux policy RPM.
The test replaced the agent binary with a debug build of the new code.
The replacement binary SHA-256 was `c3d20bd92268e108772d9113f7eab248325d50a6cdb2b5985b940b7a9d72bc7b`.
SELinux enforced the `mdm_serviced_t` domain during the test.
The agent initialized the FIM baseline for `/etc/sudoers.d`.
The agent recorded an Added event and a Modified event for the test file.
The guest disabled `dontaudit` rules for diagnosis.
This check did not assess all SELinux denials or test the final release RPM.
[Commit ce62c23](https://github.com/OpenHATOS/zorva/commit/ce62c23) adds this guest test mode.

### External analysis status

The [external analysis run](https://github.com/OpenHATOS/zorva/actions/runs/49667410014) for commit `33fe528` skipped SonarQube Cloud and Snyk.
This run does not show Sonar or Snyk analysis coverage.
CodeRabbit submitted review comments on [PR 68](https://github.com/OpenHATOS/zorva/pull/68) and [PR 69](https://github.com/OpenHATOS/zorva/pull/69).
These reviews do not show coverage for commits that go directly to `main`.
Issue [23](https://github.com/OpenHATOS/zorva/issues/23) stays open for the service coverage check.
The [CI run for commit `33fe528`](https://github.com/OpenHATOS/zorva/actions/runs/49667409573) was queued on 2026-12-15.
New pushes cancelled earlier CI runs, which included the run for the FIM scanner change.
The [documentation run for commit `1bc348e`](https://github.com/OpenHATOS/zorva/actions/runs/49665044715) built the site.
Its Pages deployment was queued at the time of this check, and the run was later cancelled.
The [documentation run for commit `cfa5082`](https://github.com/OpenHATOS/zorva/actions/runs/49672969134) later passed.
Those runs did not verify the later code on `main` at the time of that check.
The [CI run for commit `3815286`](https://github.com/OpenHATOS/zorva/actions/runs/49673713848) later passed all jobs.
That run includes the Rust client, Windows client and server checks.

[Commit 17fb2c6](https://github.com/OpenHATOS/zorva/commit/17fb2c6) gives each PostgreSQL integration test an isolated schema.
With a shared schema, seven tests failed after earlier tests left fixtures in the database.
A local test on PostgreSQL 18 passed all 40 tests with the new procedure.
The local test used a disposable container with one CPU and a 512 MiB memory limit.
A repeat on commit `3e0e705` passed all 40 isolated PostgreSQL tests.
This result does not replace a hosted CI test or a Fedora VM test.
At the same commit, the local server library tests passed 142 tests and skipped 45 ignored tests.
The local protection library tests passed 121 tests and skipped one ignored test.
These tests do not verify the Fedora execution guard on the current commit.
At this check, the [hosted CI test](https://github.com/OpenHATOS/zorva/actions/runs/49718188380) stayed in the queue.

The MDM designs now have Zorva drafts for [check packs](RFC-0002-Check-Packs-Security-Baselines) and [private access](RFC-0003-Private-Access-Mesh-MagicDNS-and-TLS).

The Fedora test also uses `mdm protect isolate` and `mdm protect unisolate`.
It checks that an unprivileged request fails and authenticated management sync continues during isolation.

The Fedora test uses `mdm protect dns-bypass enable` and `mdm protect dns-bypass disable`.
The test verifies that the firewall blocks direct DNS while the local DNS filter stays available.
The test verifies that a user without root access cannot change this setting.

The Fedora test uses `mdm protect rules` on a standalone device.
The test verifies that a user with root access can add, list, and remove rules.
The test verifies that an allow rule takes priority over a DNS block rule.

### Compose and Quadlet

The Fedora 45 guest test starts the same server image with Compose and Quadlet.
The test verifies PostgreSQL readiness, certificate validation, and access to the console.
The test also verifies that the server uses the same policy signing key after a restart.
See the [administrator deployment guide](https://openhatos.github.io/zorva/admin/overview/#run-the-server-with-compose-or-quadlet).

### Backup and restore

The Fedora two-VM test makes an encrypted server backup.
The test verifies that the server rejects a backup without a master key.
The test recovers the device CA and policy signing keys.
The test restores device assignments and protection events to a separate PostgreSQL database.
The test verifies that a PostgreSQL permission error stops the restore.

### CA-pinned enrolment

The administrator console can create a code with its HTTPS origin.
The Fedora test uses the packaged desktop app to enrol the mesh peer with a single-use code.
The app masks the code in the input field and clears the field when the user submits the code.
The agent rejects an incorrect CA fingerprint before it sends the code.
The peer uses the policy signing keys from the code after a restart.
The test verifies authenticated sync and mesh access on the enrolled peer.
A PostgreSQL test verifies that only one of two simultaneous requests can use the same single-use code.

### Rollout rings and audit

The Fedora test uses PostgreSQL and an enrolled device to check rollout health.
The test verifies that a canary ring moves to pilot with no device errors.
The test adds an error and verifies that a second ring stops.
The server saves the device counts and adds the transition to the audit log.

### SELinux audit

The Fedora VM audit loads the inherited SELinux policy for the Zorva agent.
The agent runs in the permissive `mdm_serviced_t` domain with `NoNewPrivileges` active.
SELinux stays enforcing for the guest.
The test saves the audit events for review before the policy enters the RPM.

The policy gives the agent access to the DNS port and the netfilter socket.
It also gives the agent access to its SQLite memory maps and fanotify permission events.
The persistence scanner has read access to systemd unit files and drop-ins.

The `selinux.recent_denials` check counts denial events in the preceding ten minutes.
The check reports the count and the limit. The audit records stay on the device.
The [Fedora audit test](https://github.com/OpenHATOS/zorva/commit/a01f3ab) verifies the check with actual audit events.

### GNOME notifier

A Fedora 45 VM installed the agent RPM from source commit `24ed5c9`.
GDM started a Wayland session for a device user.
The Zorva notifier started at login and reported standalone protection status on the session bus.
The Fedora AppIndicator extension showed the Zorva icon in the GNOME panel.
The agent quarantined the EICAR test file. GNOME showed the quarantine notification.

### Fedora SELinux policy RPM

The [SELinux policy RPM](https://github.com/OpenHATOS/zorva/commit/2d08b30) loads the policy for the agent.
The Fedora test installs and upgrades the policy RPM.
The test confirms that SELinux enforces the agent domain after each operation.
The test removes the policy RPM and checks the agent file label and the local socket.

The enforcing test covers local protection before enrolment and signed policy after enrolment.
It also checks WireGuard, MagicDNS and the authenticated relay.
The [Fedora release recipe](https://github.com/OpenHATOS/zorva/commit/36f66dd) exports the agent, server and policy RPMs after the test passes.
The export includes the source commit and a SHA-256 checksum for each RPM.

The two-VM release test passed at commit `24ed5c9e19e49f457547e8142461f4772b71b2f1`.
SELinux enforced the agent domain during the test.
The Fedora user opened the protection views. `zorva-relay` carried private HTTPS.
The hosted checks also passed. [CI](https://github.com/OpenHATOS/zorva/actions/runs/48574301982) and [CodeQL](https://github.com/OpenHATOS/zorva/actions/runs/48574301077).

The candidate export contains this checksum manifest.

```text
216f2be55b00d5437e57747145f55b29c16e375057b924874129d08a214427e2  SOURCE_COMMIT
2da8403fd976435b5d6e4295aefdac30a4ca017459ce3c1f2dece507bddc9f06  ./zorva-agent-0.1.0-9.fc45.x86_64.rpm
242b81675ad4b8bb14dd4c2b86d2717be3a84c8f59320e589f0031b08aee62f7  ./zorva-agent-selinux-0.1.0-2.fc45.noarch.rpm
c10fa35eedaeb875eb4941565b5228645ebc30df708c53dabb3ad93f9e7c122b  ./zorva-server-0.1.0-2.fc45.x86_64.rpm
```

### Fedora candidate from Thor

Thor built and ran the two-VM Fedora 45 release test at commit `7acc8f543b28df126367672c7ad43dbf82702617`.
The test passed with SELinux enforcement and the desktop protection views.
The test used `zorva-relay` for private HTTPS.
The manifest below gives the checksums for the three RPMs.
The hosted checks passed. [CI](https://github.com/OpenHATOS/zorva/actions/runs/48577913825) · [CodeQL](https://github.com/OpenHATOS/zorva/actions/runs/48577911392)
The [Fedora pre-release](https://github.com/OpenHATOS/zorva/releases/tag/v0.1.0-fedora.1) publishes the three RPMs and this manifest.
The release tag points to `7acc8f5`, not the current `main`.
The RPMs are unsigned. The checksums identify corruption but do not authenticate the publisher.
The release assets have the same SHA-256 values as the manifest below.

```text
fc723fe9b39e231dcc27a1c3b20cca74a24f0917d025e9aaa9e9ece8dcc32805  SOURCE_COMMIT
34e683479535c22d59520d22f1e4f7ca9f8b30f3be44207869485b50b3ce228d  ./zorva-agent-0.1.0-9.fc45.x86_64.rpm
e67fe1df4e5e8627f66326a6423dc9893d8ec4bfef0240ccf914dc22b76c4dec  ./zorva-agent-selinux-0.1.0-2.fc45.noarch.rpm
29f9fe557fc23ac1a92312ed761275f4f8a86875595d220a91fdec019dc90879  ./zorva-server-0.1.0-2.fc45.x86_64.rpm
```

### Protection policy and offline operation

The Fedora test verifies DNS bypass settings from a local policy before enrolment.
The test also verifies DNS bypass settings from a signed policy after enrolment.
After a restart without the server, the agent applies the saved policy.
The agent keeps protection events when policy stops upload.
When policy permits upload again, the server receives the test event once.

### Device sync and certificate renewal

The server requires a valid device certificate for device sync and certificate renewal.
The certificate must belong to the device in the request.
A bootstrap request can create a device identity only when its device ID is new.
The Fedora test verifies device sync and event upload through the packaged HTTPS server.
The agent uses HTTPS for requests to its management server.
The agent can do local checks and apply its saved policy if the configured URL uses HTTP.
A test verifies that the agent does not connect to a saved HTTP URL.

### Shared bundle verification

The agent uses one Ed25519 module to verify policy and threat feed bundles.
The server uses the same module to sign policy bundles.
A test compares policy keys and signatures from the previous and current implementations.
The Fedora test applies a signed policy through device sync.

### Signed threat feeds

An administrator sets the threat feed verification key in the agent service.
The Fedora test applies a signed feed before enrolment.
The test verifies that the agent rejects a change to the signed feed.
After a restart, the agent verifies and loads the saved feed.

The packaged CLI can refresh local indicators and apply a signed feed.
It can also list the recorded Linux startup and scheduled configuration entries.
The Fedora test checks these commands before enrolment.
The agent restricts feed changes and access to the audit baseline to root.

### Migration acceptance tests

- **Phase 1.** Compile both workspaces in CI with the exact Rust version in ADR-0004 after acceptance.
- **Phases 2 and 5.** Check Essentials, Recommended and Strict. Check enforcement preview, confirmation and the circuit breaker. Check time-limited exceptions and compliance reports.
- **Phase 3.** Run the 13 EEP guest tests against the unified agent.
- **Phase 3.** Apply local policy on a device that has never enrolled. The local policy file is new Zorva work. Disconnect an enrolled device from the server. Make sure that the last verified policy still applies. Check local results and fix steps on each device.
- **Phase 4.** Run the isolation and DNS tests in section 9. Check the behavior in ADR-0002 and ADR-0003 after acceptance.
- **Phase 5.** Check signed remote commands, rollout rings and the audit log. Deploy with Compose and with Quadlet. Restore a backup. Enrol a device with a CA-pinned code.
- **Phase 6.** Check direct mesh access and relay access. Check MagicDNS, internal ACME TLS and access grants that use check results.
