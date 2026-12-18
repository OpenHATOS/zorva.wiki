# Deep Scan Phase 2 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task by task. Each task is one commit. Read issue [#109](https://github.com/OpenHATOS/zorva/issues/109), [RFC-0010](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs) and this page before you start a task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Tracking:** epic [#107](https://github.com/OpenHATOS/zorva/issues/107), phase 2 [#109](https://github.com/OpenHATOS/zorva/issues/109). Phase 1 ([#108](https://github.com/OpenHATOS/zorva/issues/108)) is merged.

**Goal:** Add the `zorva-analyzer` service. The service leases jobs, downloads and decrypts samples, runs the static analysis in a Firecracker VM under `jailer`, applies the verdict rules and sends a report. At the end of phase 2, the EICAR test file gets `malicious` and a clean ELF gets `clean` on a KVM host.

**Architecture:** Two new crates in the AGPL `server/` workspace. `zorva-analyzer` is the host service: CLI, mTLS API client, queue worker, `SandboxBackend` trait, Firecracker backend, signature disk update, static pipeline and verdict rules. `zorva-analyzer-guest` is a small static binary that runs as PID 1 in the guest. It mounts the disks, runs the static tools and sends JSON over vsock. Guest images come from recipes in `server/deploy/analyzer-images/` and have an Ed25519-signed manifest. The server does not receive sample bytes. The analyzer writes plaintext only to a raw disk image in a private directory and attaches that disk read-only to the VM. One new server route, `POST /api/v1/analysis/jobs/{id}/reject-sample`, gives the analyzer a presigned DELETE URL when the plaintext size or hash does not agree with the job (RFC-0010-R9, R10).

**Tech Stack:** Rust 2024, tokio, reqwest with rustls, rustls, age X25519, ring Ed25519, clap, serde, toml, tracing, async-trait. Guest binary: `zorva-analyzer-guest`, static x86_64 musl, serde_json, goblin, tokio-vsock. External programs: Firecracker and jailer, Linux 6.18 LTS, Fedora 45 root file system, file, unblob, 7z, rpm2cpio, dpkg-deb, msitools, YARA-X, ClamAV, capa, FLOSS, osslsigncode, gnupg, ShellCheck, strace, bpftrace, e2fsprogs.

**Spec:** [RFC-0010](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs), [ADR-0007](ADR-0007-Use-Firecracker-with-a-QEMU-Fallback-for-Analysis-VMs), [Research: deep scan spikes](Research-Deep-Scan-Spikes), [Deep scan implementation plan](Plan-Deep-Scan).

## Global constraints

- `zorva-analyzer` and `zorva-analyzer-guest` are in the `server/` workspace and use AGPL-3.0-only. Add them to `server/Cargo.toml` members. `client/` crates do not depend on server crates (`just license-boundary`).
- Shared report types in `client/crates/zorva-core/src/deep_scan.rs` stay MIT OR Apache-2.0. Client crates do not depend on `age`, `goblin` or other analyzer crates.
- New dependencies must pass `cargo deny check licenses`, `cargo audit` and `cargo vet` in `server/`. Update `deny.toml` and `supply-chain/config.toml` in the same commit. Add `age`, `clap`, `toml`, `async-trait`, `goblin` and `tokio-vsock` only with a license entry.
- `unsafe_code = "forbid"` stays. Clippy pedantic stays clean with `-D warnings`.
- The server does not receive, proxy or keep sample bytes (RFC-0010-R6). The analyzer gets bytes only with the presigned GET URL.
- No host tool reads sample bytes (RFC-0010-R11). The fetch step writes plaintext to a raw disk image and calculates the hash while it writes. All parsing, unpacking and inspection runs in the VM.
- Each run starts from a read-only image (RFC-0010-R13). The writable scratch disk is destroyed with the VM (RFC-0010-R12).
- The static run has no network device (RFC-0010-R14). Do not add a network device to the Firecracker configuration when the profile is `none`.
- The service verifies the Ed25519 signature and the SHA-256 hashes of the guest image manifest and files before each run. It does not start a VM with an unverified image.
- Plaintext, decrypted data and run files stay in `/var/lib/zorva-analyzer/`. The directory is mode `0700`. The age identity and TLS client key are mode `0600`.
- The worker extends the job lease before it expires. If an extend call returns `409`, the worker destroys the VM and discards the result.
- A job reports one verdict from `clean`, `suspicious`, `malicious` and `unknown` (RFC-0010-R23). Phase 2 does no dynamic run, no AI step and no hash lookup. `network_profile` must be `none` for a static run.
- RFC-0010 section 6.5 does not list the new `reject-sample` route. Add it to the RFC in the same wiki change as the phase 2 status update.
- Checks: `just rust server`, `just rust client`, `just license-boundary` and `just docs` pass. Run `just rust-security` when a dependency changes.
- Commit on `main`. Each commit message has a `Wiki changes` section or says `Wiki changes: None`.

## Review focus

