# Windows client support plan

Draft for review, 15 December 2026. This page describes future work.

The goal is to let a family or small office use one policy to check its Windows computers. A local administrator can use the same checks offline. A self-hosted server adds fleet reports, policy assignments and a record of changes. The server can stay on Linux.

## What other tools do

| Tool and source | How it works | Decision for Zorva |
|---|---|---|
| [Windows MDM](https://learn.microsoft.com/en-us/windows/client-management/oma-dm-protocol-support) | The Windows client exchanges SyncML messages with a management server. Configuration service providers give access to device settings. | Defer a second enrolment and policy protocol. Examine native MDM independently if administrators need device setup before agent installation. |
| [Microsoft Intune Management Extension](https://learn.microsoft.com/en-us/intune/device-management/tools/management-extension-windows) | Intune adds an agent for tasks such as app installation and scripts. The agent has its own check-in cycle. | Use one Zorva service for local policy and server contact. Show the time of the last policy check separately from the last device report. |
| [Wazuh Security Configuration Assessment](https://documentation.wazuh.com/current/user-manual/capabilities/sec-config-assessment/how-to-configure.html) | The installer supplies policies for the operating system. The manager can distribute additional policies to agent groups. | Supply a local Windows check pack. Let the server select checks and parameters. Keep executable code in the client. |
| [Salt for Windows](https://docs.saltproject.io/en/master/topics/windows/multi-minion.html) | A service account handles computer tasks. A separate process can use the account of the user who logs on. | Separate the service from the status display. Limit the first release to computer policy. |

The service approach gives priority to offline use and self-hosting. It requires an installer and a maintenance process for each client. It has no dependency on Intune, a domain or a paid account. A Zorva enrolment does not register a Windows MDM provider.

## Support limits

Start with the x64 Home and Pro editions of Windows 10 22H2 and Windows 11. Include Enterprise in the group policy tests. Qualify each Windows 11 release while Microsoft supplies updates. Publish the exact editions and builds that pass the tests.

[Microsoft ended regular updates for Windows 10 22H2 on 14 October 2025](https://learn.microsoft.com/en-us/windows/release-health/supported-versions-windows-client). Track [Extended Security Updates](https://learn.microsoft.com/en-us/windows/whats-new/enable-extended-security-updates) and LTSC dates separately. Show a warning if regular support ends. A build number alone cannot prove update entitlement. Show unknown coverage until the administrator verifies it. Keep local checks available.

Add tests for each LTSC release, older Windows 10 builds, ARM64 and x86 before a support claim. Exclude Windows Server and S mode from the first release.

## Start with the current code

At [075e2a1](https://github.com/OpenHATOS/zorva/tree/075e2a1), `zorva-core` has `Platform::Windows`. The agent defaults to Fedora. Its main program and library import Unix file APIs. The disk policy describes Linux volumes. RPM and Flatpak fields have Linux semantics.

Reuse [check packs](RFC-0002-Check-Packs-Security-Baselines) and the existing device identity, policy signature and report formats. Keep shared types in the client workspace under MIT OR Apache-2.0. Keep server changes under AGPL-3.0-only. Check each new dependency in its workspace. Keep server crates out of the client dependency tree.

## Delivery sequence

### 1. Make the client work offline

- [x] Add a native Windows CI job for the core, IPC, agent and CLI crates. Keep Linux jobs.
- [ ] Separate platform code for facts, storage, service control, IPC and check providers. Select dependencies by target in Cargo.
- [ ] Replace Fedora defaults with the actual host name and platform. Exclude Linux commands and file paths from Windows builds.
- [x] Register the agent with the Service Control Manager. Use a service identity with the minimum rights for each operation.
- [x] Put binaries in Program Files. Restrict changes to policy, state and report files in ProgramData to the service and authorized administrators.
- [x] Protect device keys with Windows key storage. Use a local named pipe with access checks for each request.
- [x] Give each user a status view at sign-in and a CLI command. Show management status, manager, policy source, settings, results and data that leave the computer.
- [x] Add a release workflow for a signed MSI with install, repair, upgrade and removal actions. Preserve identity and policy on upgrade. Explain data removal before uninstall.

[PR 70](https://github.com/OpenHATOS/zorva/pull/70) adds the read-only local pipe `\\.\pipe\ZorvaAgentStatus`. The service rejects remote clients. The pipe accepts no commands. The sign-in view and `zorva-cli status` show the same data. The service omits private values. Windows CI tests access for an administrator and a standard user.

[PR 71](https://github.com/OpenHATOS/zorva/pull/71) adds the MSI and the release workflow. Windows CI tests repair, upgrade, rollback, downgrade rejection and removal. The workflow uses GitHub keyless attestations. Windows does not show a trusted publisher. The release test still needs a signed build.

**Exit test.** Install without a network. Apply a local policy file. Restart the computer. Verify that a standard user can read status and cannot change policy. Verify that the service checks policy before logon.

### 2. Supply a Windows baseline in report mode

[PR 74](https://github.com/OpenHATOS/zorva/pull/74) adds two read-only checks. The disk check reads the protection and conversion status of the system volume. It does not read recovery keys. The restart check reads Windows Update Agent data. A restart request fails the check even if no search date is available. A clear restart flag with no search date gives Unknown. See the [Home and Pro results](https://github.com/OpenHATOS/zorva/issues/57#issuecomment-7763166988).

[PR 73](https://github.com/OpenHATOS/zorva/pull/73) adds read-only checks for firewall profiles and Defender. A development build ran on an offline Windows 11 Pro VM, build 26300.9457. Windows and Zorva reported three active firewall profiles and signatures 455 days old. The values did not change during the test. Passive antivirus mode still needs a device test.

[PR 72](https://github.com/OpenHATOS/zorva/pull/72) adds four checks to the standalone report pack. The local status view shows the result and next step for each check. A device without evidence has a score of zero. Issues #56 and #57 supply the native readers.

Use stable check IDs and typed parameters. Use Windows APIs to avoid errors from translated command output.

| Proposed check | Evidence | First action |
|---|---|---|
| `windows.firewall.enabled` | Read each profile with [INetFwPolicy2](https://learn.microsoft.com/en-us/windows/win32/api/netfw/nn-netfw-inetfwpolicy2). | List each profile that has no protection. |
| `windows.defender.realtime` | Read antivirus status, real-time protection and signature age from [Defender](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/defender/msft-mpcomputerstatus). | Explain passive mode. A different antivirus product needs a separate check. |
| `windows.disk.protected` | Read [protection status](https://learn.microsoft.com/en-us/windows/win32/secprov/getprotectionstatus-win32-encryptablevolume) and encryption progress for the OS volume. | Flag suspended protection. Never collect recovery keys. |
| `windows.update.restart` | Ask Windows Update Agent if updates require a restart. | Give restart instructions. Report the last update assessment time separately. |

Use `NotApplicable` for a known exclusion and `Unknown` for an unknown check. Use `Error` if a probe fails. A required control without evidence cannot give a pass. Distinguish a policy violation from an incomplete assessment. A clear restart flag gives no proof that all patches are present.

**Exit test.** Compare results with Windows tools on Home and Pro. Include a computer with another antivirus product, a suspended disk protector and a probe with insufficient access rights.

### 3. Connect the self-hosted server

[PR 79](https://github.com/OpenHATOS/zorva/pull/79) adds Windows filters, baseline previews and support notices. The console shows server contact, policy evaluation and evidence times separately. It checks group settings before it shows a device as checks only.

[PR 78](https://github.com/OpenHATOS/zorva/pull/78) saves a verified policy and its revision together. Each Windows queue belongs to one device and manager. It holds up to 96 reports for seven days within 512 KiB. The agent counts reports it discards without confirmation. The server records each report once. Late reports do not replace newer results. Channel settings can suppress repeat notifications.

[PR 77](https://github.com/OpenHATOS/zorva/pull/77) adds device and group previews. The server excludes incompatible checks before it signs a policy. The agent checks compatibility again. Unassigned checks and their results stay on the computer. The server uses the Windows baseline to score reports.

[PR 76](https://github.com/OpenHATOS/zorva/pull/76) adds a Windows service enrolment procedure. The administrator confirms the manager and the check settings. The server verifies the settings when it uses the code. Certificate recovery requires a fresh code without a default pack. A revoked identity cannot enrol again.

[PR 75](https://github.com/OpenHATOS/zorva/pull/75) adds optional Windows inventory and separate report and enforcement capabilities. Windows clients without inventory can only receive a request to repeat checks. Other legacy clients keep their previous permissions. An unknown protocol version permits no commands. An administrator can clear a previous isolation request after a capability change.

Start the contract work with step 1. Complete step 2 before the fleet trial.

- [x] Extend `DeviceStatus` in `zorva-core` with optional edition, build, revision, architecture, check capabilities and observation time. Separate report and enforcement capabilities.
- [x] Add compatibility fixtures for old and new peers. Preserve signature verification for existing policy bytes. Omit absent fields.
- [x] Use the existing enrolment code and mutual TLS flow. Bind each report to the authenticated device. Exercise renewal, revocation and re-enrolment.
- [x] Update `zorva-server` inventory, storage, pack resolution, commands, reports and OpenAPI. Use an additive migration. Keep old records readable.
- [x] Resolve assignments by platform, edition, build and capability before policy signature. Reject incompatible commands at the API and again on the client.
- [x] Exclude RPM, Flatpak, Linux encryption and host isolation actions. Treat absent capabilities as report-only at most. Block writes on incompatible server versions.
- [ ] Show the effective policy and its source. Keep local settings for unassigned controls. Preview conflicts before enrolment. Use signed assignments for managed controls.
- [x] Save the last verified policy atomically. Reject invalid signatures and older revisions. Continue checks and approved enforcement offline.
- [x] Bound the report queue by age and size. Show any data loss. Retry with backoff and deduplicate by device and report ID. Keep late reports in history.
- [x] Add Windows filters and a baseline template to `server/console`. Show affected and excluded devices before assignment. Show reasons, last contact, evidence age and next steps.
- [x] Apply existing administrator permissions and audit changes. Send only necessary facts and check results. Exclude personal files and raw event logs.

**Exit test.** Assign the pack to a group with Fedora and Windows computers. Disconnect Windows, restart it and change the server policy. Reconnect and replay the queue twice. Verify one copy of each result and the latest valid policy. Verify that stale reports cannot replace current results. Confirm that Fedora policy stays intact.

### 4. Add one reversible protection action

[PR 81](https://github.com/OpenHATOS/zorva/pull/81) adds an optional trial for one firewall profile. An administrator confirms the change on the computer. A managed device also needs a signed approval and a new policy from its manager. Windows 11 Pro tests with development builds confirmed recovery at the deadline and after a restart. A third trial kept the change after confirmation. [Issue 65](https://github.com/OpenHATOS/zorva/issues/65) tracks tests with the installer and a live manager.

[PR 80](https://github.com/OpenHATOS/zorva/pull/80) adds a separate, read-only review. The administrator checks the profile and risk. A managed computer also needs a signed approval from Windows Fleet. The approval expires within five minutes. Windows 11 Home and Pro tests confirmed the read-only probe. Recovery tests remain open.

Start with an explicit request to enable a Windows Firewall profile. Keep the default in report mode. Keep Defender, encryption and update installation under separate review.

- [x] Check effective settings and [policy conflicts](https://learn.microsoft.com/windows/security/operating-system-security/network-security/windows-firewall/rules). Block changes if ownership is unclear or another manager controls the profile.
- [x] Preview the exact change and the risk to remote access. Require administrator confirmation. Record the previous value and start a local rollback timer before the change.
- [x] Read the effective state again. For remote changes, require a fresh server acknowledgement. For local changes, require local confirmation.
- [x] On timeout, restore only the value that Zorva changed if it still matches the Zorva value. Preserve later external changes.
- [x] Record the result and reason with the existing enforcement outcomes. Suspend repeated failures. Show recovery instructions on the computer.

**Exit test.** Simulate lost contact and a restart during the trial. Verify local recovery without server access. Verify that a second policy cycle makes no change after success.

### 5. Pilot and release

[PR 85](https://github.com/OpenHATOS/zorva/pull/85) publishes the [windows-v0.2.0 pilot prerelease](https://github.com/OpenHATOS/zorva/releases/tag/windows-v0.2.0). The workflow tests the MSI and verifies attestations before publication. The offline Home test uses the same files. The [test record](https://github.com/OpenHATOS/zorva/issues/67#issuecomment-7791596625) lists the open tests.

[PR 85](https://github.com/OpenHATOS/zorva/pull/85) records the pilot prerelease decision and links the [rollout guide](https://openhatos.github.io/zorva/admin/windows-rollout/). General availability remains on hold. Tests of an earlier attested client and mixed versions remain open.

[PR 84](https://github.com/OpenHATOS/zorva/pull/84) adds the [Windows support matrix](https://openhatos.github.io/zorva/reference/windows-support-matrix/) and the [administrator guide](https://openhatos.github.io/zorva/admin/windows-quick-start/). Fleet Operations can issue a code with no default pack. Use this option for certificate recovery. The first pilot had no earlier attested MSI for a rollback test. Keep general availability on hold.

[PR 83](https://github.com/OpenHATOS/zorva/pull/83) corrects the Windows Update time. The status now asks the user to check the certificate and enrolment if the manager denies access. Windows 11 Home and Pro x64 build 26300.9457 passed the offline MSI tests. Pro and a Fedora 45 container passed the group assignment and report tests. Pro kept the last policy after a restart without the manager. A new code restored access after the test server marked the certificate as expired. The firewall trial restored the previous value after loss of contact. [Issue 65](https://github.com/OpenHATOS/zorva/issues/65) lists the results and open tests. Windows 10 and Enterprise have no test results.

- [ ] Do all tests on disposable Windows machines. Include a non-English installation, sleep, offline use, certificate expiry and a failed upgrade.
- [ ] Verify GitHub attestations for the MSI and both executables. Check access controls. Review privileged code, policy signatures, update delivery and data retention before release.
- [x] Deploy the compatible server first. Start with one local computer, then a small mixed fleet in report mode. Enable enforcement on one volunteer computer.
- [ ] Stop expansion on loss of access, false passes or duplicate identities. Withdraw new assignments and restore the previous signed client if necessary. Retain the compatible server until all clients recover.
- [ ] Update `web/` with each visible feature. Include support limits, MSI instructions, local use, enrolment, data collection, recovery, removal and a sample fleet report.

**Release gate.** Publish results by edition and build. Require successful offline recovery, client downgrade and mixed-version tests before general release.

## Later work

Plan application inventory and patch installation separately. Include maintenance windows and restart consent. Evaluate local file scans with `zorva-protect` and policy-controlled event reports before any claim of independent malware protection. The first baseline checks Windows protection status.

Give [private networking](RFC-0003-Private-Access-Mesh-MagicDNS-and-TLS), Windows event collection, USB controls and device isolation separate compatibility and recovery tests. Examine native MDM enrolment if the service cannot meet a documented customer need.
