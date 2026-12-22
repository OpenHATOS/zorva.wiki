# RFC-0005: USB Device Enforcement

- **Status:** implemented
- **Date:** 2026-12-15
- **Authors:** Zorva contributors
- **Reviewers:** Not yet assigned
- **PRD:** None
- **Target milestones:** None
- **Tracking issues:** [Zorva #6](https://github.com/OpenHATOS/zorva/issues/6)
- **Background research:** [Core Capabilities and Detection Techniques](Core-Capabilities-and-Detection-Techniques)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

## 1. Summary

This RFC proposes an opt-in USB enforcement policy for the local agent.
USBGuard controls device authorization.
A different storage control prevents writes to supported USB block devices.
The agent reports the result and keeps the last policy when offline.

## 2. Motivation

The current USB monitor records policy decisions but does not enforce them.
An administrator can mistake a logged block decision for an active block.
Issue #6 asks for audit, allowlist, and read-only modes on Fedora 45.
An existing USBGuard policy can conflict with a Zorva policy.
A policy change can also disconnect the keyboard or storage of a user.

## 3. Goals and non-goals

### Goals

- Add explicit local opt-in for enforcement.
- Block devices outside the approved VID:PID list in allowlist mode.
- Prevent writes to supported USB block devices in read-only mode.
- Show the configured policy and the verified enforcement state.
- Keep existing report-only policies report-only after an upgrade.
- Preserve administrator policy and provide a local recovery path.

### Non-goals

- Guarantee the identity of a device from VID:PID alone.
- Change a non-Zorva USBGuard policy without administrator consent.
- Promise write protection for a protocol that the tests do not cover.
- Depend on the management server for local enforcement.

## 4. Requirements

| ID | Requirement | Implements |
|----|-------------|------------|
| RFC-0005-R1 | When an existing report-only policy is loaded, the agent SHALL keep enforcement disabled. | Issue #6 |
| RFC-0005-R2 | When an administrator requests enforcement, the agent SHALL require explicit administrator confirmation before it changes device authorization. | Issue #6 |
| RFC-0005-R3 | While allowlist enforcement is active, the agent SHALL prevent authorization of devices outside the configured VID:PID list. | Issue #6 |
| RFC-0005-R4 | While read-only enforcement is active, the agent SHALL prevent writes to each supported USB block device. | Issue #6 |
| RFC-0005-R5 | When the agent cannot verify a requested enforcement state, the agent SHALL report that enforcement is inactive or degraded. | Issue #6 |
| RFC-0005-R6 | When a conflicting USBGuard policy exists, the agent SHALL NOT replace that policy without explicit administrator consent. | Issue #6 |
| RFC-0005-R7 | When a policy change can disconnect a connected device, the agent SHALL show the affected devices before confirmation. | Issue #6 |
| RFC-0005-R8 | When the device is offline, the agent SHALL apply the last confirmed local policy. | Issue #6 |
| RFC-0005-R9 | When enforcement is active, the local user interface SHALL show the active policy and the enforcement state. | Issue #6 |
| RFC-0005-R10 | When a policy change fails, the agent SHALL report the failure and preserve a local recovery path. | Issue #6 |
| RFC-0005-R11 | When a device event is recorded, the agent SHALL distinguish a policy decision from a verified enforcement outcome. | Issue #6 |
| RFC-0005-R12 | When a USBGuard dependency is unavailable, the agent SHALL NOT report USBGuard enforcement as active. | Issue #6 |
| RFC-0005-R13 | When a USB storage path is not covered by a verified write-protection mechanism, the agent SHALL NOT report that path as protected. | Issue #6 |
| RFC-0005-R14 | When a VM test exercises enforcement, the test SHALL verify device access or write failure as well as the event record. | Issue #6 |
| RFC-0005-R15 | When a user lacks permission to read device events, the preview SHALL NOT show device serials to that user. | Issue #6 |
| RFC-0005-R16 | When Zorva restores its USBGuard state, the agent SHALL NOT remove a rule owned by another administrator. | Issue #6 |

## 5. Guide-level explanation

The USB policy has different fields for the decision mode and enforcement consent.
The upgrade keeps enforcement off for a saved policy that has no consent field.
The CLI and desktop show the policy, connected devices, and enforcement state.
The administrator reviews the affected devices before the confirmation.
The agent then applies the confirmed policy and reports the result.

A status of `active` applies only to the mode and device paths that passed verification.
The status `degraded` identifies a missing dependency or an unsupported path.
An audit decision does not mean that the agent blocked a device.
The administrator can disable enforcement with the local CLI.

## 6. Reference-level explanation

### Policy and compatibility

`zorva-core` owns the policy and status types.
The local protection service stores the confirmed policy in its local database.
A missing enforcement field decodes as `false`.
The server and network are not part of the enforcement path.
The CLI and GUI use the local IPC service.

The policy update has a preview step and a confirmation step.
The preview lists connected devices and the proposed change for each device.
The confirmation applies only to the policy and device snapshot in the preview.
If the snapshot or the policy changes, the agent asks for a new preview.

### USBGuard ownership

USBGuard evaluates rules in order and uses the first applicable rule.
See the [USBGuard rule language](https://usbguard.github.io/documentation/rule-language).
USBGuard has different policies for connected devices and inserted devices.
See the [USBGuard daemon configuration](https://github.com/USBGuard/usbguard/blob/main/doc/man/usbguard-daemon.conf.5.adoc).

Zorva does not assume that an appended rule controls an existing policy.
The first implementation supports a Zorva-owned USBGuard configuration only.
If another owner controls USBGuard, the agent reports a conflict.
A separate administrator action can transfer ownership after a backup and preview.
The transfer and restoration protocol needs an implementation design and tests.
A text match does not prove ownership of a rule.

The implementation records the files and runtime settings that Zorva owns.
It verifies the live daemon state after each change and after a restart.
It reports a conflict if an external change invalidates that state.
The recovery command restores only state that still matches the recorded Zorva state.

### USBGuard ownership and recovery protocol

Issue #152 implements the opt-in USBGuard ownership protocol, durable intent journal, preview confirmation, and safe recovery in `zorva-protect`, `zorva-core`, `zorva-agent`, `zorva-ipc`, `zorva-cli`, `eep-cli`, `eep-gui`, and `zorva`.
Issue #153 implements the verified read-only USB block-device enforcement path and Fedora 45 VM test harness.

An existing report-only policy decodes with `enforce = false` and stays non-enforcing after an upgrade.
A local administrator starts an enforcing policy change from the CLI or GUI with a preview step and a confirmation step.
The preview calculates a snapshot digest of the connected devices and lists each affected device.
Before any change, the service re-scans connected devices under an exclusive update lock and compares the live snapshot digest to `confirm_snapshot_id`.
If the connected devices or policy changed, the service rejects the request with `409 Conflict` and requires a new preview.
When the change blocks a connected device, the request also requires an explicit local recovery method.

The agent stores an intent journal in a root-owned `0700` directory under an exclusive `flock`.
Before it modifies USBGuard rules, the controller checks the live daemon via `usbguard list-rules`.
If non-Zorva rules exist or if live rules differ from the recorded Zorva state, the controller stops and reports `conflict` without modification.
If USBGuard is unavailable or live verification fails, the controller reports `degraded` and never reports `active`.
After a restart, the controller reconciles any incomplete journal entry against live rules.
The recovery action (`POST /v1/usb-policy/recover`, `zorva protect usb --recover`, `eep usb --recover`) removes only rules that match the recorded Zorva state and leaves foreign rules intact.

USB events record both the policy decision (`decision`) and the verified enforcement outcome (`outcome`).
Automated tests with a fake USBGuard backend verify foreign-policy conflicts, unavailable daemons, stale previews, confirmation, offline restart reconciliation, lock contention, external rule edits, and safe recovery.

### Read-only storage

USBGuard has `allow`, `block`, and `reject` targets.
It does not have a read-only target.
A different udev and block-device control is necessary.
Red Hat documents a [udev rule for read-only removable block devices](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/security_guide/chap-hardening_your_system_with_tools_and_services).
That example does not by itself prove coverage of every USB storage path.

Issue #153 implements read-only storage enforcement in `zorva-protect/src/usb_readonly.rs`.
The controller writes a Zorva-managed udev rule to `/etc/udev/rules.d/75-zorva-usb-readonly.rules` before `80-udisks2.rules` so each USB block device and partition is set read-only before mount services attach it.
The controller also applies `blockdev --setro` to connected USB block devices and reloads udev rules.
Before any change, the controller checks the udev rule file ownership under an exclusive file lock and stops with `conflict` if a foreign rule file exists.
After enforcement and after each scan, the controller verifies `ro = 1` on each USB block device and partition and checks `/proc/self/mountinfo` for writable mounts.
If a writable mount, SCSI pass-through device (`sg*`), MTP or PTP interface (USB class `06`), or an unverified block device is present, the controller reports `degraded` instead of `active`.
The recovery action removes only a Zorva-owned udev rule file whose recorded state matches and leaves foreign files intact.
The Fedora 45 VM acceptance harness (`scripts/test-fedora45-usb-readonly-vm.sh`) exercises USB hotplug write failure, raw block writes, composite devices, and restart recovery.

### State and failure

The local state records the confirmed policy, preview revision, owned resources, and last verified result.
A policy update uses a transaction or a recoverable journal for local state changes.
After a restart, the agent reconciles the confirmed policy with the live system.
An error does not become a successful enforcement event.
The event includes the decision, the observed outcome, and the reason for a failure.

## 7. Mission alignment

- **Client without a server:** The local agent and CLI apply the confirmed policy without a server.
- **Self-hosting:** The server is optional and does not require a hosted service.
- **Transparency to the device user:** The local status and events show the policy and its enforcement state.
- **License zone:** The client remains MIT OR Apache-2.0. Any new dependency needs a license review before use.

## 8. Security and privacy

USB devices can report another device's VID:PID.
A VID:PID allowlist is a class of device, not a unique identity.
The preview does not show a device serial to users who cannot read device events.
The current Zorva preview requires permission to manage USB policy and read protection events.
The privileged agent controls USB authorization and block-device state.
The IPC service requires local administrator authorization for a policy change.
The agent reports a conflict with a different USBGuard owner.

## 9. Testing

Unit tests cover policy decoding, preview revision, ownership checks, and failure states.
Integration tests use fake USBGuard and udev interfaces.
The integration tests cover restart, rollback, external changes, and concurrent updates.
A Fedora 45 VM test uses one bounded VM and QEMU USB hotplug.
The test checks an approved device and a device outside the allowlist.
The test also attempts a write to a supported USB storage device.
A second test checks behavior after agent and USBGuard restarts.
Tests cover each requirement in section 4 before the feature is reported as active.

## 10. Drawbacks

USBGuard needs local packages and service configuration.
A USB policy can stop access to a keyboard, network adapter, or disk.
A VID:PID allowlist does not stop a device that copies an approved identity.
The ownership protocol adds state and recovery work.

## 11. Rationale and alternatives

A log-only decision cannot enforce a USB policy.
Direct sysfs writes after hotplug leave a gap before the monitor sees the device.
USBGuard can authorize devices before usual driver access.
A single read-only mount does not protect all block-device access paths.
The design keeps a separate verification result for each control.

## 12. Prior art

USBGuard provides rule-based USB device authorization.
Its rule order and service settings affect the result.
Red Hat documents udev-based read-only block-device configuration.
Neither reference proves that a particular Zorva policy covers all storage protocols.

## 13. Unresolved questions

- How does the ownership transfer preserve and restore each supported USBGuard configuration?
- Which USB storage interfaces and raw I/O paths can the first version protect?
- How does the implementation prove that a block device is read-only before a mount?
- What local recovery action remains available if the only keyboard is blocked?
- Which test cases prove that an external rule change makes the state degraded?

## 14. Future possibilities

A subsequent version can add stronger device identity and per-device approval.
A subsequent version can support more operating systems and storage protocols.

## 15. Implementation plan

1. Specify the ownership and recovery protocol for USBGuard.
2. Specify the supported storage paths and the verification method.
3. Add backward-compatible policy, preview, and status types.
4. Add the local enforcement and reconciliation components.
5. Add CLI and GUI preview, confirmation, and recovery controls.
6. Add unit and integration tests for all failure states.
7. Add a bounded Fedora VM test for access control and write protection.
8. Update the user documentation with the supported paths and limits.