1. **Verdicts on a KVM host.** The EICAR test file gets `malicious`. A clean ELF gets `clean`. A file type with no analysis gets `unknown`.
2. **Integrity mismatch.** A plaintext size or hash that differs from the job fails the job, returns a DELETE URL and deletes the sample object (R9, R10). The job does not retry.
3. **Image tamper.** A changed manifest, changed image byte or wrong signing key stops the run before `start`. The job fails and no VM starts.
4. **One plaintext path.** A test backend checks that no host command reads the sample path. The analyzer only writes the raw disk image and calculates its hash.
5. **Cleanup after an error.** A timeout, a lost lease, a stopped service or a guest error destroys the VM, removes the scratch disk and removes plaintext in the run directory.
6. **Unpack limits.** A nested archive stops at depth 5, at the configured byte limit and at the configured file limit. The report records the limit hit and the pipeline does not run out of disk.
7. **Static isolation.** The Firecracker configuration has no network device for profile `none`. The root, sample and signatures disks are read-only. Only the scratch disk is writable.

---

### Task 1: Analyzer crate, configuration, identity and enrolment

**Files:**
- Create: `server/crates/zorva-analyzer/Cargo.toml`
- Create: `server/crates/zorva-analyzer/src/main.rs`
- Create: `server/crates/zorva-analyzer/src/lib.rs`
- Create: `server/crates/zorva-analyzer/src/config.rs`
- Create: `server/crates/zorva-analyzer/src/identity.rs`
- Create: `server/crates/zorva-analyzer/src/enroll.rs`
- Modify: `server/Cargo.toml` (add the member and workspace dependencies)
- Modify: `server/deny.toml`, `server/supply-chain/config.toml` (license and vet entries)

**Interfaces:**
- CLI with `clap`: `zorva-analyzer enroll --config <path> --server <url> --code <code>`, `zorva-analyzer run --config <path>`, `zorva-analyzer images build --config <path> --name static --output <dir> --signing-key <path>`, `zorva-analyzer signatures update --config <path>`. Default config path: `/etc/zorva-analyzer/config.toml`.
- `Config` from TOML:
  - `[server]`: `url`, `ca_file: Option<PathBuf>`, `state_dir` (default `/var/lib/zorva-analyzer`).
  - `[sandbox]`: `backend` (`auto` default, `firecracker`), `cpus: Option<String>`, `max_parallel_runs: u32` (default 2), `vm_memory_mib: u32` (default 1024), `vm_vcpus: u32` (default 2), `run_time_limit_secs: u64` (default 180), `accept_smt_risk: bool` (default false), `firecracker_path: Option<PathBuf>`, `jailer_path: Option<PathBuf>`.
  - `[images]`: `dir` (default `<state_dir>/images`), `public_key_file: Option<PathBuf>` (default embedded release public key), `release_tag: Option<String>`.
  - `[signatures]`: `dir` (default `<state_dir>/signatures`), `image_path` (default `<state_dir>/signatures.img`), `update_hours: u64` (default 24), `yara_urls: Vec<String>`.
  - `[ai]` is accepted but ignored in phase 2.
- `Identity` files in `state_dir`: `age-identity.txt` (mode 0600), `client.key` (mode 0600), `client.crt`, `ca.pem`. `Identity::load` rejects a missing file or wrong mode.
- `enroll(config, server_override, code) -> Result<AnalyzerEnrollResponse>`:
  - makes the state directory with mode 0700.
  - generates an age X25519 identity and an Ed25519 TLS key pair with `ring`.
  - sends `AnalyzerEnrollRequest { code, name: hostname, public_key_b64, age_recipient }` to `POST <url>/api/v1/analysis/enroll` with no client certificate.
  - saves `client.key`, `client.crt`, `ca.pem` and `age-identity.txt` only after a successful response. It does not overwrite an existing identity.
  - writes no sample data and prints only the service ID and the public age recipient.

**Steps:**
- [ ] Write failing tests for config defaults, invalid values, file modes and the no-overwrite rule.
- [ ] Add a test enrolment server with the phase 1 route. Check that enrolment works once, a second enrol with the same code gives `401`, and the saved files have mode `0600` or `0700`.
- [ ] Implement the crate, config, identity and enrol command.
- [ ] Run `cargo nextest run --manifest-path server/Cargo.toml -p zorva-analyzer`. Expected: PASS.
- [ ] Run `just rust server`, `just license-boundary` and `just rust-security`. Expected: PASS.
- [ ] Commit with message `feat(analyzer): add analyzer crate, config and enrolment` and `Wiki changes: None`.

### Task 2: Guest image recipes, manifest signature and image store

**Files:**
- Create: `server/deploy/analyzer-images/Containerfile.kernel`
- Create: `server/deploy/analyzer-images/Containerfile.rootfs`
- Create: `server/deploy/analyzer-images/kernel-zorva.fragment`
- Create: `server/deploy/analyzer-images/build.sh`
- Create: `server/deploy/analyzer-images/README.md`
- Create: `server/crates/zorva-analyzer/src/images.rs`
- Create: `server/crates/zorva-analyzer/src/images/manifest.rs`
- Test: `server/crates/zorva-analyzer/tests/images.rs`

