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
The reservation does not cover DNS names or bootstrap allocation.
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

### Existing deployments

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
- What recovery response can safely support a lost enrollment response?
- How does an operator migrate a legacy bootstrap peer with no assignment record?
- How will the signed map represent management addresses and key rotation?
- How can the agent test a replacement peer before it changes the active interface?
- Which management addresses must the administrator reserve when DNS has more than one answer?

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
