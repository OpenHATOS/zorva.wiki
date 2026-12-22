# RFC-0007: Bootstrap Address and Management Peer

- **Status:** draft
- **Date:** 2026-12-15
- **Authors:** Zorva contributors
- **Reviewers:** Not yet assigned
- **PRD:** None
- **Target milestones:** None
- **Tracking issues:** [Zorva #26](https://github.com/OpenHATOS/zorva/issues/26)
- **Background research:** [RFC-0003](RFC-0003-Private-Access-Mesh-MagicDNS-and-TLS)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

## 1. Summary

This RFC proposes one durable address assignment for bootstrap and mesh registration.
It also keeps the management peer when the agent applies a mesh map.
The proposal covers the server, the local agent, and the upgrade path.

## 2. Motivation

The current bootstrap derives a slot from part of the device ID.
Different device IDs can have the same slot.
An earlier IPv4 conversion mapped slots 255 and 256 to the same address.
[Commit a5a69f4](https://github.com/OpenHATOS/zorva/commit/a5a69f4) corrects the conversion for new assignments.
The mesh registration path keeps the stored address of an existing node.
[Commit 7084018](https://github.com/OpenHATOS/zorva/commit/7084018) reserves a literal private management IP for mesh registration.
An existing node with that address gives a conflict error and keeps its address.
[Commit 6b3ca04](https://github.com/OpenHATOS/zorva/commit/6b3ca04) adds explicit management IP reservations for DNS names.
The bootstrap and mesh paths check those configured addresses.
The server does not resolve the DNS name or find unlisted addresses.
The mesh registration path selects an address from a different set of mesh nodes.
It can select a different address for the same device.
The mesh apply path can replace the peer that gives access to the management server.
The mesh firewall can also deny that path when it applies grant rules.
These conditions can cause a loss of management access or a duplicate address.

## 3. Goals and non-goals

### Goals

- Give each enrolled device one address assignment for bootstrap and mesh.
- Keep the address of each existing registered mesh node.
- Keep the management path during mesh map changes and agent restarts.
- Show failures and recovery status to the administrator.

### Non-goals

- Change the address of an existing node without an explicit migration.
- Use a hosted service for address allocation or recovery.
- Treat a WireGuard peer as active because a database row exists.

## 4. Requirements

| ID | Requirement | Implements |
|----|-------------|------------|
| RFC-0007-R1 | When public enrollment succeeds, the server SHALL assign an overlay address to the device in durable storage. | Issue #26 |
| RFC-0007-R2 | While an address assignment is active, the server SHALL NOT assign that address to another device. | Issue #26 |
| RFC-0007-R3 | When the server allocates an address, the server SHALL exclude each configured management address and each existing mesh address. | Issue #26 |
| RFC-0007-R4 | When a bootstrap device registers for mesh, the server SHALL return its existing bootstrap address. | Issue #26 |
| RFC-0007-R5 | When a registered mesh device upgrades, the server SHALL retain its stored address. | Issue #26 |
| RFC-0007-R6 | When a mesh map changes, the agent SHALL retain a verified path to its private management endpoint. | Issue #26 |
| RFC-0007-R7 | When a server restarts, the server SHALL reconcile each active bootstrap peer with its durable assignment. | Issue #26 |
| RFC-0007-R8 | When an enrollment code is invalid, expired, exhausted, or revoked, the server SHALL NOT create an assignment or a peer for that request. | Issue #26 |
| RFC-0007-R9 | When peer setup fails after an assignment, the server SHALL retain the assignment until it can verify peer cleanup. | Issue #26 |
| RFC-0007-R10 | When a retry refers to a completed enrollment, the server SHALL NOT create a second assignment or a second peer. | Issue #26 |
| RFC-0007-R11 | When existing assignments conflict, the server SHALL report the conflict. | Issue #26 |
| RFC-0007-R12 | While the management server is unavailable, the agent SHALL retain its last verified management peer and policy. | Issue #26 |
| RFC-0007-R13 | When the management peer changes, the agent SHALL verify the replacement before it removes the previous path. | Issue #26 |
| RFC-0007-R14 | When concurrent enrollments or registrations request addresses, the server SHALL serialize allocation across server processes. | Issue #26 |
| RFC-0007-R15 | When a device is unenrolled, the server SHALL remove its peer before it makes the address available for reuse. | Issue #26 |
| RFC-0007-R16 | When a local user views mesh status, the agent SHALL show whether the management path is active or degraded. | Issue #26 |
| RFC-0007-R17 | When existing assignments conflict, the server SHALL NOT silently reassign either device. | Issue #26 |
| RFC-0007-R18 | When the agent applies mesh firewall rules, the agent SHALL permit the verified private management path. | Issue #26 |
| RFC-0007-R19 | While the device is isolated, the agent SHALL preserve the active isolation policy during management recovery. | Issue #26 |
| RFC-0007-R20 | When a network tool exceeds its deadline, the agent SHALL request termination and report the failure. | Issue #26 |

## 5. Guide-level explanation

The administrator sets the private management address and the public enrollment origin.
The server reserves the management address.
The server gives each device an address from the remaining pool.
The device keeps that address when it joins the mesh.
The local status shows the management path and its errors.
If the server finds an address conflict, it reports the affected devices.
The administrator resolves a conflict through a documented migration procedure.

## 6. Reference-level explanation

### Address ownership

The server stores an assignment with the device ID, address, public key, and lifecycle state.
The same allocation authority serves enrollment and mesh registration.
The authority uses a database transaction and a uniqueness constraint.
It also accounts for existing mesh nodes and reserved management addresses.
The in-memory store uses the same rules with its write lock.
The first version imports existing `mesh_nodes` addresses without change.
The import checks for conflicts before it accepts new public enrollments.
A conflict stops the affected allocation and gives an administrator a recovery path.

### Enrollment and recovery

The server checks the code and device identity before an assignment.
[Commit ec41d99](https://github.com/OpenHATOS/zorva/commit/ec41d99) adds an identity signature for the device WireGuard key.
The signature covers a domain separator, the device ID, and the decoded public key.
The server checks the signature before it provisions a peer.
The RPM has an optional systemd drop-in for `CAP_NET_ADMIN`.
[Commit 7d04a52](https://github.com/OpenHATOS/zorva/commit/7d04a52) adds the drop-in and its instructions.
The capability gives the server broad control of the host network.
An isolated test used a non-root process with this capability to add and remove a WireGuard peer.
The test used isolated user and network namespaces.
The test did not use the packaged systemd service or a VPS.
[Commit dd04234](https://github.com/OpenHATOS/zorva/commit/dd04234) adds `wireguard-tools` to the server container image.
A disposable Debian container installed the package and ran `wg --version`.
That test did not build the complete image or change a host peer.
An isolated rootless Debian container also added a peer to its own WireGuard interface.
The test used UID `65532` and an ambient `CAP_NET_ADMIN` capability.
It did not test the complete server image, host network access, or a VPS.
The package is a GPL-2 executable. The server starts it as a different process.
The agent update must precede the server update for bootstrap enrollment.
This signature does not give a replay or lost-response recovery procedure.
The server records a durable intent before it changes a host peer.
The server does not release an address while a peer can use it.
The design must give the transaction boundary for the code, certificate, and assignment.
The design must give the retry procedure if the client does not get the response.
A retry must prove the same device identity and must not add another peer.
The peer operation and the database transaction cannot form one atomic operation.
A recovery worker reconciles operations that did not complete before the server stops.
If cleanup fails, the status shows an error and the address stays reserved.
The server must also reconcile peers when the WireGuard interface starts again.

### Proposed assignment records and transaction

This section is a draft proposal. The current server does not use this transaction.
The database keeps one assignment for each device and one unique active assignment for each address.
It stores the device ID, canonical IPv4 address, optional IPv6 address, WireGuard public key, and assignment state.
It also stores the authenticated device identity key and the generation of the assignment.
The assignment remains reserved during setup, removal, and error recovery.
A database constraint rejects a second active assignment for the same address or WireGuard key.
The allocator also checks the current mesh nodes, configured management addresses, and the host peer inventory.
The inventory includes unknown peers and all of their allowed IP ranges.
An unknown peer is an exclusion, not proof that the peer belongs to Zorva.

The database transaction locks the enrollment code and the shared allocation authority.
It checks the code, identity proof, management reservations, and existing assignments with those locks.
It then records the code use, device, certificate metadata, assignment, and peer intent in one transaction.
The transaction also records the public response data needed for a retry.
The certificate has no device private key. The device keeps its private keys locally.
The transaction commits before the server changes the host peer.
If the transaction fails, the server does not change the host peer.

Mesh registration uses the same allocation authority and lock sequence.
A device with an assignment keeps that address during registration.
A registration with a different WireGuard key stops until a key rotation procedure exists.
An existing mesh address stays unchanged during import.
The import stops and reports duplicate or inconsistent records.
The import does not assign ownership to an unknown host peer from its address alone.

### Proposed peer state and recovery

The proposed assignment states are `pending`, `active`, `removing`, and `conflict`.
`pending` reserves the address and records the peer operation before the host change.
The server moves an assignment to `active` only after it checks the host peer.
`removing` keeps the address reserved until the host peer is missing.
`conflict` keeps the address reserved and shows the operator an error.
[Commit e6b73ae](https://github.com/OpenHATOS/zorva/commit/e6b73ae) gives host peer commands a time limit and limits error output.
The server signs the bootstrap before it starts the host command.
The current server does not yet keep a durable assignment or fence concurrent host operations.
The shared-token CSR path adds the peer before it stores the device and certificate.
If the storage operation fails, that path does not remove the peer.
The server cannot safely remove a peer without proof of ownership.
A peer timeout gives an unknown result. It does not release the assignment.
The worker reads the host peer after a timeout or start before it changes the peer again.

A per-interface host lock serializes host operations across server processes.
The operation keeps that lock until its child process exits.
A database lease alone does not stop a child process after its parent stops.
The design must test lock retention during process termination and host restart.
A local process test used `flock --exclusive --no-fork` from util-linux 2.42.4.
The lock stayed active after the launcher stopped and until the child process exited.
This test did not use `wg`, systemd, containers, or a host restart.
It does not prove shared lock paths, peer ownership, or safe network recovery.
The worker checks the assignment generation before it changes the peer or completes a state transition.
The worker does not remove or replace a peer without proof of ownership.
The worker releases an address only after it confirms peer removal and the end of older operations.

### Proposed lost-response recovery

A failed response does not create a second device, certificate, assignment, or peer.
The transaction stores the public certificate and signed response for a fixed recovery interval.
A recovery request uses the enrollment code and a new server challenge.
The device signs the challenge, server origin, device ID, and WireGuard key with its identity key.
The server checks that proof against the identity and assignment in the committed transaction.
The server gives the stored response only for the same code, identity, and WireGuard key.
The server rejects an expired challenge, an expired recovery interval, and a revoked code.
The recovery interval does not extend when the device retries.
The existing static CSR and key signatures do not prove freshness.
The challenge format, rate limit, and code revocation policy need review.

The current in-memory store does not survive a server start.
A durable local store or an explicit limit on public bootstrap is necessary for the same recovery guarantee.
The selection is not yet complete. An in-memory lock alone cannot give recovery after a server start.

### Implemented server bootstrap allocation, peer fencing, and recovery

[PR #168](https://github.com/OpenHATOS/zorva/pull/168) implements the durable server bootstrap address allocator, per-interface WireGuard fencing, startup reconciliation, and public lost-response recovery (#149).

- Migration `0039_bootstrap_assignments.sql` adds `bootstrap_address_assignments` (`pending`, `active`, `removing`, `conflict` states with unique IPv4 and WireGuard public key constraints and generation counters) and `bootstrap_recovery_challenges`.
- `server/crates/zorva-server/src/bootstrap_alloc.rs` locks `bootstrap_address_assignments` and `mesh_nodes` together in PostgreSQL (and uses the shared write lock in memory), excludes management reservations, existing mesh rows, and full IPv4 prefixes of unknown host peers, and preserves legacy `mesh_nodes` addresses without silent reassignment.
- `WireGuardHostBackend` acquires a per-interface OS file lock before host operations, verifies that no other peer already routes the assigned `/32` before `wg set`, confirms peer presence via `wg show <iface> dump` before transition to `active`, and keeps `removing` assignments reserved until peer absence is verified.
- Code redemption stores the public enrollment response atomically in the same transaction as the device, certificate, and code use.
- Public recovery endpoints (`POST /api/v1/enroll/recovery/challenge` and `POST /api/v1/enroll/recovery/complete`) verify the enrollment code, device revocation status, single-use challenge, and Ed25519 identity signature over the server origin, challenge, device ID, and WireGuard key without creation of a second device or peer.
- Startup reconciliation imports non-revoked legacy `mesh_nodes`, repairs pending peers, completes deferred removals, and flags conflicts without overwrite.

### Recovery test boundaries

[Commit c86c261](https://github.com/OpenHATOS/zorva/commit/c86c261) tests rejected enrollment codes against an isolated WireGuard interface.
Invalid, expired, exhausted, and reused codes do not change the peer list in that test.
An active code adds a peer in the same test.
The test uses the in-memory store and sends requests through the public router in the same process.
It does not test a network listener, PostgreSQL, or a VPS.

Tests stop the server before and after the transaction commit and each host operation.
Tests repeat the same request and also change the code, identity, key, and challenge.
Tests run concurrent allocations in separate server processes and check database uniqueness.
Tests cover host peers with overlapping ranges, unknown ownership, and changed management DNS answers.
Tests stop a worker while its child operates and check that a later worker cannot overtake it.
Tests keep an address reserved after an unknown peer result or a failed removal.
Tests import legacy mesh nodes without address changes and report conflicting host peers.

### Mesh registration and the management peer

Mesh registration reads the device assignment and keeps its IPv4 address.
The registration path checks that the public key agrees with the assignment.
A key change uses an authenticated and recoverable procedure.
The procedure is not yet specified.

[Commit d28293e](https://github.com/OpenHATOS/zorva/commit/d28293e) keeps the signed bootstrap after a successful handoff.
After a start, the agent checks the signature, device ID, and management origin.
The status does not claim that the saved peer is active.
[Commit 892ba0b](https://github.com/OpenHATOS/zorva/commit/892ba0b) stops mesh updates when a bootstrap is present.
The agent keeps the owned interface during a normal stop.
[Commit a8f4ff3](https://github.com/OpenHATOS/zorva/commit/a8f4ff3) adds recovery before sync.
The agent verifies the saved bootstrap and device key.
It creates the interface only when no interface uses that name.
It does not replace an existing route or change the firewall.
Recovery stops while host isolation is active.
The agent reports a recovery failure and retries on a later sync.
[Commit 8a69019](https://github.com/OpenHATOS/zorva/commit/8a69019) tests WireGuard recovery in isolated network namespaces.
The tests check route conflicts and traffic after interface removal and recovery.
A Fedora enrollment and authenticated sync test is still necessary.
Mesh updates stay blocked until the agent can keep the management path.
The design keeps the signed bootstrap until a verified replacement is active.
A mesh map must not remove the only peer for the private management endpoint.
The design must give the management peer and its allowed IPs in the signed data.
It must give route precedence when a device peer and the management peer overlap.
The firewall must permit the verified management endpoint without a general bypass for other traffic.
The agent tests the replacement path before it removes the previous peer.
The agent retains the previous verified configuration when the test fails.
[Commit abe34f9](https://github.com/OpenHATOS/zorva/commit/abe34f9) gives each mesh network command a time limit.
The agent requests termination of the direct child if the command exceeds its limit.
The agent also limits the output from each command.
[Commit 0d174ed](https://github.com/OpenHATOS/zorva/commit/0d174ed) keeps an existing owned interface if configuration fails.
The failed operation can still change peer or firewall configuration.
Rollback and management path tests remain necessary.
This does not yet implement management peer recovery.
The recovery design must coordinate isolation changes and network changes.
It must not hold a state lock across an operation with no time limit.
The agent attempts to restore a missing management interface before sync.
An existing interface is not proof that the management peer is active.

[PR #162](https://github.com/OpenHATOS/zorva/pull/162) completes the agent management-peer preservation path (#150).
During a mesh map update, the agent keeps or merges the verified management peer with exact host allowed IPs and rejects any non-management peer that overlaps a private management endpoint.
The mesh `nftables` grants chain permits only the verified private management IP and TCP port, and it does not touch host isolation chains.
After a mesh update or replacement peer change, the agent checks the private `/readyz` endpoint over `wg-mdm0`.
If that check fails, the agent restores the last verified mesh configuration or bootstrap peer and reports a `degraded` management path.
Mesh updates stay paused while host isolation is active or while an initial handoff is pending.
Before sync, bootstrap recovery restores a missing `wg-mdm0` interface without changes to host isolation chains and revalidates saved peers after restart.
`zorva-cli net status` shows the `active`, `degraded`, or `not configured` management path state.
Isolated Linux network-namespace tests verify peer preservation, exact grants, host-isolation retention, and rollback.

### Existing deployments

The server rejects a derived bootstrap address that equals the literal management IPv4 address.
[Commit 104e1b8](https://github.com/OpenHATOS/zorva/commit/104e1b8) adds this check before peer setup.
The server does not select a replacement address for that request.
This check does not resolve DNS names or prevent collisions between devices.
[Commit 6b3ca04](https://github.com/OpenHATOS/zorva/commit/6b3ca04) accepts a list of management IPv4 and IPv6 addresses.
The server rejects a bootstrap conflict and excludes the list during mesh allocation.
Memory and PostgreSQL tests cover mesh reservation and an existing node conflict.
A bootstrap test covers an explicit IPv4 reservation for a DNS origin.
An administrator must keep the list current when DNS changes.
The server does not check unknown host peers or make bootstrap allocation atomic.
The server also rejects a bootstrap address that a registered mesh node uses.
[Commit fe273ea](https://github.com/OpenHATOS/zorva/commit/fe273ea) adds that check.
The server also rejects a public key that a registered mesh node uses.
[Commit 335b50e](https://github.com/OpenHATOS/zorva/commit/335b50e) adds that check.
The checks do not include unknown host peers.
The checks and peer setup are not atomic.
Concurrent registration can cause a conflict.

Existing `mesh_nodes` rows stay authoritative for their devices.
The migration must not derive a new address for an existing node.
The server checks for conflicts with configured management addresses and known bootstrap peers.
A legacy bootstrap peer might not have a durable assignment in the database.
The migration needs an inventory and an explicit conflict procedure for those peers.
It must not infer ownership from an address alone.
A rollback must keep the database and host peer data needed for recovery.

## 7. Mission alignment

- **Client without a server:** The agent keeps the last verified policy and peer when it is offline.
- **Self-hosting:** A self-hosted server uses its own database and WireGuard interface.
- **Transparency to the device user:** Local status shows the management path and its errors.
- **License zone:** Shared protocol types stay permissive. Server code stays AGPL-3.0-only. Client code stays MIT OR Apache-2.0.

## 8. Security and privacy

The device certificate and signed bootstrap bind the device identity to its key.
The server stores the public key and the address for peer management.
It does not keep the device WireGuard private key.
A code retry must not grant access to a different device or key.
The agent accepts management peer data only after signature verification.
The server must not remove a peer that it cannot identify as its own.
If the peer update fails, the system reports an error.

## 9. Testing

Unit tests cover the address boundaries, existing assignments, reserved addresses, and key conflicts.
Database tests cover concurrent requests and uniqueness for memory and PostgreSQL.
Error tests cover each boundary between code redemption, durable intent, peer setup, and response.
Recovery tests cover server, interface, and agent starts.
Migration tests cover existing nodes, unknown peers, conflicts, and rollback.
A Fedora 45 VM test checks enrollment, mesh registration, and continued private sync.
The VM test stops public HTTPS after enrollment and checks the policy and event transfer.
The VM test uses one bounded guest where possible.
The tests map each requirement in section 4 to an assertion.

## 10. Drawbacks

The server needs durable allocation and reconciliation state.
The migration needs host peer inventory and a conflict procedure.
If cleanup fails, an address can stay reserved until an administrator acts.

## 11. Rationale and alternatives

- A durable assignment can survive a restart and enforce uniqueness.
- The slot conversion now gives a different IPv4 address for each usable slot.
A hash of the device ID cannot prevent two devices from selecting the same slot.
- A separate bootstrap pool does not preserve the address during mesh registration.
- A silent reassignment can interrupt management traffic.

## 12. Prior art

RFC-0003 defines the signed mesh map and local mesh apply path.
The current `mesh_nodes` store keeps assigned addresses for registered nodes.
It does not reserve the bootstrap assignment.

## 13. Unresolved questions

- Which host peer inventory method can prove that a peer belongs to Zorva?
- How can the server restore peers after an interface restart without changing other owners' peers?
- What challenge format, rate limit, and revocation policy will the lost-response recovery endpoint use?
- Which durable local store will support public bootstrap without PostgreSQL?
- How does an operator migrate a legacy bootstrap peer with no assignment record?
- How will the signed map represent management addresses and key rotation?
- How can the agent test a replacement peer before it changes the active interface?
- How can the server find a missing or changed management DNS address without an incorrect reservation?

## 14. Future possibilities

The design can use more overlay pools after the migration and recovery rules are complete.

## 15. Implementation plan

1. Specify the assignment schema, ownership proof, and recovery state machine.
2. Add migration checks for existing nodes and management addresses.
3. Add atomic allocation and reconciliation for the two server stores.
4. Make mesh registration use the bootstrap assignment.
5. Keep and verify the management peer during map changes.
6. Add unit, recovery, concurrency, and bounded Fedora VM tests.
7. Update the administrator guide when the code change merges.