**Interfaces:**
- Image manifest JSON, schema version 1:
  `{ "schema_version": 1, "name": "static", "version": "<date>", "kernel": "vmlinux", "kernel_sha256": "<64 hex>", "rootfs": "static-rootfs.ext4", "rootfs_sha256": "<64 hex>", "guest_agent_sha256": "<64 hex>", "tools": { "<name>": "<version>" } }`
- A detached file `<manifest>.sig` holds a 64-byte raw Ed25519 signature over the exact manifest bytes. The signing key is an Ed25519 private key file. The repository holds only the release public key.
- `VerifiedImage { name, version, dir, kernel, rootfs, manifest_sha256 }`.
- `verify_image(dir, public_key) -> Result<VerifiedImage>`:
  - reads `static.manifest.json` and `static.manifest.json.sig`.
  - verifies the signature and rejects a missing file, extra path separator or wrong schema version.
  - calculates the SHA-256 of every listed file and compares it with the manifest. It rejects a different size or hash.
  - sets the verified files to mode `0400` in the image directory. It rejects a symlink.
- `ImageStore::load_verified(&self) -> Result<VerifiedImage>` verifies the local images. In release mode it downloads the release archive and manifest from the fixed release URL in configuration when the directory is empty.
- The image source comes only from the local `images.dir` setting or the fixed `images.release_tag` configuration. No server response, job field or manifest field can set an image URL or path.
- A download goes to a temporary directory outside `images/` over HTTPS. The service verifies the manifest signature and every SHA-256 in the manifest in the temporary directory before it moves files into `images/` or starts a VM. It rejects an untrusted redirect to another host.
- Recipes:
  - Kernel: Linux 6.18 LTS tarball with pinned version and SHA-256. Start from the Firecracker `microvm-kernel-ci-x86_64-6.18.config` file and `ftrace.config`, then add `kernel-zorva.fragment` (BTF, kprobes, uprobes, BPF events, vsock, virtio-vsock, overlay). Build `vmlinux`, run `strip --strip-debug`, make sure `.BTF` stays.
  - Rootfs: Fedora 45 with `dnf --installroot` and no weak dependencies. Record exact package versions and pinned release archives for tools that are not in Fedora 45 in `versions.lock.json`. Include `bash`, `coreutils`, `util-linux`, `e2fsprogs`, `file`, `unblob`, `7z`, `rpm`, `rpm2cpio`, `dpkg`, `msitools`, `clamav`, `yara-x`, `capa`, `FLOSS`, `osslsigncode`, `gnupg2`, `shellcheck`, `strace`, `bpftrace`, `python3`, `curl`, `ca-certificates` and `libmagic`. Install `zorva-analyzer-guest` at `/usr/libexec/zorva-analyzer-guest` and the init launcher at `/sbin/zorva-init`.
  - The rootfs is an ext4 image of about 430 MiB. A test checks that required paths exist in the image directory of a local build.
- `build.sh` runs in rootless podman with `fedora:45`. It writes the kernel, rootfs, manifest and the optional signature to the output directory. The release pipeline signs with the release key. A local developer can sign with a local key.
- The guest image is static in phase 2. Do not add dynamic tools, INetSim or a proxy in this phase.

**Steps:**
- [ ] Write failing tests for verify success, a changed manifest byte, a changed image byte, a wrong key, a symlink, a missing file and a download from an unconfigured URL.
- [ ] Implement the manifest types, signing helper for tests and `verify_image`.
- [ ] Write the recipes and `build.sh`. Add a build check that is ignored unless `ZORVA_TEST_IMAGE_BUILD=1`: it builds the static image and verifies it.
- [ ] Run `cargo nextest run --manifest-path server/Cargo.toml -p zorva-analyzer images`. Expected: PASS.
- [ ] Run `just rust server` and `just rust-security`.
- [ ] Commit with message `feat(analyzer): add signed guest image recipes and image verification` and `Wiki changes: None`.

### Task 3: Guest agent crate, init and vsock protocol

**Files:**
- Create: `server/crates/zorva-analyzer-guest/Cargo.toml`
- Create: `server/crates/zorva-analyzer-guest/src/lib.rs`
- Create: `server/crates/zorva-analyzer-guest/src/main.rs`
- Create: `server/crates/zorva-analyzer-guest/src/protocol.rs`
- Create: `server/crates/zorva-analyzer-guest/src/init.rs`
- Create: `server/crates/zorva-analyzer-guest/src/client.rs`
- Modify: `server/Cargo.toml`, `server/deploy/analyzer-images/Containerfile.rootfs` (build and install the static binary)
- Test: `server/crates/zorva-analyzer-guest/src/protocol.rs`, `server/crates/zorva-analyzer-guest/src/init.rs`

**Interfaces:**
- The crate is a library and a binary. The host analyzer depends on the library for the protocol types. The binary is static x86_64 musl and has two modes:
  - `zorva-analyzer-guest --init`: PID 1. Mounts `/proc`, `/sys`, `/dev`, `/dev/pts`. Makes `/dev/fd`, `/dev/stdin`, `/dev/stdout`, `/dev/stderr`. Mounts `/run` and `/tmp` as tmpfs. Makes an ext4 file system on the scratch disk (`/dev/vdd`) and mounts it at `/work`. Mounts `/dev/vdc` at `/signatures` read-only. Runs the agent.
  - `zorva-analyzer-guest --agent`: connects to vsock CID 2, port 5000.
