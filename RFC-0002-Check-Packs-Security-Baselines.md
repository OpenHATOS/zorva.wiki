# RFC-0002: Check Packs for Security Baselines

- **Status:** draft
- **Date:** 2026-12-09
- **Authors:** OpenHATOS maintainers
- **Reviewers:** Pending
- **PRD:** None
- **Target milestones:** [Foundations](https://github.com/OpenHATOS/zorva/milestone/1)
- **Tracking issues:** [Check packs epic](https://github.com/OpenHATOS/zorva/issues/5)
- **Background research:** [Compliance overview](Compliance-Overview), [reference library](Compliance-Reference-Library)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

Previously [OpenHATOS/mdm RFC-0002](https://github.com/OpenHATOS/mdm/wiki/RFC-0002-Check-Packs-Security-Baselines).

## 1. Summary

A check pack selects device checks, parameters and modes for a security baseline.
A standalone device can evaluate checks from a local policy.
A managed device can evaluate checks from the last verified policy bundle and send its results to the server.

## 2. Motivation

A small fleet administrator needs a baseline with clear results and fix steps.
The same check can supply local advice, fleet reports, and a condition for private network access.

## 3. Goals and non-goals

### Goals

- Provide Essentials, Recommended, and Strict packs.
- Give the user local results and explain proposed changes before enforcement.
- Keep a record of policy assignments, check result changes, and time-limited exceptions.

### Non-goals

- Certification or an assertion that one pack satisfies every compliance standard.

## 4. Requirements

| ID | Requirement | Implements |
|----|-------------|------------|
| RFC-0002-R1 | While a device is standalone, the agent SHALL evaluate checks from its local policy. | Mission principle 1 |
| RFC-0002-R2 | While the server is unreachable, the agent SHALL evaluate checks from the last verified policy bundle. | RFC-0001-R4 |
| RFC-0002-R3 | When a pack assignment has invalid check parameters, the server SHALL reject the assignment. | Check packs epic |
| RFC-0002-R4 | When a check requires confirmation, the agent SHALL show the planned changes before it applies them. | Check packs epic |
| RFC-0002-R5 | When the enforcement circuit breaker opens for a check, the agent SHALL suspend enforcement of that check. | Check packs epic |
| RFC-0002-R6 | While a check exception is active, the server SHALL exclude the excepted failure from compliance scoring. | Check packs epic |

## 5. Guide-level explanation

Use `mdm checks list` to read local check results.
Use the status output to identify the current policy and the check catalog to identify available checks.
Assign a pack at the server to apply the same baseline to managed devices.
Use report mode first to see which checks fail.

## 6. Reference-level explanation

The imported `mdm-core` crate defines check settings and results.
The agent registers check providers and runs them through local reconciliation.
The server stores device check catalogs in PostgreSQL.
The fleet catalog shows one definition for each check ID.
The server uses the target device catalog to validate pack parameters.
Administrators can copy a check pack and edit the copy.
The administrator assigns the new version to a device to apply it.
The server signs device policy and stores check results.

The agent sends a complete check result set after it evaluates the current policy.
If the agent has not evaluated the policy, the server keeps the previous results and marks the device as `stale`.
A complete result set replaces the previous results.
An empty complete result set removes all current results.
The server keeps the check history.

Each enabled check has one result with the assigned mode.
A disabled check has no result.
The server marks a result set as `stale` if a result is missing, duplicated, not assigned, or has a different mode.
The server keeps the previous results when it rejects a result set.
Current device reports, fleet reports, and mesh posture rules use the validated result set.

The agent sends a fingerprint of the check settings for each complete result set.
The server compares the fingerprint with the policy that applies to the device.
This policy includes group assignments.
If the fingerprints do not agree, the server marks the device as `stale`.
Older agents do not send this fingerprint.
The server cannot confirm that their check results agree with the policy.
The server uses this check for device reports, fleet reports, and posture rules in mesh maps.
The server applies exceptions to scoring.
Exception expiry is not part of the fingerprint.
The fleet score is not current if a device has a stale result set or the fleet is empty.
The server does not count stale failures as current failures.
The insurance questionnaire returns `unknown` when a device has no current, conclusive results.

Before the server signs a policy, it adds the expiry of each active exception to the applicable check.
This also applies to devices that have no group.
The agent continues to evaluate and enforce checks according to their configured modes.
An exception changes server and local scoring.
It does not turn off enforcement.
Local check reports show which checks have an active exception.

If a mesh grant requires check results, the server does not use previous results while the current policy has no results.

The source includes enforcement preview, confirmation, a circuit breaker, exception expiry, and compliance reports.
The Fedora release test verifies a local report policy before enrolment and a server policy after enrolment.
The Fedora two-VM test uses PostgreSQL and the Zorva RPMs.

## 7. Mission alignment

- **Client without a server.** The agent can evaluate local policy on a standalone device.
- **Self-hosting.** The server uses its PostgreSQL database for pack assignments, results, and audit records.
- **Transparency to the device user.** The local CLI shows results and fix steps.
- **License zone.** Client check types and providers use MIT OR Apache-2.0. The server uses AGPL-3.0-only.

## 8. Security and privacy

The agent verifies signed policy before it accepts remote check settings.
Confirmation and the circuit breaker limit changes to protected system settings.
The server stores result summaries for compliance reports and retains result changes for audit.

## 9. Testing

- Server tests cover assignment validation, result history, exception expiry, and report exports.
- Agent tests cover provider behavior, offline reconciliation, and enforcement guardrails.
- A regression test confirms that repeated confirmation of the same settings keeps the failure count and does not reset a suspended check.
- The Fedora test verifies that the agent receives each built-in pack in a signed policy.
- The test checks firewall enforcement preview and confirmation.
- The test verifies that the server rejects an invalid pack parameter.
- The Fedora test covers a custom pack copy, an edit, and delivery of the new version in signed policy.
- The Fedora test verifies that three firewall remediation failures suspend enforcement.
- The test removes the fault and verifies that enforcement stays suspended.
- The test verifies that a new pack preview and confirmation let the agent enforce the check again.
- The PostgreSQL test verifies that a group exception removes a check failure from the fleet count until the exception expires.
- The Fedora two-VM test verifies that the fleet compliance report includes the enrolled devices.
- The Fedora two-VM test verifies that the CSV and PDF reports show the enrolled device and its assigned check pack.
- The PostgreSQL test verifies that the insurance questionnaire uses device check results.

## 10. Drawbacks

Pack defaults need maintenance when Fedora changes.
Some checks need system privileges or apply to a limited set of devices.

## 11. Rationale and alternatives

A pack gives administrators a common starting point and still permits per-check parameters.
Individual rules give precise control but take more time to set up.
The provider catalog gives one interface for both approaches.

## 12. Prior art

The [compliance reference library](Compliance-Reference-Library) describes control catalogs and machine-readable configuration guidance.
The MDM RFC describes the original provider model and pack defaults.

## 13. Unresolved questions

- How long must the server keep check result history?
- Which pack and exception operations need dedicated console screens?
- Which remaining workflows need a packaged Fedora test before this RFC can move to implemented?

## 14. Future possibilities

Signed pack exchange between fleets can be a separate proposal.

## 15. Implementation plan

1. Confirm the default settings of the three built-in packs.
2. Complete the Fedora VM matrix for check enforcement and exceptions.
3. Check the console and CLI against the documented administrator and device user workflows.
4. Record the results in the check packs epic.
