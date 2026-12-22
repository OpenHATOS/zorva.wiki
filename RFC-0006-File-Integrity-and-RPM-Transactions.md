# RFC-0006: File Integrity and RPM Transactions

- **Status:** implemented
- **Date:** 2026-12-15
- **Authors:** Zorva contributors
- **Reviewers:** Not yet assigned
- **PRD:** None
- **Target milestones:** None
- **Tracking issues:** [Zorva #8](https://github.com/OpenHATOS/zorva/issues/8)
- **Background research:** [Core Capabilities and Detection Techniques](Core-Capabilities-and-Detection-Techniques)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

## 1. Summary

This RFC proposes evidence for file changes from RPM transactions.
The local monitor uses per-file evidence to classify a change.
It does not suppress an alert because a transaction is active.

## 2. Motivation

A package update can change monitored files.
The current monitor reports these changes as integrity alerts.
An unrelated change can occur at the same time as an update.
The monitor needs evidence for each file before it treats a change as expected.

## 3. Goals and non-goals

### Goals

- Identify supported changes from successful local RPM transactions.
- Keep alerts for changes without complete evidence.
- Keep the evidence and the baseline after a restart.
- Support local RPM and DNF transactions without a server.

### Non-goals

- Treat a package as trusted only because RPM installed it.
- Suppress all changes in a transaction time window.
- Hide scriptlet effects that lack per-file evidence.
- Claim coverage for package managers other than RPM.
- Defend against an attacker who controls the local root account.

## 4. Requirements

| ID | Requirement | Implements |
|----|-------------|------------|
| RFC-0006-R1 | When a monitored file changes, the agent SHALL record an alert unless complete transaction evidence accounts for that change. | Issue #8 |
| RFC-0006-R2 | When transaction evidence is incomplete, invalid, unavailable, or expired, the agent SHALL record the alert. | Issue #8 |
| RFC-0006-R3 | When a transaction fails, the agent SHALL NOT suppress alerts for its file changes. | Issue #8 |
| RFC-0006-R4 | When an unrelated file changes during a transaction, the agent SHALL record an alert for that file. | Issue #8 |
| RFC-0006-R5 | When the evidence does not agree with the current file and baseline, the agent SHALL record an alert. | Issue #8 |
| RFC-0006-R6 | When the agent accepts a file change as expected, the agent SHALL retain an audit record with the transaction and file identities. | Issue #8 |
| RFC-0006-R7 | When the agent updates a baseline, the agent SHALL commit its alerts, accepted changes, evidence consumption, and baseline in one transaction. | Issue #8 |
| RFC-0006-R8 | When a producer cannot persist complete evidence, the producer SHALL NOT interrupt the package transaction. | Issue #8 |
| RFC-0006-R9 | When evidence collection is unavailable, the agent SHALL continue file integrity monitoring and report the unavailable state. | Issue #8 |
| RFC-0006-R10 | When the device has no management server, the agent SHALL apply the same local file integrity policy. | Issue #8 |
| RFC-0006-R11 | When a path has non-UTF-8 bytes, the agent SHALL compare its original bytes without lossy conversion. | Issue #8 |
| RFC-0006-R12 | When multiple transactions or scans overlap, the agent SHALL NOT use evidence from one transaction for a different file change. | Issue #8 |

## 5. Guide-level explanation

The monitor can accept a package file change as expected when its evidence is complete.
The local event history records the accepted change.
The event identifies the file and transaction.
The agent records an integrity alert for a change with no complete evidence.
The status shows if the evidence producer operates.
The monitor continues to scan when the producer is unavailable.

## 6. Reference-level explanation

### Producer

An RPM plugin can record transaction and per-file outcomes.
The current proposal does not select an in-process RPM plugin.
A plugin load error can prevent a package transaction.
The RPM plugin interface has transaction and file hooks.
The upstream interface documentation says that hook semantics can change.
The design must identify the target RPM version and callback behavior.
The design must identify the paths and file actions that the callbacks identify.
RPM 6.1 can skip the prepare hook for hard-linked files.
It can call that hook one time for a hard-link set.
The file post hook follows each file pre hook.
A post hook alone does not prove that the transaction succeeded.
The plugin does not write directly to the FIM baseline.
The plugin sends bounded records to a local evidence store.
The producer uses a non-blocking local channel.
If that channel fails, RPM continues without a wait.
An incomplete record cannot authorize suppression.
RPM can disable plugins for one command.
An active producer does not prove that each transaction used it.
The RPM plugin loader can report an error if a configured plugin cannot load.
The Fedora 45 probe confirms that this error can prevent a package transaction.
The producer must satisfy RFC-0006-R8.

### Evidence

Each transaction has a unique identifier and a terminal result.
Each candidate file record identifies the raw absolute path and RPM file action.
It also identifies the package and the applicable before and after file states.
File states include type, digest, mode, UID, and GID when those values are available.
If a transaction succeeds, this is not sufficient evidence for a file.
The monitor compares each candidate with the baseline and the captured file state.
The monitor accepts only a record that accounts for the complete change.
A missing file digest, ambiguous path, failed callback, or unsupported action leaves the alert active.
An evidence record has one consumer and an explicit expiry.
An unmatched record does not suppress a subsequent unrelated change.
Evidence does not assert that a package signature or source is trusted.

The design must specify a secure local channel and a durable evidence format.
The design must specify file state capture for removal, replacement, hard links, and configuration files.
The design must specify behavior for an agent restart, transaction crash, queue overflow, and concurrent transactions.
RPM database verification alone is not proof of a transaction.
A snapshot cannot find a file change that a process reverses between scans.

### Fedora 45 probe

A disposable Fedora 45 guest reported RPM 6.1.0.
The guest used one virtual CPU and 1536 MiB of RAM.
A test plugin in the RPM plugin directory recorded transaction and file callbacks.
Install, upgrade, and removal of a test RPM produced file callbacks and successful transaction results.
When the command used `--noplugins`, the transaction produced no plugin records.
A test RPM with a failing `%post` script returned an error after its file was installed.
Its transaction callback reported failure even though the RPM database listed the package.
These tests do not establish attribution or prove the complete set of file actions.
The test guest and its temporary disk were removed.
A separate guest used a configured plugin file that RPM could not load.
RPM reported the load error and returned exit code zero.
The package remained installed after the attempted removal.
The same removal succeeded when the command used `--noplugins`.
This result applies only to the tested guest and command.

### Storage and reports

Issue #8 implements the per-file RPM transaction evidence matcher, bounded spool ingestion, atomic SQLite evidence consumption, and FIM monitor integration in `zorva-protect` (PR #164).
A local privileged producer writes bounded JSON evidence batches into the private `0700` spool directory `<data_dir>/fim-rpm-evidence` (maximum 256 files and 1 MiB per batch) with `O_NOFOLLOW` and `0600` atomic rename so evidence failures never stall a package transaction.
During each scan, the FIM monitor drains valid spool batches into the `fim_rpm_evidence` SQLite table and compares each file change against exact path bytes (`nonutf8-hex:` for non-UTF-8 paths), transaction status (`succeeded`), expiry bounds, action, and complete before-and-after file state.
Matched changes emit low-severity `fim.rpm_evidence` audit events and insert durable rows in `fim_accepted_changes`.
Unmatched, unrelated, failed, incomplete, expired, or unavailable-spool changes raise high-severity `fim` alerts.
The SQLite store commits alerts, accepted-change audit rows, single-use evidence consumption (`consumed_at`), and the updated baseline in one atomic transaction.
The server event sync can transmit the audit record when an administrator enables it.

## 7. Mission alignment

- **Client without a server:** The agent uses local evidence and keeps local history.
- **Self-hosting:** The server is optional.
- **Transparency to the device user:** The local status and event history show the result.
- **License zone:** The agent and shared types remain MIT OR Apache-2.0. The developer must examine each new dependency.

## 8. Security and privacy

The producer and evidence store operate with local privilege.
Only a user with this privilege can send evidence.
The agent must check the sender and prevent changes to the evidence store by other users.
The evidence contains file paths and package identities.
These data are necessary to account for file changes.
Local event permissions and the existing sync policy control access to the audit record.
An RPM database entry or a transaction time window alone does not show the source of a file change.

## 9. Testing

Unit tests cover exact matches, missing evidence, stale evidence, and invalid file states.
Tests cover non-UTF-8 paths, duplicate records, concurrent transactions, and record expiry.
Integration tests cover producer failure, restart, partial transactions, and atomic storage.
Tests check that a concurrent unrelated change causes an alert.
A bounded Fedora 45 VM test installs, updates, and removes test RPMs.
The VM test checks expected changes and unrelated changes during the same transaction.
The VM test also checks a failed transaction and a producer failure.
The tests must cover all requirements before the agent can suppress alerts.

## 10. Drawbacks

A producer adds package and RPM-version maintenance.
Evidence storage uses disk space and needs a retention limit.
Some legitimate package changes will cause alerts.

## 11. Rationale and alternatives

A time window alone can hide an unrelated change.
RPM verification alone compares a file with the current database.
These two methods do not give complete evidence for the change.
A per-file producer can supply more information.
Tests of the callbacks are necessary for the target RPM version.
Without complete evidence, the monitor keeps the alert.

## 12. Prior art

The [RPM plugin interface](https://rpm.org/docs/6.1.x/manual/plugins.html) describes transaction and file hooks.
The [RPM 6.1 plugin header](https://github.com/rpm-software-management/rpm/blob/rpm-6.1.0-release/include/rpm/rpmplugin.h) defines callback arguments and results.
The [RPM plugin manual](https://rpm.org/docs/6.0.x/man/rpm-plugins.8) describes the `--noplugins` option.
The [RPM 6.1 plugin loader](https://github.com/rpm-software-management/rpm/blob/rpm-6.1.0-release/lib/rpmplugins.cc) reports load errors.
The [RPM verify manual](https://manpages.debian.org/trixie/rpm/rpmverify.8.en.html) describes checks against the RPM database.
These sources do not prove that Zorva can attribute a file change safely.

## 13. Unresolved questions

- Which RPM versions and file actions can the producer support?
- Which out-of-process producer can supply complete per-file evidence without changing RPM behavior?
- How can the producer prove before and after states without a race?
- How does the producer identify an accepted package source and signature?
- Which file actions and package scriptlets cannot produce complete evidence?
- Which transport and storage format preserve evidence without blocking RPM?
- How does the agent show evidence loss and retention limits?

## 14. Future possibilities

A subsequent design can support other package managers.
A subsequent design can add administrator trust policy for package sources.

## 15. Implementation plan

1. Do a test of RPM hook behavior on Fedora 45 with one bounded VM.
2. Specify the evidence format, local transport, limits, and trust checks.
3. Add a producer and failure reporting with suppression disabled.
4. Add atomic evidence consumption and local audit records.
5. Add the exact-match decision and failure tests.
6. Add the Fedora 45 transaction and concurrent-change tests.
7. Update the administrator documentation before the agent can suppress alerts.