- Disk layout: `/dev/vda` is the read-only rootfs, `/dev/vdb` is the read-only raw sample disk, `/dev/vdc` is the read-only signatures disk, `/dev/vdd` is the writable scratch disk.
- Run request:
  `RunRequest { job_id, sample_size, sample_device, signatures_device: Option<String>, scratch_dir, interpreter: Option<String>, file_type: Option<String>, unpack_max_depth: u32, unpack_max_bytes: u64, unpack_max_files: u32, tool_timeout_secs: u64 }`.
- Messages are newline-delimited JSON, maximum 16 MiB for one line:
  - host to guest: `Hello`, `Run { request }`, `Shutdown`.
  - guest to host: `Ready { version }`, `Progress { stage }`, `Result { result: StaticRunResult }`, `Error { message }`.
- The agent copies exactly `sample_size` bytes from the sample block device to `/work/sample` with mode `0644`. It never runs the sample in phase 2.
- If the guest has a bad device, a mount error or a protocol error, it sends `Error` and exits non-zero. The host treats this as a guest failure.
- The guest agent has no network setup. It uses no network tools.

**Steps:**
- [ ] Write failing tests for JSON round trips, line size limit, a wrong message for the current state and init mount ordering with a fake file system abstraction.
- [ ] Implement the protocol, init steps and agent connection. Use `tokio-vsock` for the guest socket.
- [ ] Build the static musl binary and add it to the rootfs recipe.
- [ ] Run `cargo nextest run --manifest-path server/Cargo.toml -p zorva-analyzer-guest`. Expected: PASS. Run `just rust server` and `just rust-security`.
- [ ] Commit with message `feat(analyzer): add guest agent init and vsock protocol` and `Wiki changes: None`.

### Task 4: Static tool adapters and result normalization

**Files:**
- Create: `server/crates/zorva-analyzer-guest/src/tools/mod.rs`
- Create: `server/crates/zorva-analyzer-guest/src/tools/filetype.rs`
- Create: `server/crates/zorva-analyzer-guest/src/tools/unpack.rs`
- Create: `server/crates/zorva-analyzer-guest/src/tools/scanners.rs`
- Create: `server/crates/zorva-analyzer-guest/src/tools/signatures.rs`
- Create: `server/crates/zorva-analyzer-guest/src/tools/scripts.rs`
- Modify: `server/crates/zorva-analyzer-guest/src/protocol.rs`
- Test: fixtures under `server/crates/zorva-analyzer-guest/tests/fixtures/`

**Interfaces:**
- `StaticRunResult` (serializable, shared with the host):
  - `file_type: Option<FileTypeResult>` from `file --mime-type` and `goblin` (`elf`, `pe`, `other`).
  - `unpacked: Vec<UnpackedFile>` with path, size, sha256, parent depth, `unpacker`.
  - `yara_hits: Vec<YaraHit>` (`rule`, `tags`, `severity_hint` from tags, `namespace`).
  - `clamav_hits: Vec<String>` (signature names).
  - `capa: Option<CapaResult>`, `floss: Option<FlossResult>` with strings capped at 200 characters.
  - `signatures: Vec<SignatureCheck>` with kind (`rpm`, `authenticode`, `detached_gpg`), `valid`, `signer`, `trusted_key`.
  - `shellcheck: Vec<ShellCheckFinding>`, `script_findings: Vec<ScriptFinding>`.
  - `limits: Vec<LimitHit>` (`max_depth`, `max_bytes`, `max_files`, `tool_timeout`).
  - `tool_errors: Vec<ToolError>` with tool name and message.
- Tool commands run in the guest with a fixed `PATH` and no host path. Each command has `tool_timeout_secs`. A timeout kills the process group and records `tool_timeout`.
- Unpack runs `unblob` first, then `7z`, `rpm2cpio`, `dpkg-deb` and `msitools` by file type. Recursion stops at depth 5, at `unpack_max_bytes` and at `unpack_max_files`. Each extracted file is hashed in the guest. The unpacker does not follow symlinks that leave `/work`.
- YARA-X runs with the rule files on `/signatures/yara`. ClamAV runs `clamscan -r --no-summary` with the database on `/signatures/clamav`. capa and FLOSS run only on ELF and PE files.
- Signature checks: `rpm -K` for RPM, `osslsigncode verify` for PE and MSI, `gpgv` for detached `.sig` and `.asc` files. A valid signature with a key in `/signatures/trusted-keys` sets `trusted_key: true`.
- Script checks: ShellCheck JSON output and the Zorva static script rules (download and start from a different host, decode-and-execute, service creation, credential file read).
- Output parsing is pure and tested against fixture output files. Tool invocation is abstracted by a `ToolRunner` trait so unit tests do not need the tools installed.
- The guest agent sends the result as one `Result` message. It truncates long strings and caps total result size at 16 MiB. If the cap is hit, it sends a result with `limits` entry `result_size` and drops the largest optional sections first.

