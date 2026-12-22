# RFC-0009: Process Network Attribution

- **Status:** implemented
- **Date:** 2026-12-15
- **Authors:** Zorva contributors
- **Reviewers:** Not yet assigned
- **PRD:** None
- **Target milestones:** None
- **Tracking issues:** [Zorva #14](https://github.com/OpenHATOS/zorva/issues/14)
- **Background research:** None

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

## 1. Summary

This RFC defines local process attribution for blocked network events.
It also defines the conditions for per-application egress policy.
Issue #14 implements both capabilities in `zorva-protect`, `zorva-agent`, `zorva-core`, `eep-cli`, `eep-gui`, and `zorva`.

## 2. Motivation

Issue #14 asks the agent to identify the process for blocked network traffic.
It also asks for optional per-application allow and deny rules.
An administrator needs a result that does not assign an event to the wrong process.
The device user also needs to know when network attribution is active.

## 3. Goals and non-goals

### Goals

- Identify a process only when the agent has sufficient evidence.
- Attribute outbound TCP and UDP traffic to its process when evidence is available.
- Permit an administrator to set local per-application egress rules.
- Keep attribution and enforcement available without a server.
- Show collection, enforcement, and degraded states to the device user.

### Non-goals

- Record packet payloads, message content, or a browsing history.
- Claim attribution for every event when the kernel does not provide evidence.
- Claim a DNS request and a later network connection have the same owner without proof.
- Replace unrelated firewall rules or administrator configuration.

## 4. Requirements

| ID | Requirement | Implements |
|----|-------------|------------|
| RFC-0009-R1 | When the administrator enables attribution, the agent SHALL show its active state to the device user. | Issue #14, mission |
| RFC-0009-R2 | When the agent cannot prove the process identity for an event, the agent SHALL report the identity as unknown. | Issue #14 |
| RFC-0009-R3 | When the agent records an attributed block, the agent SHALL include the available process ID, executable path, and user ID. | Issue #14 |
| RFC-0009-R4 | When the attribution collector loses events or fails, the agent SHALL report a degraded state. | Issue #14 |
| RFC-0009-R5 | When a per-application rule is active, the agent SHALL enforce it locally without a server connection. | Issue #14, mission |
| RFC-0009-R6 | When an administrator changes an egress rule, the agent SHALL verify authorization for the change. | Issue #14 |
| RFC-0009-R7 | When a policy change cannot be applied, the agent SHALL report the failure without a successful enforcement claim. | Issue #14 |
| RFC-0009-R8 | When the agent changes network policy, the agent SHALL preserve rules that Zorva does not own. | Mission |
| RFC-0009-R9 | When the agent collects attribution data, the agent SHALL NOT collect packet payloads or message content. | Mission |
| RFC-0009-R10 | When an event is sent to the server, the agent SHALL apply the configured event reporting policy. | Mission |
| RFC-0009-R11 | When a process identity changes or expires, the agent SHALL NOT reuse its old attribution for a new process. | Issue #14 |
| RFC-0009-R12 | When an unsupported protocol or execution path occurs, the agent SHALL report its coverage as incomplete. | Issue #14 |
| RFC-0009-R13 | When an administrator previews an egress rule, the agent SHALL show its scope and possible effect before enforcement. | Mission |
| RFC-0009-R14 | When a VM test verifies attribution, the test SHALL compare the event identity with the originating process. | Issue #14 |

## 5. Guide-level explanation

This section describes proposed behavior.
Attribution is an explicit local policy option.
The status view shows whether the collector and rule engine are active.
An administrator can preview a rule before it takes effect.
An event shows an unknown process when the evidence is incomplete.
The agent keeps the last confirmed local policy when the server is offline.

## 6. Reference-level explanation

Issue #14 implements local process attribution in `zorva-protect/src/network/attribution.rs` and per-binary egress rules in `zorva-protect/src/feeds.rs`.
The collector resolves an outbound TCP or UDP socket tuple from `/proc/net/tcp`, `/proc/net/tcp6`, `/proc/net/udp`, and `/proc/net/udp6` to its socket inode, then matches that inode against `/proc/<pid>/fd`.
For each match, the collector reads the executable path from `/proc/<pid>/exe`, the user ID from `/proc/<pid>/status`, and the process start time from `/proc/<pid>/stat` so reused PIDs never inherit stale attribution.
If multiple processes share the socket inode, if the source is a DNS forwarder such as `systemd-resolved`, or if `/proc` metadata is unavailable, the collector reports `Unknown` instead of a guess.
The collector never reads packet payloads or message content.

Administrators can preview an egress rule with `POST /api/v1/rules/preview` (Polkit `ManagePolicy`) before they add an executable egress rule (`RuleKind::Executable`).
Active rules execute locally without a server connection and preserve unrelated firewall rules.
`EngineHealth` exposes `network_attribution_active` and `network_attribution_degraded` to the local CLI and desktop interface so the device user sees collection state and collector failures.
The Fedora 45 VM acceptance harness (`scripts/test-fedora45-network-attribution-vm.sh`) verifies live socket attribution against the exact originating fixture PID and executable path.

## 7. Mission alignment

- **Client without a server:** Local policy and status work without enrolment.
- **Self-hosting:** No hosted service is necessary.
- **Transparency to the device user:** Local status shows attribution and policy state.
- **License zone:** Client and shared code remain MIT OR Apache-2.0. New dependencies need a license review.

## 8. Security and privacy

Process identity and network destinations can disclose sensitive activity.
The agent limits collection to data needed for the selected policy and events.
The device user can inspect the active policy and status.
The design must define retention, access controls, and event redaction before implementation.
The privileged collector and policy engine need security review.

## 9. Testing

Unit tests cover identity lifetime, policy decisions, unknown results, and data limits.
Integration tests cover authorization, collector failure, and preservation of unrelated rules.
VM tests cover TCP and UDP, IPv4 and IPv6, DNS forwarding, and process exit.
The tests compare each reported process with an independent fixture identity.
The tests also cover offline policy and visible degraded status.

## 10. Drawbacks

The collector adds kernel and operational complexity.
It can use CPU and memory on a busy device.
Some traffic paths may not provide sufficient process evidence.

## 11. Rationale and alternatives

- A bounded local collector supports offline policy and limits retained data.
- A time-only match can assign a block to the wrong process.
- A firewall rule without process evidence cannot satisfy attribution.
- Without this work, events retain the current limited attribution.

## 12. Prior art

[OpenSnitch](https://github.com/evilsocket/opensnitch) provides application firewall controls.
[Linux BPF](https://docs.kernel.org/bpf/prog_lsm.html) supports privileged security policy programs.
These references do not establish that a proposed Zorva design meets all requirements.

## 13. Unresolved questions

- Which kernel interfaces cover the required traffic without false attribution?
- How will the system identify forwarded DNS requests and shared sockets?
- What retention period and local access controls are appropriate?
- How will the agent recover when kernel policy state changes outside Zorva?
- Which executable identity and update rules are safe for application policy?
- How will authorized local and server policy changes interact?

## 14. Future possibilities

A later proposal can consider additional protocols after the privacy and coverage review.

## 15. Implementation plan

1. Review the requirements and select a kernel mechanism.
2. Define identity, privacy, and failure semantics.
3. Add local policy and status with compatibility tests.
4. Add attribution and enforcement with bounded resource use.
5. Run the VM acceptance tests for issue #14.
