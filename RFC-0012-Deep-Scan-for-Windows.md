# RFC-0012: Deep Scan for Windows

- **Status:** draft
- **Date:** 2026-12-23
- **Authors:** Zorva contributors
- **Reviewers:** Not yet assigned
- **PRD:** None
- **Target milestones:** None
- **Tracking issues:** [Zorva #158](https://github.com/OpenHATOS/zorva/issues/158). Epic [Zorva #107](https://github.com/OpenHATOS/zorva/issues/107). Related: [Zorva #95](https://github.com/OpenHATOS/zorva/issues/95), [Zorva #156](https://github.com/OpenHATOS/zorva/issues/156)
- **Background research:** [RFC-0010](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs), [ADR-0007](ADR-0007-Use-Firecracker-with-a-QEMU-Fallback-for-Analysis-VMs), [Windows client plan](Plan-Windows-Clients)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

## 1. Summary

This RFC adds Windows to deep scan (RFC-0010). It has two parts that do
not depend on each other. Part A starts Windows programs, installers and
PowerShell scripts in a disposable Windows VM with QEMU. The operator
makes the Windows image from their own Windows media. Part B lets
Windows agents send files to deep scan and apply the signed hash lists.

## 2. Motivation

Small administrators frequently receive Windows installers and must
decide if they are safe. RFC-0010 gives these files only a static
analysis. A static analysis cannot show what an installer does. Windows
agents cannot send a file to deep scan, so an administrator must copy it
by hand.

## 3. Goals and non-goals

### Goals

- Goal 1: Give a verdict from behavior for `.exe`, `.msi` and `.ps1`
  files.
- Goal 2: Let an operator make the Windows image with one command and
  no paid product other than Windows.
- Goal 3: Keep the isolation and disposal rules of RFC-0010.
- Goal 4: Let Windows agents send files and apply hash lists, with the
  same policy as Linux agents.

### Non-goals

- **A Windows image from the project.** The Windows license does not
  permit the project to distribute one.
- **Windows on ARM.** The first version supports x86_64 only.
- **A block before the start of a program on Windows.** This needs a
  signed kernel driver or an application control policy. See section 14.
- **`zorva-cli run-script` on Windows.** It is for `curl | sh` scripts.

## 4. Requirements

| ID | Requirement | Implements |
|----|-------------|------------|
| RFC-0012-R1 | The project SHALL NOT distribute Windows media, a Windows image or a Windows product key. | License |
| RFC-0012-R2 | When an operator gives Windows media, the image build SHALL make the image with no manual step and with no network connection. | Goal 2 |
| RFC-0012-R3 | The image build SHALL use only device drivers that Windows includes. | Goal 2 |
| RFC-0012-R4 | Where a Windows image is installed, the analysis service SHALL start Windows samples only in a VM from that image, with the QEMU backend. | Goal 1 |
| RFC-0012-R5 | If no Windows image is installed, then the analysis service SHALL do the static analysis of a Windows sample and SHALL state in the report that the sample was not started. | Goal 1 |
| RFC-0012-R6 | When a Windows run starts, the analysis service SHALL make a new overlay disk and a new copy of the UEFI variables. | Goal 3 |
| RFC-0012-R7 | When a Windows run ends, the analysis service SHALL destroy the VM, its overlay disk and its UEFI variables. | Goal 3 |
| RFC-0012-R8 | While the network profile of a Windows run is `none`, the analysis service SHALL give the VM no network device. | RFC-0010-R14 |
| RFC-0012-R9 | If the recorder in the guest stops before the end of the run, then the analysis service SHALL NOT give the verdict `clean`. | Goal 1 |
| RFC-0012-R10 | The analysis service SHALL keep sample bytes in the VM and in its own private folders, and SHALL NOT send them to `zorva-server`. | RFC-0010 |
| RFC-0012-R11 | Where the signed policy permits it, the Windows agent SHALL send quarantined files and unknown programs to deep scan. | Goal 4 |
| RFC-0012-R12 | Before the Windows agent uploads a file, the agent SHALL record the upload in the local event log that the device user can read. | Mission: transparency |
| RFC-0012-R13 | When a hash list gets a new `deny` entry, the Windows agent SHALL examine the files in the watched folders again. | Goal 4 |
| RFC-0012-R14 | While the agent has no connection to the server, the Windows agent SHALL use the last signed hash lists. | Mission: offline |
| RFC-0012-R15 | If the policy does not permit an upload, then the Windows agent SHALL refuse a `RequestSample` command. | Privacy |

## 5. Guide-level explanation

**Make the Windows image.** The operator downloads Windows media from
Microsoft and starts this command on a Linux host with KVM:

```
server/deploy/analyzer-images/build-windows.sh --iso Windows.iso --out images/
```

The build installs Windows with no manual step, adds the guest agent
and stops the VM. The result is an image, UEFI variables and a manifest.
The operator signs the manifest, as for the Linux images.

**Examine an installer.** An administrator uploads `setup.msi` in the
console. The report shows the static results, the processes, the changed
files, the network connections and the persistence changes.

**Without a Windows image,** the report has this reason: "the sample was
not started: this service has no Windows image".

**On a Windows computer,** the user sees the same information as on
Linux: which sources the policy permits, the last upload, and each
upload in the event list.

## 6. Reference-level explanation

### 6.1 Windows media and license

The operator supplies the media and is responsible for the license. The
build accepts a client or a server edition. Microsoft also gives
evaluation media with a time limit. The documentation tells the operator
to read the license terms for their use, because the project cannot give
legal advice. The build script does not contain a product key. The
operator can give one with an option.

### 6.2 Image build

The build is an unattended installation with an answer file. The VM has
no network device. The answer file does these steps:

1. Make the partitions and install the selected edition.
2. Make a standard user account and an automatic logon. Samples start
   with this account.
3. Install the guest agent as a service that runs as `LocalSystem`.
4. Turn off Windows Update, sleep, and Microsoft Defender. Defender can
   delete the sample before the run and thus change the result. Windows
   refuses this change after its first start, so the build must change
   the registry files before that start.
5. Put prepared documents in the user folders, for the encryption check.
6. Stop the VM.

The build then makes a compressed `qcow2` file, which is read-only for
the service.

### 6.3 Virtual machine

| Item | Value | Reason |
|------|-------|--------|
| Machine | `q35` with UEFI (OVMF) | Windows does not start on `microvm` |
| System disk | SATA, `qcow2` overlay on the read-only image | Driver is part of Windows |
| Sample disk | SATA CD drive with the raw sample | QEMU has no read-only SATA disk. A CD drive is always read-only. |
| Network | `e1000e`, only when the profile has a network | Driver is part of Windows |
| Agent channel | Second serial port (`isa-serial`) | Driver is part of Windows |
| Memory | 4 GiB, 2 vCPUs | Minimum of current client editions |

`virtio` devices are faster, but Windows does not include their drivers.
The build then needs a second download with its own license and
signatures.

UEFI prints text on all serial ports. The host discards all data before
the first message of the agent. The serial port is slow (section 9.1), so
the agent makes its result shorter than 1 MiB.

The start arguments, the user ID, the control group, the
file limits, the system call filter and the network namespace are the
same as for the Linux guests on QEMU.

The backend is a property of the image. A host with Firecracker starts
Linux images with Firecracker and the Windows image with QEMU. Thus the
primary decision of ADR-0007 does not change. A new ADR is not necessary.

### 6.4 Guest agent and recorder

`zorva-analyzer-guest` gets a Windows target. It uses the same messages
as the Linux agent. It copies the sample from the raw disk to the
Downloads folder of the standard user, starts it, and records with Event
Tracing for Windows (ETW):

| Provider | Data |
|----------|------|
| `Microsoft-Windows-Kernel-Process` | Process start, parent, command line |
| `Microsoft-Windows-Kernel-Network` | Connections of each process |
| `Microsoft-Windows-DNS-Client` | DNS questions |

A comparison before and after the run gives the changed files and the
persistence changes. This is the method of the Linux guest. The host
records the packets.

| Kind | How the agent starts it |
|------|--------------------------|
| Program (`.exe`) | Directly |
| Installer (`.msi`) | `msiexec /i FILE /qn` with administrator rights |
| PowerShell (`.ps1`) | `powershell.exe -ExecutionPolicy Bypass -File FILE` |

### 6.5 Verdict rules

The rules of RFC-0010 section 6.10 apply. These rules are new:

| Rule | Behavior | Verdict |
|------|----------|---------|
| `dynamic.encrypts_files` | Encrypts prepared documents | `malicious` |
| `dynamic.deletes_backups` | Deletes shadow copies or the backup catalog | `malicious` |
| `dynamic.stops_protection` | Changes the Defender policy or adds an exclusion | `malicious` |
| `dynamic.reads_credentials` | Saves the `SAM` or `SECURITY` registry hive, or makes a dump of `lsass.exe` | `malicious` |
| `dynamic.logon_hook` | Changes `Winlogon`, `AppInit_DLLs` or image file execution options | `malicious` |
| `dynamic.persistence` | New `Run` key, service, scheduled task or startup file | `suspicious` |

Installers frequently make a service or a scheduled task. If an `.msi`
file makes one, the report shows the change with no effect on the
verdict, as for the payload of an RPM package.

### 6.6 Windows agent

The library `zorva-protect` can scan and quarantine files on Windows.
The agent does not start it on Windows yet. The agent service runs as
`LocalService`. This account cannot read the folders of a user, so it
cannot examine the Downloads folder. Section 11 gives the options, and
section 13 has the open decision.

After that decision, these changes are necessary:

- Start the protection engines that Windows supports, and declare the
  capability `deep-scan.submit`.
- Put a program from the watched folder in the queue when no hash list
  knows it. A program is a file with a PE header, an `.msi` file or a
  `.ps1` file. Windows has no package database that proves the origin of
  a file, thus each of these files is unknown. The limits of RFC-0010
  apply: 20 files in one hour and 20 waiting copies.
- Examine the watched folders again when a hash list changes. On Linux,
  the kernel asks the agent before each program start. Windows has no
  equal function without a driver, and a verdict arrives after the
  download.

## 7. Mission alignment

- **Client without a server:** The agent applies the last signed lists
  and the local lists. Part A has no effect on the client.
- **Self-hosting:** The operator makes the image on their own host. No
  hosted service is necessary.
- **Transparency to the device user:** The status and the event log show
  the permitted sources and each upload.
- **License zone:** `zorva-analyzer` and `zorva-analyzer-guest` are
  server code (AGPL-3.0-only). `zorva-protect` and `zorva-agent` are
  client code (MIT OR Apache-2.0). Client code does not depend on server
  code.

## 8. Security and privacy

- **Escape from the VM.** `q35` has more devices than `microvm`, so the
  attack surface is larger. The process limits of the QEMU backend
  apply. The documentation tells operators to use a separate host.
- **Data in the image.** The image contains no data of the operator other
  than the Windows installation and an optional product key. The files
  have the mode `0600` or `0640`.
- **A sample finds the VM.** Malware can stop when it finds a VM. The
  report shows a short run, and an administrator can use the static
  results.
- **A sample stops the recorder.** An `.msi` file runs with
  administrator rights and can stop the agent. R9 prevents the verdict
  `clean`.
- **Higher rights on the device.** Part B needs access to the folders of
  the users. Section 11 compares the options.

## 9. Testing

- Unit tests for the messages, the ETW parser and the verdict rules.
- A VM test with harmless fixtures on a host with an image. It confirms
  R4, R6, R7, R8 and R9. The fixtures are a program that changes no
  data, a script that makes a `Run` key, a program that encrypts the
  prepared documents, and an `.msi` file that makes a service.
- The public CI has no Windows media. It runs the unit tests and builds
  the guest agent. A maintainer runs the VM test before a release.
- Client tests on the Windows CI runner for R11 to R15.

### 9.1 Prototype results

A prototype on 2026-12-23 used Windows 11 Pro (build 26300), QEMU 11.1,
4 GiB of memory and only drivers that Windows includes. Other programs
used most of the CPU time of the host, so the times are high.

| Item | Result |
|------|--------|
| Installation with no manual step and no network | 20 minutes to the desktop of the standard user |
| Start of a disposable VM until the agent program answers | 204 s and 240 s |
| Data from the guest through the serial port | 0.04 to 0.05 MB/s |
| Size of the overlay after a run | 0.6 GB to 1.0 GB |
| Defender turned off during the installation | No. Windows refused the change. |

## 10. Drawbacks

- The operator must get Windows media and a license.
- A Windows run takes more memory and time than a Linux run.
- The image becomes old. The operator must build it again.
- The CI of the project cannot do the full VM test.

## 11. Rationale and alternatives

**Image**

- **Serial port and SATA, not `virtio`:** see section 6.3.
- **A disposable overlay, not a memory snapshot:** a snapshot starts
  faster, but it depends on the CPU and the QEMU version of the host. It
  can come later.
- **CAPEv2:** RFC-0010 section 11 gives the reasons against it.
- **Wine in the Linux guest:** no license is necessary, but many
  programs behave differently, so the verdicts are not reliable.

**Access to the user folders (part B)**

| Option | Good | Bad |
|--------|------|-----|
| 1. A second, small service `zorva-protect` that runs as `LocalSystem`. The agent stays `LocalService` and uses a named pipe with access checks. | The network-facing agent keeps low rights. The service has no network access. | One more service to install and to maintain |
| 2. The agent runs as `LocalSystem` | Small change | An error in the network-facing agent gives full control of the computer |
| 3. The desktop program of the user reads the files | No new rights | The user can stop it. It operates only during a session of the user. |
| 4. The installer gives the service identity of the agent access to each Downloads folder | One service with narrow rights | New users have no access. Changes the permissions of user folders. |

This RFC recommends option 1.

## 12. Prior art

- **CAPEv2 and Cuckoo:** the operator supplies the Windows guest. They
  use an agent in the guest and a disposable disk.
- **Microsoft Defender for Endpoint:** it uploads unknown files to a
  cloud sandbox and blocks files with a hash list. It has a kernel
  driver, so it can block before the start.
- **Windows Sandbox:** a disposable Windows VM for a user, with no
  report and no verdict.

## 13. Unresolved questions

- Which option of section 11 gives the agent access to the user folders?
  A maintainer must decide this before part B starts.
- How can the start of the VM become faster? The prototype image had no
  clean stop, and its agent was a PowerShell script.
- Which other Windows editions pass the unattended installation? The
  documentation must list the tested editions.

## 14. Future possibilities

- A block before the start with Windows Defender Application Control or a
  signed driver.
- Memory snapshots for a faster start.
- Windows on ARM.

## 15. Implementation plan

1. Part A, prototype: image build, start time and serial port speed.
2. Part A: Windows guest agent, QEMU machine, verdict rules, console and
   documentation.
3. Decision about the access to user folders.
4. Part B: Windows agent.

Part A and part B are separate pull requests.