**Steps:**
- [ ] Write failing parser tests for goblin ELF and PE detection, `file --mime-type`, YARA JSON, ClamAV text, ShellCheck JSON, rpm, osslsigncode, capa and FLOSS output fixtures.
- [ ] Write failing unpack tests with a fake runner for depth, byte and file limits and a path escape attempt.
- [ ] Implement adapters and normalization. Record every tool error without a panic.
- [ ] Run `cargo nextest run --manifest-path server/Cargo.toml -p zorva-analyzer-guest`. Expected: PASS.
- [ ] Run `just rust server`.
- [ ] Commit with message `feat(analyzer): add static tool adapters to the guest agent` and `Wiki changes: None`.

### Task 5: SandboxBackend trait and Firecracker backend under jailer

**Files:**
- Create: `server/crates/zorva-analyzer/src/sandbox/mod.rs`
- Create: `server/crates/zorva-analyzer/src/sandbox/firecracker.rs`
- Create: `server/crates/zorva-analyzer/src/sandbox/jailer.rs`
- Create: `server/crates/zorva-analyzer/src/sandbox/host.rs`
- Test: `server/crates/zorva-analyzer/tests/firecracker_config.rs`

**Interfaces:**
- `#[async_trait] pub trait SandboxBackend: Send + Sync` with:
  - `async fn prepare(&self, image: &VerifiedImage) -> Result<PreparedImage>`.
  - `async fn start(&self, spec: RunSpec) -> Result<RunHandle>`.
  - `async fn wait(&mut self, handle: &RunHandle, limit: Duration) -> Result<RunOutcome>`.
  - `async fn destroy(&mut self, handle: RunHandle).await`.
- `RunSpec { run_id: Uuid, image: PreparedImage, sample_disk: PathBuf, sample_size: u64, signatures_disk: Option<PathBuf>, vcpus: u32, memory_mib: u32, cpu_set: Option<String>, network_profile: NetworkProfile, run_time_limit_secs: u64, vsock_port: u16 }`. In phase 2, `start` rejects a profile that is not `None` with `SandboxError::UnsupportedProfile`.
- `RunHandle` owns the run directory, child PID and vsock path. `destroy` kills the process group, waits for it, removes the cgroup, the chroot directory, the scratch disk, the vsock files and the run directory. Call `destroy` in every exit path, including a timeout and a lost lease.
- `wait` enforces the time limit. It sends `SIGKILL` to the process group on timeout and returns `RunOutcome::TimedOut`.
- Firecracker discovery: `host::detect_backend` looks for a Firecracker binary from config or `PATH`, checks `--version`, and checks that `/dev/kvm` opens for read and write. With `backend = "auto"`, phase 2 uses Firecracker when both checks pass. If Firecracker or KVM is missing, the service starts and reports an error status. It does not start jobs. QEMU selection comes in phase 7.
- `host::host_state` reads `/sys/devices/system/cpu/vulnerabilities/*` and reports lines with `vulnerable` or `SMT`. It reports `cpu_set` from config and `cpu_set_isolated` from the cgroup v2 cpuset partition. It reports `smt_exposure: Vec<String>`. Phase 3 uses these fields for the dynamic-run gate. Phase 2 reports them in status (RFC-0010-R20).
- Jailer:
  - one unprivileged UID and GID for each concurrent run slot, not root.
  - a per-run chroot under the state directory with mode `0700`.
  - read-only rootfs, sample and signatures files inside the chroot. Make hard links when possible. Do not make them writable.
  - Firecracker seccomp filters stay enabled. Use cgroup v2 with the jailer `--cgroup-version 2`.
  - start Firecracker with a config file. The config has `boot-source`, `machine-config`, `drives` (rootfs read-only, sample read-only, signatures read-only, scratch writable), `vsock` and `logger`. It has no `network-interfaces` entry for profile `none`.
  - the kernel command line uses `init=/sbin/zorva-init`, `console=ttyS0`, `reboot=k` and `panic=1`.
  - serial output goes to a per-run log file with size limit. It is never part of the report.
- The Firecracker config generator is a pure function and unit-tested: read-only flags, no network interfaces for `none`, vsock CID and path, memory and vCPU values, scratch drive path and no host shared directory.

**Steps:**
- [ ] Write failing tests for the generated Firecracker config, profile rejection, timeout parsing, `host_state` parsing with fake sysfs files and destroy cleanup with a fake child process.
- [ ] Write an ignored KVM test `firecracker_boots_static_image`: it starts the configured image with a fixture sample disk, receives `Ready` on vsock, destroys the VM and makes sure the run directory and process are gone.
- [ ] Implement the trait, Firecracker backend, jailer wrapper and host state detection.
- [ ] Run `cargo nextest run --manifest-path server/Cargo.toml -p zorva-analyzer sandbox`. Expected: PASS. Run the ignored test on a host with `/dev/kvm`, Firecracker and jailer.
- [ ] Run `just rust server`.
- [ ] Commit with message `feat(analyzer): add Firecracker backend under jailer` and `Wiki changes: None`.

