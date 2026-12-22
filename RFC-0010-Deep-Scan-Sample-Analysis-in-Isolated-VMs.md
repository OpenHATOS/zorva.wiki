# RFC-0010: Deep Scan: Sample Analysis in Isolated VMs

- **Status:** draft
- **Date:** 2026-12-17
- **Authors:** Zorva contributors
- **Reviewers:** Not yet assigned
- **PRD:** None
- **Target milestones:** None
- **Tracking issues:** Epic [Zorva #107](https://github.com/OpenHATOS/zorva/issues/107). Phases [#108](https://github.com/OpenHATOS/zorva/issues/108) to [#115](https://github.com/OpenHATOS/zorva/issues/115). Future work: [Zorva #98](https://github.com/OpenHATOS/zorva/issues/98), [Zorva #99](https://github.com/OpenHATOS/zorva/issues/99). Earlier backlog: [EEP #34 to #44](https://github.com/OpenHATOS/EEP/issues/34)
- **Background research:** [Research: deep scan spikes](Research-Deep-Scan-Spikes), [Endpoint protection research](Endpoint-Protection-Research), [Vendor and tool landscape](Vendor-and-Tool-Landscape), [ADR-0007](ADR-0007-Use-Firecracker-with-a-QEMU-Fallback-for-Analysis-VMs)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

## 1. Summary

Deep scan gives a Zorva administrator a verdict on a file that the
local engines cannot classify. The agent or the console sends the file
to an object store with a presigned URL. The Zorva server keeps only a
queue of jobs and the reports. It does not receive the file. A separate
Rust service, `zorva-analyzer`, takes jobs from the queue. It gets the
file with a presigned URL and examines it in a disposable VM. It does a
static analysis of each file type. It also starts Linux files and
scripts in a VM and records their behavior. The service sends a report
and a verdict to the server. The server adds the verdict to the hash
lists of the tenant, and the agents use these lists. An optional AI
step uses OpenRouter models to classify the report and to give a
description in plain words. The `zorva-cli run-script` command uses the same lists and
the same service to check an install script before it runs.

## 2. Motivation

Small administrators do not have a malware analyst. Today they have
three bad alternatives when they find an unknown file:

- They trust the file and run it.
- They delete the file, and then they cannot use the software.
- They upload the file to a public service. The public service then
  keeps the file, and the file can contain private data.

Deep scan gives a fourth alternative. The administrator keeps control of
the file, and the result goes back into the policy of the fleet.

Use cases:

1. **An administrator examines an installer before approval.** A user
   asks for a tool. The administrator uploads the installer in the
   console and reads the verdict before an allow entry goes into policy.
2. **The agent escalates an unknown file.** The local engines
   quarantine a file, or find an executable file that is not on a list.
   Policy permits an upload. The agent sends the file and then gets a
   verdict. A `malicious` verdict blocks the hash on all devices of the
   tenant.
3. **A user installs software with a pipe to a shell.** Install
   documents frequently tell users to run `curl https://example.com/install.sh | sh`.
   With Zorva, the user runs
   `zorva-cli run-script https://example.com/install.sh` as an alternative. The agent downloads the script one time and calculates its
   hash. It checks the lists and starts only the copy that it checked.

## 3. Goals and non-goals

### Goals

1. A verdict for each submitted file: `clean`, `suspicious`,
   `malicious` or `unknown`, with a report that an administrator can
   read.
2. The sample does not go through the Zorva server. Only the object
   store and the analysis service get the bytes.
3. Each sample runs in a disposable hardware VM. Static tools that
   read the sample also run in a VM.
4. One analysis service can run on a home server or a small host.
   Firecracker is the primary VM backend. QEMU/KVM is the fallback,
   and a table gives the differences.
5. Verdicts go into tenant hash lists. Agents use the lists offline.
6. `zorva-cli run-script` checks an install script and starts only the
   bytes that it checked.
7. Optional AI classification and explanation, off by default.

### Non-goals

- **Windows execution in version 1.** Version 1 does a static
  analysis of Windows files (PE, MSI) but does not start them. A
  Windows guest needs QEMU, a license and image maintenance. It is a
  subsequent milestone.
- **macOS and Android execution.** Not in scope.
- **Deep scan on Windows agents in version 1.** Agent escalation and
  `zorva-cli run-script` use Linux functions (fanotify, RPM ownership,
  `sh`). Administrators can send Windows files through the console for
  static analysis. Windows agent support comes with the Windows
  sandbox milestone.
- **More than one tenant in version 1.** The server has no tenant
  model yet ([RFC-0008](RFC-0008-Tenant-Isolation-and-Authorization)
  is a draft). Version 1 serves one organization. Each new table has a
  `tenant_id` column with one default value, and section 6.6 gives the
  rules for when RFC-0008 is implemented.
- **Automatic interception of `curl | sh`.** See #98 (shell hook) and
  #99 (kernel-level watch).
- **A public sample service.** Deep scan does not share samples with
  third parties. Hash-only lookups are optional.
- **Full protection against sandbox evasion.** Malware can find the VM
  and stop. Version 1 records this result as `unknown` or `suspicious`
  and does not try to hide the VM.
- **A replacement for an analyst.** The verdict helps a decision. The
  administrator can change each verdict.

## 4. Requirements

| ID | Requirement | Implements |
|----|-------------|------------|
| RFC-0010-R1 | The agent SHALL NOT upload a file unless the active signed policy permits uploads for that source of submission. | Mission: transparency |
| RFC-0010-R2 | When the agent uploads a file, the agent SHALL show the upload to the device user in `zorva-cli status` and in the local event log. | Mission: transparency |
| RFC-0010-R3 | When the agent or the console submits a file, the submitter SHALL send the SHA-256 hash and the size before it sends the file. | Goal 2 |
| RFC-0010-R4 | When the server has a verdict for a hash that the same tenant submitted before, the server SHALL return the verdict and SHALL NOT issue an upload URL. | Goal 2 |
| RFC-0010-R37 | When a tenant submits a hash that only other tenants submitted before, the server SHALL issue an upload URL and SHALL return the verdict only after the analysis service verifies the upload. | RFC-0008 |
| RFC-0010-R38 | While an upload for a hash is in progress, the server SHALL NOT issue a second upload URL for that hash. | Goal 2 |
| RFC-0010-R5 | When the server accepts a submission, the server SHALL issue a presigned PUT URL that expires in 15 minutes or less. | Goal 2 |
| RFC-0010-R6 | The server SHALL NOT receive, proxy or keep sample bytes. | Goal 2 |
| RFC-0010-R7 | When the agent or the console uploads a sample, the submitter SHALL encrypt the sample to the public key of the analysis service before the upload. | Security |
| RFC-0010-R8 | When the analysis service takes a job, the service SHALL get the sample with a presigned GET URL that expires in 15 minutes or less. | Goal 2 |
| RFC-0010-R9 | When the analysis service downloads a sample, the service SHALL decrypt it and SHALL compare its SHA-256 hash and size with the job. | Security |
| RFC-0010-R10 | If the hash or the size of a downloaded sample does not agree with the job, then the analysis service SHALL fail the job and SHALL delete the object. | Security |
| RFC-0010-R11 | The analysis service SHALL run each tool that reads sample bytes inside a VM, and SHALL NOT run sample bytes on the host. | Goal 3 |
| RFC-0010-R12 | When an analysis run ends, the analysis service SHALL destroy the VM and its writable disk. | Goal 3 |
| RFC-0010-R13 | The analysis service SHALL start each analysis VM from a read-only base image. | Goal 3 |
| RFC-0010-R14 | While the network profile of a run is `none`, the analysis service SHALL give the VM no network device. | Security |
| RFC-0010-R15 | While the network profile of a run is `simulated`, the analysis service SHALL connect the VM only to the simulated services, and SHALL record all packets. | Security |
| RFC-0010-R16 | While the network profile of a run is `proxied`, the analysis service SHALL let the VM connect only through the recording proxy, and SHALL record each URL and the hash of each downloaded body. | Goal 6 |
| RFC-0010-R39 | When the analysis service starts a `proxied` run, the service SHALL make a new CA for that run, SHALL put only the CA certificate in the guest, and SHALL delete the CA private key when the run ends. | Security |
| RFC-0010-R40 | When a dynamic run ends, the guest agent SHALL record the path and the SHA-256 hash of each file that has a change time after the start of the run. | Goal 6 |
| RFC-0010-R41 | When the server issues an upload URL, the server SHALL sign the `Content-Length` and the `x-amz-checksum-sha256` of the encrypted object into the URL. | Security |
| RFC-0010-R42 | When `zorva-cli run-script` and the analysis service start a script, they SHALL use the same interpreter. | Goal 6 |
| RFC-0010-R17 | The analysis service SHALL use the `simulated` profile for a submission from automatic escalation unless the administrator selects another profile. | Security |
| RFC-0010-R18 | When the analysis service finds a Firecracker binary and a usable `/dev/kvm`, the service SHALL use the Firecracker backend unless configuration selects QEMU. | Goal 4 |
| RFC-0010-R19 | If the Firecracker backend is not available, then the analysis service SHALL use the QEMU backend and SHALL show the backend in its status. | Goal 4 |
| RFC-0010-R20 | When the analysis service starts, the service SHALL read the CPU vulnerability state of the host and SHALL report it to the server. | Security |
| RFC-0010-R21 | If the host reports an SMT side-channel exposure and the VM CPU set is not isolated, then the analysis service SHALL NOT start dynamic runs unless configuration accepts the risk. | Security |
| RFC-0010-R22 | The analysis service SHALL stop each dynamic run at its time limit. | Goal 3 |
| RFC-0010-R23 | When the analysis service finishes a job, the service SHALL send a report with one verdict from `clean`, `suspicious`, `malicious` and `unknown`. | Goal 1 |
| RFC-0010-R24 | Where AI is configured, the analysis service SHALL send only the extracted report to the AI provider, and SHALL NOT send sample bytes. | Privacy |
| RFC-0010-R25 | Where AI is configured, the analysis service SHALL NOT let an AI result decrease the rule verdict. | Security |
| RFC-0010-R26 | When the server stores a verdict, the server SHALL add a hash list entry for each tenant that submitted the hash. | Goal 5 |
| RFC-0010-R27 | When an administrator changes a verdict, the server SHALL record the change in the audit log. | Security |
| RFC-0010-R28 | The server SHALL NOT show the device, path or user of a submission to another tenant. | RFC-0008 |
| RFC-0010-R29 | When the hash lists of a tenant change, the server SHALL send the change to agents of the tenant in a signed list document at the next sync. | Goal 5 |
| RFC-0010-R30 | While the agent has no connection to the server, the agent SHALL use the last signed hash lists and the local list files. | Mission: offline |
| RFC-0010-R31 | When `zorva-cli run-script` starts a script, the agent SHALL start the local copy that it hashed, and SHALL NOT download the script again. | Goal 6 |
| RFC-0010-R32 | If the hash of a script is on a deny list, then `zorva-cli run-script` SHALL NOT start the script. | Goal 6 |
| RFC-0010-R33 | If the hash of a script is on no list, then `zorva-cli run-script` SHALL apply the `unknown_script` action of the policy. | Goal 6 |
| RFC-0010-R34 | The object store SHALL delete sample objects after the retention period of the deployment. | Privacy |
| RFC-0010-R35 | The server SHOULD do hash-only lookups in public sources only when the administrator turns them on. | Privacy |
| RFC-0010-R36 | The analysis service SHALL authenticate to the server with its own enrolled identity, which permits only the analysis API. | Security |

## 5. Guide-level explanation

### 5.1 Self-hosting administrator: set up the analysis service

The administrator needs three items:

1. An S3-compatible object store with one bucket. Cloudflare R2 is the
   default. MinIO and Garage also operate.
2. A Linux host with KVM. A home server, a small PC or a VPS with nested
   virtualization can be the host.
3. The `zorva-analyzer` package for the host.

The procedure:

1. In the console, open **Settings > Deep scan**.
2. Enter the bucket endpoint, the bucket name and the access key.
3. Click **Add analysis service**. The console shows an enrolment code.
4. On the analysis host, install the `zorva-analyzer` package.
5. Run `sudo zorva-analyzer enroll --server https://zorva.example.org --code <code>`.
6. Run `sudo systemctl enable --now zorva-analyzer`.
7. In the console, make sure that the service shows `Ready`.

The service downloads the signed guest images on its first start. The
console then shows the backend, the CPU set and the side-channel state:

```text
Analysis service analyzer-1         Ready
Backend                             Firecracker 1.19.0 (KVM)
VM CPU set                          36-39 (isolated)
Side channels                       L1TF, MDS: SMT vulnerable. CPU set isolated: dynamic runs permitted.
Queue                               2 waiting, 1 running
```

If the CPU set is not isolated and SMT is on, the line says
`Dynamic runs stopped: isolate the VM CPU set or accept the risk`.
Static analysis continues.

The configuration file is `/etc/zorva-analyzer/config.toml`:

```toml
[server]
url = "https://zorva.example.org"

[sandbox]
backend = "auto"            # auto | firecracker | qemu
cpus = "36-39"              # cores for analysis VMs only
max_parallel_runs = 2
vm_memory_mib = 1024
run_time_limit_secs = 180
accept_smt_risk = false

[ai]                        # optional; leave out to turn AI off
openrouter_api_key_file = "/etc/zorva-analyzer/openrouter.key"
classifier_model = "typesafe/jev-1.13"
explainer_model = "deepseek/deepseek-v4.1-flash"
deny_provider_data_collection = true
```

### 5.2 Administrator: examine an installer

1. In the console, open **Deep scan** and click **Submit file**.
2. Select the installer.

The browser calculates the hash. If the hash has a verdict, the console
shows it immediately. If not, the browser encrypts the file and uploads it
directly to the bucket. The console then shows the job:

```text
tool-2.4.1-x86_64.AppImage   sha256 9f2c…   Running (dynamic, simulated network)   1 min 12 s
```

When the job finishes, the report shows:

- the verdict and the reasons for it, for example
  `YARA rule linux_cron_persistence` or `writes ~/.config/autostart`
- the file type, the unpacked files and the signatures
- the processes, the file changes and the network connections from
  the dynamic run
- the AI summary, if AI is on
- the actions **Allow in policy**, **Block in fleet** and
  **Change verdict**

### 5.3 Administrator: policy for agent escalation

Policy section `deep_scan`:

```toml
[deep_scan]
upload_quarantined = "ask_admin"   # off | ask_admin | auto
upload_unknown_executables = false
max_upload_mib = 200
unknown_script = "ask_user"        # allow | ask_user | block
script_verdict_wait_secs = 300
```

- `upload_quarantined`: what the agent does with a file that the local
  engines quarantine. With `ask_admin`, the agent sends the hash and
  the metadata. An administrator clicks **Request sample** in the
  console. Then the agent uploads the file.
- `upload_unknown_executables`: if `true`, the agent submits an
  executable file that is not owned by a package, is not on a list and
  starts on the device.

### 5.4 Device user

`zorva-cli status` shows deep scan when policy turns it on:

```text
Deep scan          on (uploads: quarantined files, after admin request)
Last upload        2026-12-17 14:02  /home/sam/Downloads/tool.bin  sha256 9f2c…
```

The desktop notification shows each upload: "Zorva sent a file for
analysis: tool.bin. Your administrator gets the result."

### 5.5 User: check an install script

```text
$ zorva-cli run-script https://example.com/install.sh
Downloaded install.sh (12.4 KiB) sha256 3b7a…
Not on a list. Sent to analysis. Waiting for a verdict (up to 5 min)…
Verdict: clean. The script downloaded 1 file:
  https://example.com/releases/tool-2.4.1.tar.gz  sha256 c01d…
Start the script now with sh? [y/N] y
```

Other results:

- On an allow list: the script starts after one confirmation.
- On a deny list: "Blocked: install.sh is on the deny list of your
  organization (malicious, 2026-12-01)."
- Unknown and offline: the agent shows the local static findings and
  applies `unknown_script`.

Options: `--shell bash`, `--yes` (only when policy permits), and
`-- <args>` for script arguments. An unenrolled device uses the local
list files and the static rules only.

## 6. Reference-level explanation

### 6.1 Components

| Component | Workspace and crate | License | Function |
|-----------|---------------------|---------|----------|
| Shared types | `client/`, `zorva-core::deep_scan` | MIT OR Apache-2.0 | Submission, job, report, verdict, hash list entry, list document |
| Agent upload and lists | `client/`, `zorva-agent` and `zorva-protect` | MIT OR Apache-2.0 | Hash, encrypt, upload, list cache, escalation |
| `zorva-cli run-script` | `client/`, `zorva-cli` | MIT OR Apache-2.0 | Download, hash, check, start |
| Server API and queue | `server/`, `zorva-server` | AGPL-3.0-only | Submissions, presigned URLs, job leases, reports, lists |
| Console pages | `server/console` | AGPL-3.0-only | Settings, submit, jobs, reports, lists |
| Analysis service | `server/`, new crate `zorva-analyzer` | AGPL-3.0-only | Queue worker, VM backends, pipeline, AI |
| Guest agent | `server/`, new crate `zorva-analyzer-guest` | AGPL-3.0-only | Runs in the VM: tools, tracing, results over vsock |
| Guest images | `server/deploy/analyzer-images/` | AGPL-3.0-only (recipes) | Kernel and root file systems for the `static` and `dynamic` images |

### 6.2 Data flow

```mermaid
sequenceDiagram
    participant A as Agent or console
    participant S as Zorva server
    participant B as Object store
    participant Z as zorva-analyzer
    participant V as Analysis VM
    A->>S: submit {sha256, size, encrypted sha256 and size, type, source}
    S-->>A: known verdict, or upload URL (PUT, 15 min)
    A->>B: PUT encrypted sample
    A->>S: uploaded
    Z->>S: lease job
    S-->>Z: job + GET URL (15 min)
    Z->>B: GET encrypted sample
    Z->>Z: decrypt, check hash and size
    Z->>V: attach sample as read-only disk
    V-->>Z: results over vsock
    Z->>S: report + verdict
    S-->>A: verdict and list change at next sync
```

### 6.3 Object store

- One bucket. Object keys:
  - `samples/<sha256>.age`: the encrypted sample. One object for each
    hash, for all tenants.
  - `artifacts/<job-id>/<name>`: packet capture, file change list,
    downloads from the `proxied` profile, and unpacked files. The
    service also encrypts these.
- A lifecycle rule deletes `samples/` after the retention period
  (default 30 days) and `artifacts/` after 90 days.
- The server holds the store credential and makes the presigned URLs.
  It does not read or write objects. It deletes an object only
  when an administrator tells it to.
- For console uploads, the bucket CORS rule permits `PUT` from the
  console origin only.
- The submitter encrypts the sample first (section 6.4). It then sends
  the hash and the size of the plaintext, and the SHA-256 hash and the
  size of the encrypted object.
- The upload URL signs `content-type: application/octet-stream`,
  `Content-Length` and `x-amz-checksum-sha256` of the encrypted object
  (RFC-0010-R41). The store rejects a body with a different size or
  hash. A test on 2026-12-17 confirmed this on R2 and on Garage (see
  [Research: deep scan spikes](Research-Deep-Scan-Spikes)). The
  analysis service also checks the plaintext size and hash
  (RFC-0010-R9).
- The presign credential has access to the objects of one bucket only.
  The administrator sets the lifecycle rule and the CORS rule one time,
  at setup, with the administration tools of the store. On R2 this is
  the Cloudflare dashboard or API, because a bucket token cannot change
  these rules.

### 6.4 Sample encryption

The analysis service makes an X25519 key pair (age format) at
enrolment. The server publishes the public key to agents and to the
console. The submitter encrypts the sample with age before the upload.
The console uses `typage` in the browser. Thus:

- The object store and its operator cannot read the sample.
- An encrypted sample cannot start by accident on a host that gets
  the object.
- The Zorva server cannot read a sample, even with the store
  credential.

The job holds the SHA-256 hash of the plaintext. The service keeps the
private key in `/var/lib/zorva-analyzer/` with mode `0600`. If several
services share one server, each service has its own key. The submitter
encrypts to all keys of the active services.

Version 1 does not analyse retained samples again automatically. If
the key of a service changes, or a new service cannot decrypt a
retained sample, the server asks a submitter for the sample again.
The server issues one upload URL for each hash at a time
(RFC-0010-R38). A second submitter of the same hash gets the state
`pending` and waits for the verdict.

### 6.5 Server API

Agent routes (mutual TLS, device certificate):

| Route | Function |
|-------|----------|
| `POST /api/v1/deep-scan/submissions` | Body: hash, size, file type, source (`quarantine`, `unknown_executable`, `script`, `manual`), optional source URL. Response: `known` with verdict, `upload` with URL and headers, `pending_admin`, or `rejected` with reason. |
| `POST /api/v1/deep-scan/submissions/{id}/uploaded` | The agent tells the server that the upload finished. The server makes the job. |
| `GET /api/v1/deep-scan/verdicts/{sha256}` | Verdict for one hash, for `zorva-cli run-script` while it waits. The query has the `device_id` of the device. |
| `GET /api/v1/deep-scan/recipients` | The age public keys of the active analysis services. The query has the `device_id` of the device. |

The signed list document goes in the existing `/api/v1/sync` response.

Console routes (administrator session, roles from RFC-0008):

| Route | Role | Function |
|-------|------|----------|
| `POST /api/v1/admin/deep-scan/submissions` | Admin | Same as the agent route, for the browser. |
| `POST /api/v1/admin/deep-scan/requests` | Admin | Ask an agent for a sample. The server queues a signed `RequestSample` remote command. |
| `GET /api/v1/admin/deep-scan/jobs` and `GET …/jobs/{id}` | Viewer | Jobs and reports. |
| `GET /api/v1/admin/deep-scan/recipients` | Viewer | The age public keys of the active analysis services, for the browser. |
| `GET /api/v1/admin/deep-scan/services` | Viewer | Analysis services, their last contact and status. |
| `POST /api/v1/admin/deep-scan/services/codes` | Owner | Makes a one-time enrolment code for an analysis service. The code is valid for 1 hour. |
| `POST /api/v1/admin/deep-scan/services/{id}/revoke` | Owner | Revokes an analysis service. |
| `PUT /api/v1/admin/deep-scan/verdicts/{sha256}` | Admin | Change a verdict. Audited. |
| `GET/PUT /api/v1/admin/deep-scan/lists` | Admin | Hash list entries. Audited. |
| `GET/PUT /api/v1/admin/deep-scan/settings` | Owner | Store, retention, lookups, services. |

Analysis service routes (mutual TLS, analyzer certificate with role
`analyzer`):

| Route | Function |
|-------|----------|
| `POST /api/v1/analysis/enroll` | No client certificate. The service sends a one-time code. The server issues a client certificate for 365 days. |
| `POST /api/v1/analysis/jobs/lease` | Long poll. Returns one job and a lease of 10 minutes, or `204` after 25 seconds. The wait is shorter than the request timeout of 30 seconds. |
| `POST /api/v1/analysis/jobs/{id}/extend` | Extends the lease. |
| `POST /api/v1/analysis/jobs/{id}/sample-url` | Returns a GET URL for the sample. |
| `POST /api/v1/analysis/jobs/{id}/artifact-urls` | Returns PUT URLs for named artifacts. |
| `POST /api/v1/analysis/jobs/{id}/report` | Report and verdict. Ends the job. |
| `POST /api/v1/analysis/jobs/{id}/fail` | Error. The server tries the job again up to 2 times, then sets `unknown`. |
| `POST /api/v1/analysis/status` | Backend, versions, CPU set, side-channel state, capacity. |

If a lease expires, the job goes back into the queue. The server keeps
the queue in Postgres with `SELECT … FOR UPDATE SKIP LOCKED`.

### 6.6 Data model

New tables: `analysis_services`, `analysis_samples` (hash, size, file
type, first seen), `analysis_submissions` (tenant, device or user,
source, path, source URL, time), `analysis_jobs` (sample, state,
lease, attempts, network profile, service), `analysis_reports` (job,
verdict, rule verdict, AI verdict, report JSON) and
`hash_list_entries` (tenant, hash, kind `allow` or `deny`, source
`admin`, `analysis` or `lookup`, expiry, note).

Version 1 has one tenant. Each new table has a `tenant_id` column
with one default value. When RFC-0008 is implemented, these rules
apply:

- Several tenants can submit one hash. The service analyses the
  sample one time.
- A tenant gets a verdict only for a hash that it submitted with an
  upload. A tenant that submits a hash that only other tenants
  submitted must upload the file. The service then does a `verify`
  job: it decrypts the file and compares the hash, with no VM. After
  this job, the server copies the verdict to the tenant
  (RFC-0010-R37). Thus a tenant cannot learn from a hash alone that
  another tenant had the file.
- Verdicts from the analysis service are shared. Verdict changes and
  list entries from an administrator stay in the tenant of that
  administrator. Thus one tenant cannot change the result of another
  tenant.
- Submission rows stay private to their tenant (RFC-0010-R28).

### 6.7 Hash lists on the agent

- The list document has the tenant, a version, and the entries. The
  server signs it with the policy key. The agent rejects a document
  with a bad signature or a lower version.
- The agent keeps the document in its local store. It reads local
  files in `/etc/zorva/hash-lists.d/*.toml`. Local `deny` entries win
  over server `allow` entries.
- `zorva-protect` blocks the execution of a `deny` hash with the
  existing fanotify path. It quarantines the file.
- An `allow` entry from analysis of a script expires after 7 days. An
  `allow` entry from an administrator has no expiry unless the
  administrator sets one.

### 6.8 Analysis pipeline

For each job, `zorva-analyzer` does these steps:

1. **Fetch.** Get the GET URL, download, decrypt, and check the hash
   and size. Write the plaintext to a raw disk image in a private
   directory. Do not run it on the host.
2. **Static run.** Start a VM from the `static` image. Attach the
   sample disk as read-only. The guest agent:
   - finds the file type (libmagic, `goblin` for ELF and PE)
   - unpacks archives and installers recursively (unblob, 7z,
     `rpm2cpio`, `dpkg-deb`, msitools), with a depth limit of 5 and a
     size limit
   - scans with YARA-X rules and ClamAV
   - runs capa and FLOSS on ELF and PE files
   - checks signatures: RPM GPG, Authenticode (`osslsigncode`),
     detached GPG
   - checks shell scripts with ShellCheck and the Zorva script rules
3. **Dynamic run** (Linux ELF, shell, Python and Perl scripts, `.rpm`,
   `.deb`, AppImage). Start a VM from the `dynamic` image with the
   network profile of the job. The guest agent starts the sample with
   an unprivileged user account. It uses `sudo` for package installs. It
   records:
   - the process tree, `execve` calls, file opens and network connects
     with eBPF (`bpftrace` or a small libbpf program). `strace -f` is
     the fallback.
   - each new or changed file, with its path and SHA-256 hash. The scan
     uses the change time, not the modification time, because `tar`
     keeps the modification time of extracted files. The scan includes
     all files, not only executable files (RFC-0010-R40).
   - new services, timers, cron entries, autostart files and SSH keys
   - the packet capture from the host side of the tap device
4. **Score.** Apply the verdict rules (section 6.10).
5. **AI** (optional). Section 6.11.
6. **Report.** Upload artifacts with artifact URLs. Send the report.
   Destroy the VMs and delete the plaintext.

The static image and the dynamic image are Fedora 45 minimal root
file systems (about 430 MiB) with a Zorva guest kernel. The guest
kernel is Linux 6.18 LTS. Its configuration is the Firecracker file
`microvm-kernel-ci-x86_64-6.18.config`, the Firecracker
`ftrace.config` fragment and a Zorva fragment (BTF, kprobes, uprobes,
BPF events, vsock, overlay). The build removes DWARF and keeps BTF
(41 MiB). The Firecracker CI kernel does not have BTF or kprobes. The
guest init makes `/dev/fd` and the standard stream links, because
`bpftrace` needs them. A test on 2026-12-17 measured 0.30 s from start
to the guest init. The project CI builds the images from the recipes in
`server/deploy/analyzer-images/` and signs them with the release
signing key. A host can also build the images locally with
`zorva-analyzer images build`. The service checks the signature of a
downloaded image before it uses it.

The static VM has no network. The host downloads ClamAV and YARA rule
updates (`freshclam` and the configured rule sources) on a schedule.
It writes them to a signatures disk image. The service attaches that
image to the static VM as read-only. The host downloads signatures,
not samples, so this download does not touch sample bytes.

### 6.9 VM backends and network profiles

The `SandboxBackend` trait has these functions: `prepare(image)`,
`start(run_spec) -> RunHandle`, `wait(handle, limit)`,
`destroy(handle)`. `run_spec` gives the image, the sample disk, the
memory, the vCPUs, the CPU set, the network profile and the vsock port.

| Item | Firecracker (primary) | QEMU/KVM (fallback) |
|------|----------------------|----------------------|
| Host | Linux with KVM, x86_64 or aarch64 | Linux with KVM. TCG without KVM operates but is slow, and the console shows a warning. |
| Isolation | `jailer`: chroot, cgroup, seccomp, own UID | QEMU with `-sandbox on`, own UID, cgroup |
| Device model | Small: virtio-blk, virtio-net, vsock, serial | Large: more emulated devices, larger attack surface |
| Start time | About 1 s (measured 0.65 s to the guest on a 2013 Intel Xeon test host) | About 3 to 10 s |
| Memory overhead | Small | Larger |
| Windows guests | Not possible | Possible (subsequent milestone) |
| Snapshots | Optional, for faster start | qcow2 overlay |
| Tested CPUs | Upstream tests Skylake and newer. Ivy Bridge works (project test host). | Wide |

An isolated CPU set is a cgroup v2 cpuset partition of type
`isolated` or `root` for the analysis VMs. The set contains the two
SMT sibling threads of each core in it, and no other cgroup uses these
CPUs. The service checks these three conditions at start and before
each dynamic run. This definition needs no reboot.

Network profiles:

- `none`: no network device. Default for the static run.
- `simulated`: a tap device on an isolated bridge. INetSim on that bridge answers DNS, HTTP, HTTPS
  and SMTP. The bridge has no route out. Default for escalation.
- `proxied`: a tap device whose only route is a recording HTTP(S)
  proxy on the host. The proxy permits `GET` and `HEAD`, records each
  URL, keeps each body as an artifact, and limits size and count.
  Default for `script` submissions and selectable for console
  submissions.
  - The service makes a new CA for each run. The guest trusts the CA
    certificate. The proxy decrypts TLS with it and records the URL and
    the hash of each body (RFC-0010-R39). Without a CA, the proxy sees
    only host names (tested on 2026-12-17).
  - A client that pins its certificate fails, or bypasses the CA. For
    those downloads, the report has the host name from CONNECT and the
    file hashes from the disk scan in the guest (RFC-0010-R40).
  - The guest sets `http_proxy`, `https_proxy`, `SSL_CERT_FILE` and
    `CURL_CA_BUNDLE`. A subsequent version can add a transparent proxy
    for clients that ignore these variables.

### 6.10 Verdict rules

The rule verdict is the highest result of these checks:

- `malicious`: a deny list entry, a ClamAV detection, a YARA rule with
  tag `malicious`, or a dynamic behavior rule with severity `high`
  (for example, an encrypted file write loop, or a write to
  `/etc/ld.so.preload`).
- `suspicious`: a YARA rule with tag `suspicious`, a persistence
  change, a connection to an address from a FLOSS string, a packed
  ELF, a script that downloads and starts a file from a host that is
  not its own host, or a run that stopped early.
- `clean`: none of the above, and the static run and the dynamic run
  finished.
- `unknown`: the job failed, or the file type has no analysis.

A valid signature from a key that the administrator trusts gives a
`clean` result for a file with no `malicious` rule. It also shows in
the report.

### 6.11 AI step

The service sends the report JSON to OpenRouter. The report JSON has
behavior, rule hits, strings truncated to 200 characters each, URLs
and hashes. It does not contain sample bytes.

1. **Classifier.** The default model is `typesafe/jev-1.13` with the
   OpenRouter Decisions API (`POST https://openrouter.ai/api/v1/decisions`).
   The request gives the report as `state` and a list of typed
   questions. The response gives a typed answer for each question,
   not free text. Questions: `verdict` (choice of the four verdicts),
   `confidence` (score), `behaviors` (choices: persistence,
   credential access, download and start, privilege escalation,
   destruction, none).
2. **Explainer.** The default model is
   `deepseek/deepseek-v4.1-flash` with chat completions. It writes a
   summary of 150 words or fewer for an administrator, and maps
   behavior to MITRE ATT&CK identifiers.

Rules:

- The final verdict is the rule verdict. An AI `suspicious` or
  `malicious` result can increase `clean` to `suspicious`. AI cannot
  decrease a verdict (RFC-0010-R25). The report shows both results.
- Requests set the OpenRouter `provider.data_collection` field to
  `deny` when `deny_provider_data_collection` is true.
- If OpenRouter is not available, the job finishes without AI. The
  report says so.

### 6.12 Agent escalation

- The agent sends a submission for a quarantined file when
  `upload_quarantined` is not `off`. With `ask_admin`, the server
  returns `pending_admin`. The console shows the file. When an
  administrator clicks **Request sample**, the server queues the
  `RequestSample` remote command, and the agent uploads.
- The agent reads the sample from the quarantine vault. It does not
  read the original path again.
- With `upload_unknown_executables`, the agent submits each new
  executable file that the fanotify path sees, if the file is not owned by an RPM package and is
  not on a list. The agent sends no more than 20 submissions in each
  hour.
- The agent keeps submissions in its queue while it is offline.

### 6.13 `zorva-cli run-script`

The command is in `zorva-cli` and runs with the account of the user.
It asks `zorvad` over the local IPC connection (`zorva-ipc`) for the
list check and for the submission. Thus the device certificate stays
available only to `zorvad`. On an unenrolled device, `zorvad` uses the
local list files only. Steps:

1. Download the URL with the system TLS roots into a private file
   (`0600`, in `$XDG_RUNTIME_DIR`). Limit: 5 MiB.
2. Calculate the SHA-256 hash.
3. Check the local list files, then the signed list document.
4. If the hash is on a deny list, stop.
5. If the hash is on no list, and the device is enrolled and online,
   submit it with source `script` and the source URL. Wait up to
   `script_verdict_wait_secs`.
6. If no verdict comes, show the local static findings and apply
   `unknown_script`.
7. Start the interpreter with the local file as its argument. Give
   the script the same standard input and arguments as the user gives.

The interpreter comes from the `--shell` option. Without the option,
it comes from the shebang line of the script. If the script has no
shebang line, the interpreter is `sh`. The submission includes the
interpreter, and the analysis service uses the same one
(RFC-0010-R42). Some installers require `bash`: the nvm installer
stops when `sh` starts it.

The command does not download the URL a second time (RFC-0010-R31).

### 6.14 Public hash lookups

Off by default. When an Owner turns them on, the server sends only the
hash to CIRCL hashlookup (known files, including NSRL) and to
MalwareBazaar. A hit adds a `lookup` entry with its source. The server
does a lookup before it issues an upload URL. Thus a known file does
not need an upload.

## 7. Mission alignment

- **Client without a server:** `zorva-cli run-script`, the local list
  files and the static script rules operate without enrolment. Only
  the sandbox verdict needs the server. An enrolled agent that is
  offline uses the last signed list document (RFC-0010-R30) and keeps
  submissions in its queue.
- **Self-hosting:** the server needs an S3-compatible bucket. A
  self-hosted MinIO or Garage bucket is free. R2 is a default for
  convenience, not a requirement. The analysis service needs one
  Linux host with KVM. The host can be the same host as the server.
  Deep scan is optional. The server operates without it.
- **Transparency to the device user:** `zorva-cli status` shows the deep
  scan policy and each upload. A desktop notification shows each
  upload (RFC-0010-R2). Nothing uploads unless policy permits it
  (RFC-0010-R1).
- **License zone:** shared types in `zorva-core` (MIT OR Apache-2.0).
  Agent and CLI code in `zorva-agent`, `zorva-protect` and `zorva-cli`
  (MIT OR Apache-2.0). `zorva-analyzer` and `zorva-analyzer-guest` in
  the server workspace (AGPL-3.0-only). Client crates do not depend on
  the new server crates. New dependencies:
  - Client: `age` (MIT OR Apache-2.0).
  - Server: `yara-x` (BSD-3-Clause), `goblin` (MIT), and an S3
    presign crate. The S3 presign crate is chosen at implementation,
    with license check. Firecracker (Apache-2.0) and QEMU
    (GPL-2.0) are separate programs, not linked.
  - Guest images: ClamAV (GPL-2.0), capa and FLOSS (Apache-2.0),
    unblob (MIT), ShellCheck (GPL-3.0) and INetSim (GPL-2.0). These
    are separate programs.

## 8. Security and privacy

Threats and controls:

| Threat | Control |
|--------|---------|
| Sample escapes the VM | Hardware VM, small device model, `jailer`, own UID, seccomp. No sample bytes on the host outside a raw image file. |
| Hostile file attacks a parser (ClamAV, unblob, capa) | Parsers run in the static VM, not on the host (RFC-0010-R11). |
| Side channel from a VM to other workloads (L1TF, MDS, MMIO stale data) | Dedicated CPU set with SMT siblings. Dynamic runs stop if not isolated (RFC-0010-R21). CPUs from before 2018 can have SMT exposure and no MMIO stale data mitigation. |
| Sample attacks the internet | `simulated` profile by default. `proxied` permits only `GET` and `HEAD` through a proxy with limits. A `GET` can still send data in its URL, so `proxied` is not the default for escalated files. |
| Per-run CA misuse | The CA private key stays on the host and is deleted after the run (RFC-0010-R39). The guest trusts only that CA, and only for that run. |
| Upload URL misuse | 15-minute expiry. One key for each submission. Hash and size check. Object deleted on a mismatch (RFC-0010-R10). |
| Store operator reads samples | age encryption to the analysis service key (RFC-0010-R7). |
| False report from a fake analysis service | Analyzer certificate with role `analyzer` only (RFC-0010-R36). Audit of service enrolment. |
| Poisoned allow list | Signed list document. Local deny wins. Script allow entries expire. Changes audited. |
| Different script for the checker and the shell | One download. The shell starts the hashed copy (RFC-0010-R31). |

Data that deep scan keeps, and why:

- The sample, encrypted, in the bucket, for the retention period. The
  service needs it to analyse it again after a rule update.
- Submission metadata (tenant, device, path, source URL, time) in
  Postgres. The administrator needs it to find the affected devices.
- Reports and verdicts in Postgres. They are the result.
- Artifacts, encrypted, in the bucket, for 90 days. An administrator
  needs them to check a verdict.

A sample can contain personal data (for example a document with a
macro). The upload is off by default. The device user sees each
upload. The AI step gets only extracted data, and only when
configured. Strings in the report can still contain personal data.
The documentation must say this.

## 9. Testing

- **Unit tests:** submission state machine, lease expiry, verdict
  rules, list signature and version checks, local list merge
  (RFC-0010-R30, R32), age encryption round trip, `run-script` single
  download (R31), AI verdict merge (R25).
- **Integration tests (server):** Postgres and a Garage container. A
  submission gets an upload URL, a known hash gets no URL (R4, R5), a
  wrong hash is deleted (R10), tenant separation (R28), audit rows (R27).
- **Integration tests (analyzer):** on a runner with `/dev/kvm`, the
  Firecracker backend runs the static and dynamic images. Test samples:
  - the EICAR test file
  - a clean ELF binary
  - a script that adds a cron entry and connects to a host
  - a script that downloads a second file through the `proxied`
    profile
  
  The repository keeps no real malware. Tests check R11 to R17 and
  R22 to R23.
- **Test runners:** the KVM tests run on GitHub-hosted Linux runners
  with `/dev/kvm`. A maintainer also runs the analyzer tests on a host
  with an older CPU before each release. That host is
  not a CI runner, because a public repository must not start jobs on
  a home server.
- **Tenant test (after RFC-0008):** a second tenant that sends only a
  hash gets no verdict. After an upload and a `verify` job, it gets the
  verdict (R37). A second upload for the same hash waits (R38).
- **Backend parity test:** the same samples on the QEMU backend give
  the same verdicts (R18, R19).
- **VM end-to-end test (Fedora 45):** an enrolled agent quarantines
  the EICAR file. An administrator requests the sample. The verdict
  `malicious` comes back, the hash goes on the deny list, and a second
  device blocks the hash (R1, R2, R26, R29).
- **Side-channel gate test:** a fake vulnerability directory with
  `SMT vulnerable` and no isolated CPU set stops dynamic runs (R20,
  R21).

## 10. Drawbacks

- One more service to operate, with guest images to update.
- Analysis of hostile files on a home server has a residual risk.
  CPUs from before 2018, for example the Intel Xeon E5 v2 family, have side-channel
  exposure that microcode will not fix.
- Version 1 does not start Windows files. Many installers that small
  administrators examine are Windows files.
- A sandbox verdict can be wrong. Evasive malware can give `clean`.
- A cloud bucket costs money above the free tier.

## 11. Rationale and alternatives

- **Native Rust service with Firecracker (selected).** One binary, fast
  disposable VMs, a small attack surface, and the same language as
  Zorva. See ADR-0007.
- **A broker in front of CAPEv2.** Rejected. CAPEv2 is strong for
  Windows, but it is a large Python stack with a number of databases. Its
  Linux analysis is weak, and Linux is the scope of version 1.
- **QEMU only.** Rejected as the primary backend because it is slower
  and has a larger device model. It stays as the fallback and as the
  future Windows backend.
- **Containers (gVisor, Podman).** Rejected for sample execution. They
  share the host kernel, or depend on a user-space kernel. OpenSSF
  package-analysis uses gVisor, and that is acceptable for packages,
  but this design must accept any file.
- **DRAKVUF Sandbox.** Rejected. It needs Xen, which does not operate
  next to the KVM guests on a typical host.
- **Upload through the Zorva server.** Rejected. The server must not
  hold samples. Presigned URLs keep the server small.
- **If the project does not do this:** administrators continue to
  trust, delete or upload to public services, and Zorva has no closed
  loop from detection to fleet block.

## 12. Prior art

- **CAPEv2:** the most used open-source sandbox. KVM Windows guests,
  config extraction and unpacking. Heavy to operate.
- **Cuckoo3 (CERT-EE):** a rewrite of Cuckoo. Not ready for
  production use.
- **DRAKVUF Sandbox (CERT.pl):** agentless analysis from the
  hypervisor. Hard for malware to find. Needs Xen.
- **CERT.pl Karton and MWDB:** a job queue of small workers, and a
  sample database with parent and child artifacts. The queue and
  lineage model of this RFC come from them.
- **CCCS Assemblyline:** a large static and dynamic triage platform.
  Good model for the verdict rules and the service plugins.
- **OpenSSF package-analysis:** starts npm and PyPI packages in gVisor
  and records system calls, files and network. Good model for the
  `proxied` profile and script analysis.
- **Commercial EDR products:** they upload unknown files to a vendor
  cloud for detonation. Zorva gives the same loop, but the
  administrator keeps the samples.
- **Tools:** YARA-X, ClamAV, capa, FLOSS, unblob, ShellCheck,
  INetSim and FakeNet-NG, Zeek and Suricata, and Volatility 3.
- **EEP backlog #34 to #44:** the earlier plan for sample upload, a
  vault, static triage, Ghidra, Firecracker and INetSim. This RFC
  replaces the parts of those issues that it covers.

## 13. Unresolved questions

- MinIO and AWS S3 behavior for signed `x-amz-checksum-sha256` was not
  tested. R2 and Garage reject a different body.
- Does `typage` encrypt large files (200 MiB) in all supported browsers
  without problems?
- Does OpenRouter apply `data_collection: deny` to the Jev provider?
  The model page does not give a retention policy.
- What default retention period for samples do administrators expect:
  30 days, or less?
- Is 7 days the correct expiry for a script `allow` entry?
- How frequently must the project publish new guest images, apart
  from signature updates?

## 14. Future possibilities

- Windows dynamic analysis with the QEMU backend (the next milestone).
- Shell hook for `curl | sh` (#98) and a kernel-level watch (#99).
- eBPF tracing in the guest (the guest kernel already has BTF).
- Memory analysis with Volatility 3 at the end of a run.
- Zeek or Suricata on the packet capture.
- Ghidra or rizin headless analysis on request.
- Fuzzy hashes (TLSH, ssdeep) to find files that are almost the same.
- Sharing of verdicts (not samples) between Zorva servers that opt in.

## 15. Implementation plan

The epic is [Zorva #107](https://github.com/OpenHATOS/zorva/issues/107). Each phase has one issue: [#108](https://github.com/OpenHATOS/zorva/issues/108) to [#115](https://github.com/OpenHATOS/zorva/issues/115), in phase order. The [deep scan implementation plan](Plan-Deep-Scan) gives the tasks for phase 1. The [phase 2 plan](Plan-Deep-Scan-Phase-2) gives the tasks for the analyzer and the static run. The [phase 4 plan](Plan-Deep-Scan-Phase-4) gives the tasks for the console, the agent and the hash lists.

| Phase | Work | Done when |
|-------|------|-----------|
| 1. Types and server queue | `zorva-core::deep_scan` types. Server tables, settings, presigned URLs, submission and lease API, analyzer enrolment. | Integration tests with Garage pass. |
| 2. Analyzer and static run | `zorva-analyzer` with the Firecracker backend, the static image, encryption, the verdict rules and reports. | EICAR and the clean ELF get correct verdicts on a KVM runner. |
| 3. Dynamic run | Dynamic image, guest agent tracing, the `simulated` and `proxied` profiles, the CPU set and side-channel gate. | The cron script gives `suspicious`. The downloaded second file is in the report. |
| 4. Console and agent | Console pages, upload from the browser, agent escalation, `RequestSample`, signed list document, fleet block. | The Fedora end-to-end test passes. |
| 5. `zorva-cli run-script` | Command, local lists, static script rules, policy actions. | CLI tests and the end-to-end test pass. Docs in `web/`. |
| 6. AI | OpenRouter client, Jev classifier, explainer, verdict merge. | Tests with a recorded OpenRouter response pass. |
| 7. QEMU backend | Second backend and parity tests. Docs list the differences. | Parity test passes. |
| 8. Lookups | CIRCL hashlookup and MalwareBazaar, off by default. | Lookup tests pass. |

### 15.1 Status

Phase 1 is implemented in these commits of the Zorva repository: [types](https://github.com/OpenHATOS/zorva/commit/fcd2af2), [configuration, presigner and store](https://github.com/OpenHATOS/zorva/commit/f15a55a), [submission routes](https://github.com/OpenHATOS/zorva/commit/8d65b33), [service enrolment](https://github.com/OpenHATOS/zorva/commit/7dd38ce) and [job lease API, administrator job view and setup guide](https://github.com/OpenHATOS/zorva/commit/ea04e19). The Garage end-to-end test passes. The test needs a running Garage and is not part of the normal test run.

Phases 2 to 8 are not started. This RFC stays in the status `draft`.