### Task 6: Fetch, decrypt, integrity check and sample deletion

**Files:**
- Create: `server/crates/zorva-analyzer/src/fetch.rs`
- Modify: `server/crates/zorva-server/src/deep_scan/jobs.rs`
- Modify: `server/crates/zorva-server/src/deep_scan/store.rs`, `store/memory.rs`, `store/postgres.rs`
- Modify: `server/crates/zorva-server/src/lib.rs`, `server/crates/zorva-server/src/api_schema.rs`
- Modify: `server/crates/zorva-server/openapi.json` (regenerate)
- Test: `server/crates/zorva-analyzer/tests/fetch.rs`, `server/crates/zorva-server/src/deep_scan/jobs.rs`

**Interfaces:**
- New server route: `POST /api/v1/analysis/jobs/{id}/reject-sample` with `RejectSampleRequest { reason: String }` (maximum 512 characters). It requires an analyzer identity and a valid lease. A wrong service or expired lease gives `409`.
- The handler calls `reject_job(store, job_id, service_id, reason, now)`:
  - sets the job to `failed` immediately, with no retry.
  - stores an `unknown` report with summary `Sample rejected: <reason>` and details `{ "reject_reason": <reason> }`.
  - sets the sample `upload_state` to `deleted`.
  - returns a presigned DELETE request for `samples/<sha256>.age` with `PRESIGN_TTL_SECS`.
- `fetch_and_prepare(api, identity, job, run_dir, max_upload_bytes) -> Result<PreparedSample, FetchError>`:
  - calls `sample-url` for the job and GETs the object with the returned headers.
  - enforces `encrypted_size` and `max_upload_bytes` while it reads.
  - decrypts the age stream to `<run_dir>/sample.raw` with mode `0600`. The run directory is mode `0700`.
  - calculates the SHA-256 of plaintext and counts plaintext bytes while it writes.
  - returns `FetchError::IntegrityMismatch { expected_hash, actual_hash, expected_size, actual_size }` when size or hash differs.
  - returns `FetchError::Transport` and `FetchError::Decrypt` for other failures. The worker maps transport and decrypt errors to `/fail` (up to 3 attempts) and integrity errors to `reject-sample`.
  - removes encrypted temporary data after decrypt. It keeps `sample.raw` only for the VM attach step.
- After `reject-sample` returns a presigned DELETE, the analyzer sends the DELETE request. It logs a warning if the store does not delete. It removes the run directory in all cases.
- Tests on the server check that a reject with a valid lease returns a DELETE URL, the job is failed with an `unknown` report, and the sample state is `deleted`. Tests also check `409` for an expired lease and for another service.
- Analyzer tests use a local HTTP test server with test encrypted data. They check a good decrypt, a wrong hash, a wrong size, a too-large object, an expired URL error and that no plaintext remains after cleanup. An ignored Garage test checks that the DELETE request removes the object.

**Steps:**
- [ ] Write failing server tests for `reject-sample`.
- [ ] Write failing analyzer tests for fetch, decrypt, size and hash checks, cap enforcement and cleanup.
- [ ] Implement the server store methods and route. Regenerate `openapi.json` with `update_openapi_snapshot`. Add the route to the router and the OpenAPI path list.
- [ ] Implement fetch using `age` and stream the plaintext to the raw image. Do not load the full sample into memory.
- [ ] Run `cargo nextest run --manifest-path server/Cargo.toml -p zorva-server deep_scan` and `-p zorva-analyzer fetch`. Expected: PASS.
- [ ] Run `just rust server`.
- [ ] Commit with message `feat(analyzer): fetch, decrypt and verify samples and add reject-sample route` and list the RFC route change under `Wiki changes`.

### Task 7: Verdict rules and report schema

**Files:**
- Modify: `client/crates/zorva-core/src/deep_scan.rs` (add shared report detail types)
- Create: `server/crates/zorva-analyzer/src/verdict.rs`
- Create: `server/crates/zorva-analyzer/src/report.rs`
- Test: `server/crates/zorva-analyzer/tests/verdict.rs`

**Interfaces:**
- Shared `StaticReport` in `zorva-core::deep_scan` (serde, camel or snake? use snake_case):
  - `file_type`, `unpacked`, `yara`, `clamav`, `capa`, `floss`, `signatures`, `shellcheck`, `script_findings`, `limits`, `tool_errors`.
  - `max_string_chars: 200` is applied before serialization.
  - Keep `AnalysisReport.details` as the JSON object of this type.
- `score_static(result: &StaticRunResult, trusted_signature_keys: &[String]) -> VerdictTrace`:
  - Highest result wins in this order:
    1. `malicious`: a ClamAV hit, a YARA rule with tag `malicious`, a script finding with severity `malicious`.
    2. `suspicious`: a YARA rule with tag `suspicious`, a packed ELF, a script finding with severity `suspicious`, a garbage collector or packing pattern.
    3. `clean`: the static run finished and no rule matched. A valid signature from a trusted key keeps `clean` when no malicious rule matched and records the signature in the report.
    4. `unknown`: a failed run, no analysis for the file type, or a guest error with no usable result.
  - `VerdictTrace { verdict, reasons: Vec<RuleReason>, rule_verdict: Verdict, trusted_signature: Option<String> }`. A reason has a stable `rule_id` and a short `message`.
  - The rule IDs are stable strings: `yara.<namespace>.<rule>`, `clamav.<signature>`, `script.download_execute`, `script.service_create`, `script.credential_read`, `elf.packed`, `signature.trusted`, `signature.invalid`, `run.unsupported_type`, `run.failed`.
- `build_report(trace, result, duration, host_notes) -> AnalysisReport`:
  - `verdict = trace.verdict`, `rule_verdict = trace.verdict`, `ai_verdict = None`.
  - `summary` is a short human-readable sentence that names the verdict and the first reason, for example `Malicious: ClamAV detection EICAR-Test-File`.
  - `details` is `serde_json::to_value(&StaticReport { ... })` with the rule trace.
  - It never includes sample bytes. Strings are truncated to 200 characters.
- Supported static file types: ELF, PE, MSI, archive formats, RPM, DEB, scripts (shell, Python, Perl), AppImage. A file that `file` and the magic rules cannot identify gets `unknown` with reason `run.unsupported_type`.

**Steps:**
- [ ] Write failing tests for each verdict, the precedence order, trusted signature with and without a malicious hit, unsupported type, guest error, string truncation and stable rule IDs.
- [ ] Add the shared report types to `zorva-core::deep_scan` and update the `zorva-core` tests.
- [ ] Implement the scoring and report builder. Do not call the AI step.
- [ ] Run `cargo nextest run --manifest-path server/Cargo.toml -p zorva-analyzer verdict` and `--manifest-path client/Cargo.toml -p zorva-core deep_scan`. Expected: PASS.
- [ ] Run `just rust server` and `just rust client`.
- [ ] Commit with message `feat(analyzer): add static verdict rules and report schema` and `Wiki changes: None`.

### Task 8: Signatures disk and static pipeline

**Files:**
- Create: `server/crates/zorva-analyzer/src/signatures.rs`
- Create: `server/crates/zorva-analyzer/src/pipeline/mod.rs`
- Create: `server/crates/zorva-analyzer/src/pipeline/static_run.rs`
- Create: `server/crates/zorva-analyzer/src/artifacts.rs`
- Test: `server/crates/zorva-analyzer/tests/pipeline.rs`

**Interfaces:**
- `Signatures`:
  - `sync_signatures(config)`: runs `freshclam` into `<signatures>/clamav` and downloads configured `yara_urls` with size and SHA-256 checks when the source gives a hash. It writes to a temporary directory and replaces the old files only after success. A failed update keeps the last good files and logs the error.
  - `build_signatures_image(config)`: runs `mkfs.ext4 -q -F -d <dir> <image> <size>` into a temporary image and renames it. The image is mode `0400`, owned by root. A minimum free space margin is included.
  - `load_signatures_image(config)`: builds the image when it is missing or older than `update_hours`, then returns its path.
  - Unit tests use a fake `freshclam` script in `PATH` and a local file URL. A test checks that a failed update does not replace the last good image.
- `StaticPipeline::run(job, lease)`:
  1. Make a run directory `<state_dir>/runs/<job_id>` with mode `0700`.
  2. Verify the `static` image signature and hashes.
  3. Call `fetch_and_prepare` (Task 6). Integrity mismatch goes to `reject-sample`.
  4. Make sure a signatures image exists. If it is missing, run with an empty signatures directory and record `signatures.missing` in the report.
  5. Build a `RunSpec` with `network_profile = None`, the sample raw disk, signatures disk, config values and `run_time_limit_secs`.
  6. Start the backend, connect the vsock listener, send `Run`, read `Progress` and wait for `Result` with the time limit.
  7. Extend the lease every `LEASE_SECS / 3` while the VM runs. On `409`, destroy the VM and stop.
  8. Always call `destroy` and remove the run directory and scratch disk after the VM ends.
  9. Apply `score_static` and build the report.
  10. Upload artifacts with `artifact-urls`: `static-result.json` and `report.json`, age-encrypted to the analyzer's age recipient. Use keys `artifacts/<job_id>/static-result.json.age` and `artifacts/<job_id>/report.json.age`. Do not upload extracted sample content in phase 2.
  11. Send `POST /api/v1/analysis/jobs/{id}/report`.
  12. On a guest, VM or tool failure that prevents a result, call `/fail` with the reason. The server retries up to 2 times and then sets `unknown`.
- Artifacts are limited to 1 MiB each in phase 2. Artifact upload failure fails the report step with a clear reason. It does not panic.
- Pipeline tests use a fake `SandboxBackend` that returns a `StaticRunResult` from a fixture. They check lease extension, timeout cleanup, lost-lease cleanup, report body, artifact encryption and that the sample path is never passed to a host tool.

**Steps:**
- [ ] Write failing tests for signatures update success, update failure and image rebuild.
- [ ] Write failing pipeline tests with the fake backend for success, timeout, guest error, lost lease and cleanup.
- [ ] Implement the signatures manager, artifacts encryption and static pipeline.
- [ ] Run `cargo nextest run --manifest-path server/Cargo.toml -p zorva-analyzer pipeline` and `signatures`. Expected: PASS.
- [ ] Run `just rust server`.
- [ ] Commit with message `feat(analyzer): add signatures disk and static analysis pipeline` and `Wiki changes: None`.

### Task 9: Queue worker, status, KVM end-to-end test, CI and documentation

**Files:**
- Create: `server/crates/zorva-analyzer/src/client.rs`
- Create: `server/crates/zorva-analyzer/src/worker.rs`
- Create: `server/crates/zorva-analyzer/src/run_cmd.rs`
- Create: `server/crates/zorva-analyzer/tests/kvm_static.rs`
- Create: `server/crates/zorva-analyzer/tests/fixtures/clean/clean.c`
- Create: `server/deploy/systemd/zorva-analyzer.service`
- Create: `web/src/content/docs/admin/deep-scan-analyzer.md`
- Modify: `web/src/content/docs/admin/deep-scan.md` (link the analyzer page)
- Modify: `.github/workflows/ci.yml` (add the KVM test job when the runner has `/dev/kvm`)
- Modify: wiki pages after push (see below)

**Interfaces:**
- `ApiClient` with mTLS using `client.crt`, `client.key` and `ca.pem`:
  - `enroll`, `lease`, `extend`, `sample_url`, `artifact_urls`, `report`, `fail`, `reject_sample`, `status`.
  - Base URL from config. It never sends sample bytes. Request timeouts are 30 seconds, except the lease long poll, which accepts the server's 25-second wait.
- `Worker`:
  - starts with capacity `max_parallel_runs`. It reports status at start and every 30 seconds. Status includes `backend`, `backend_version`, `cpu_set`, `cpu_set_isolated`, `smt_exposure`, `dynamic_runs_enabled: false` (phase 2), `capacity` and `running`.
  - long-polls `lease` while it has free capacity. On a job, it spawns a task with the static pipeline. It does not lease more than `capacity` jobs at once.
  - on a `409` from extend or report, it logs the lease loss, destroys the VM and cleans the run directory.
  - on `SIGTERM` or `SIGINT`, it stops leasing, destroys running VMs, removes plaintext run directories and exits. It sends `/fail` with reason `service shutdown` for an interrupted job when the lease is still valid.
- KVM end-to-end test `static_analysis_verdicts_on_kvm` (ignored unless `ZORVA_TEST_KVM=1`):
  - requires a built and verified static image, Firecracker, jailer and `/dev/kvm`.
  - uses a test HTTP server that serves phase 1 API routes with a memory store and a test age identity.
  - submits the EICAR test string, assembled from parts in the test source (the repository stores no malware), and a clean ELF compiled from `tests/fixtures/clean/clean.c`. The test builds the ELF when `cc` is available.
  - runs the worker for both jobs. It asserts EICAR gets `malicious` and the clean ELF gets `clean`. It checks that each run directory is removed and that no `firecracker` or `jailer` process remains.
  - checks the Firecracker config generated for each run has no network device and read-only rootfs, sample and signatures disks.
  - with a mock backend that records host commands, checks that no host command reads the sample path. The only host writes are the fetch raw disk and hash calculation.
- Additional tests: `worker_shutdown_destroys_vms`, `worker_does_not_lease_over_capacity`, `status_reports_backend_and_side_channels`.
- `zorva-analyzer.service` runs `/usr/local/bin/zorva-analyzer run --config /etc/zorva-analyzer/config.toml` as root with `ProtectSystem=strict`, `PrivateTmp=true`, `RuntimeDirectory=zorva-analyzer`, and read-write paths for the state directory and jailer base. It needs root for jailer and cgroups.
- Documentation page `deep-scan-analyzer.md` covers: host requirements (Linux x86_64, KVM, Firecracker and jailer version), package install, `config.toml` fields, enrolment, guest image build and verification, signatures update, systemd unit, status fields, static-only limits in phase 2, and the fact that the analyzer host must protect its age key and plaintext run directory. Write in ASD-STE100.

**Steps:**
- [ ] Write failing worker tests with a mock `ApiClient`: capacity, status interval, extend schedule, lost lease, shutdown cleanup and report failures.
- [ ] Implement the API client, worker and service unit.
- [ ] Write the KVM test and run it on a host with `/dev/kvm`, Firecracker and jailer. Expected: PASS for EICAR and the clean ELF. Run it also with a tampered image and expect refusal.
- [ ] Update the web documentation. Run `just docs`.
- [ ] Run `just rust server`, `just rust client` and `just license-boundary`.
- [ ] Commit with message `feat(analyzer): add queue worker, status, KVM tests and analyzer documentation`. Include `Wiki changes` with: update RFC-0010 section 6.5 with the `reject-sample` route, update RFC-0010 section 15.1 with phase 2 status after merge, and mark phase 2 implemented in `Plan-Deep-Scan`. Do not set RFC-0010 to `implemented`, because phases 3 to 8 are not done.

After the push to `main`, apply the listed `Wiki changes`.
