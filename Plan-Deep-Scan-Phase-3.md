# Deep Scan Phase 3 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task by task. Each task is one commit. Steps use checkbox (`- [ ]`) syntax for tracking.

**Tracking:** epic [#107](https://github.com/OpenHATOS/zorva/issues/107), phase 3 [#110](https://github.com/OpenHATOS/zorva/issues/110). Phase 2 is in [pull request #125](https://github.com/OpenHATOS/zorva/pull/125). The work of phase 3 starts on a branch that contains phase 2.

**Goal:** `zorva-analyzer` starts Linux samples in a disposable VM, records their behavior and their network traffic, and uses the result in the verdict.

**Architecture:** A second guest image, `dynamic`, runs the same guest agent with a different init mode. The agent puts a writable overlay on the read-only root file system, starts the sample as an unprivileged user, traces it, and reports each changed file. On the host, a helper process makes one network namespace for each run. The namespace has one tap device and no route out. The helper records all packets and answers the guest with simulated services or with a recording proxy. The static run stays as it is. The pipeline adds the dynamic run after it.

**Tech Stack:** Rust 2024, tokio, `rustix` (namespaces, packet socket, UID change), `rustls`, `rcgen` (new), `reqwest`, `ip` from iproute2, `unshare` from util-linux, Firecracker and `jailer --netns`. In the guest: `bpftrace`, `strace`, `sudo`, `rpm`, `dpkg`.

**Spec:** [RFC-0010](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs) sections 6.8 to 6.10, [ADR-0007](ADR-0007-Use-Firecracker-with-a-QEMU-Fallback-for-Analysis-VMs), [Research: deep scan spikes](Research-Deep-Scan-Spikes).

## Decisions that change the RFC

| RFC-0010 text | Decision | Reason |
|---|---|---|
| INetSim answers the guest in the `simulated` profile. | The helper process of `zorva-analyzer` answers DNS, HTTP, HTTPS and SMTP. | The administrator installs one program less. A test needs no root account. |
| A tap device on an isolated bridge. | A tap device in a network namespace for each run. A local route accepts each destination address. | Two runs cannot see each other. No firewall rule is necessary. A direct connection to an address also gets an answer. |
| The service deletes the CA private key when the run ends. | The key is only in the memory of the helper process and is never in a file. | The end of the process deletes the key. |
| The disk scan uses the change time. | The scan reads the upper directory of the overlay and then uses the change time. | The upper directory has only new and changed files, so the scan is fast and complete. |

## Global constraints

- All constraints of the [phase 2 plan](Plan-Deep-Scan-Phase-2) stay in effect: licenses, `unsafe_code = "forbid"`, clippy pedantic, no sample bytes on the host outside a raw disk image, signed images.
- `simulated` has no path to a real network (R15). The helper stays in the namespace of the run and has no privileges.
- `proxied` permits only `GET`, `HEAD` and `CONNECT` (R16). The proxy does not connect to loopback, private, link-local, multicast or other special addresses. It checks the address that it connects to, not only the name.
- Limits of `proxied`: 200 requests, 512 MiB for each body and 1 GiB for all bodies.
- Limits of the packet capture: 64 MiB for each run. Limits of the changed files: 20 000 entries and 64 MiB of result data. A limit adds an entry to `limits` and prevents `clean`.
- The guest can lie. The host treats each guest message as untrusted, and limits its size.
- Dynamic runs do not start when the host has an SMT exposure and the CPU set is not isolated, unless `accept_smt_risk` is true (R21). Static runs continue.
- The time limit of the dynamic run is `run_time_limit_secs` (R22).
- Checks for each task: `just rust server`, `just rust client`, `just license-boundary` and `just docs`. Also `just rust-security server` when a dependency changes.

## Review focus

1. **A sample that destroys its tracer.** The sample can get root in the guest with `sudo`. If the tracer stops before the sample, the verdict must not be `clean`.
2. **A name that resolves to a private address, or changes its address between the check and the connection.** The proxy must refuse the connection.
3. **A sample that never stops, and one that starts a daemon.** The run ends at its limit with a complete result, and the persistence of the daemon is in the report.
4. **A package that installs a service.** A unit file from the package payload is not a persistence finding. A cron file that a package script makes is a finding.
5. **A host without isolation.** An ELF file gets `unknown` with a clear reason, not `clean`, and the static result is still in the report.

---

### Task 1: Result types and protocol

**Files:** create `server/crates/zorva-analyzer-guest/src/dynamic/results.rs`. Modify `protocol.rs`, `client.rs` (same crate), `client/crates/zorva-core/src/deep_scan.rs`.

**Interfaces:**
- `DynamicRunResult { processes: Vec<ProcessEvent>, files: Vec<ChangedFile>, connections: Vec<Connection>, persistence: Vec<Persistence>, tracer: Tracer, exit: SampleExit, limits: Vec<LimitHit>, tool_errors: Vec<ToolError> }`
- `ProcessEvent { pid, parent_pid, uid, argv: Vec<String> }`, `ChangedFile { path, size, sha256, executable: bool, high_entropy: bool, from_package: bool }`, `Connection { pid, address: IpAddr, port }`
- `Persistence { kind: PersistenceKind, path }` with `Cron`, `SystemdUnit`, `Autostart`, `SshKey`, `ShellProfile`, `Preload`
- `Tracer`: `Bpftrace`, `Strace`, `None`. `SampleExit`: `Code(i32)`, `Signal(i32)`, `TimeLimit`, `NotStarted(String)`
- `HostMessage::RunDynamic { request: DynamicRequest }`, `GuestMessage::DynamicResult { result }`
- `DynamicRequest { job_id, sample_size, sample_device, interpreter, kind: SampleKind, time_limit_secs, network: Option<GuestNetwork> }`, `GuestNetwork { profile, address, gateway, prefix, ca_certificate_pem, proxy_url: Option<String> }`
- `SampleKind`: `Elf`, `Script`, `Rpm`, `Deb`, `AppImage`, with `SampleKind::detect(&StaticRunResult) -> Option<SampleKind>`
- `zorva_core::deep_scan::DynamicReport`, and `StaticReport::dynamic: Option<DynamicReport>` with a serde default

- [ ] Write failing tests: messages round-trip, `limit_size` keeps persistence and connections, `detect` for each kind and `None` for a PDF, an old report without `dynamic` still parses.
- [ ] Implement. Run `cargo nextest run -p zorva-analyzer-guest`. Expected: PASS.
- [ ] Commit `feat(analyzer): add dynamic run types and protocol`.

### Task 2: CPU set and side-channel gate

**Files:** modify `sandbox/host.rs`, `run_cmd.rs`, `worker.rs`.

**Interfaces:**
- `isolate_cpu_set(config: &SandboxConfig, paths: &HostPaths) -> Result<(), SandboxError>` writes `cpuset.cpus`, `cpuset.cpus.exclusive` and `cpuset.cpus.partition=isolated` to the parent control group.
- `dynamic_gate(config: &SandboxConfig, state: &HostState) -> Result<(), String>`. The error text is `Dynamic runs stopped: isolate the VM CPU set or accept the risk`.
- The service status has `dynamic_runs: bool`.

- [ ] Write failing tests with a temporary directory for the kernel files: the four combinations of exposure and isolation, `accept_smt_risk`, a set without its sibling thread, an `invalid` partition.
- [ ] Implement. The pipeline calls `host_state` and the gate before each dynamic run.
- [ ] Commit `feat(analyzer): add CPU isolation gate for dynamic runs`.

### Task 3: Dynamic guest agent

**Files:** create `dynamic/{mod,overlay,launch,trace,scan,persistence}.rs` in the guest crate. Modify `init.rs`, `main.rs` (`--init-dynamic`).

**Interfaces:**
- `overlay::steps() -> Vec<InitStep>`: scratch on `/dev/vdc`, overlay with `lowerdir=/`, then a change of the root directory.
- `launch::command(kind, sample, interpreter) -> SampleCommand`: ELF directly, script with its interpreter, `rpm -i --nodeps`, `dpkg -i --force-depends`, AppImage with `--appimage-extract-and-run`. User `sample`, home directory `/home/sample`.
- `trace::parse_bpftrace(&str)` and `trace::parse_strace(&str)`, both to `(Vec<ProcessEvent>, Vec<Connection>)`
- `scan::changed_files(upper: &Path, since: SystemTime, limits) -> ScanResult`
- `persistence::classify(path: &Path) -> Option<PersistenceKind>`

- [ ] Write failing tests: trace parsers with recorded output, `classify` for each kind and for `/etc/hosts` (`None`), a scan that finds a file with an old modification time and no unchanged file, a payload file has `from_package`, a tracer that stops first gives `Tracer::None` and a tool error.
- [ ] Implement. After the time limit the agent kills all processes of the user and then scans.
- [ ] Commit `feat(analyzer): add dynamic guest agent`.

### Task 4: Dynamic image

**Files:** create `server/deploy/analyzer-images/Containerfile.dynamic`. Modify `build.sh` (`--name static|dynamic|all`), `images.rs`, `images/manifest.rs`, `main.rs`, `config.rs`.

**Interfaces:** `ImageName { Static, Dynamic }`, `ImageStore::load_verified(name: ImageName)`. The manifest of an image must have the requested name, so that a signed static image cannot replace the dynamic image.

- [ ] Write failing tests: load two images from one directory, refuse a manifest with the other name, report a missing dynamic image as not available.
- [ ] Implement, build both images, and start the dynamic image once by hand.
- [ ] Commit `feat(analyzer): add dynamic guest image`.

### Task 5: Network namespace, capture and VM device

**Files:** create `server/crates/zorva-analyzer/src/network/{mod,helper,capture}.rs`. Modify `sandbox/{mod,firecracker,jailer}.rs`, `main.rs` (hidden command `network-helper`).

**Interfaces:**
- `RunNetwork::start(profile, run_dir, uid) -> Result<RunNetwork, NetworkError>` starts `unshare --net` with the helper and waits for its `ready` line. It has `namespace: PathBuf` (`/proc/<pid>/fd/<n>`), `guest: GuestNetwork` and `finish() -> NetworkRecord`. A drop stops the helper.
- `RunSpec::network: Option<NetworkAttachment { namespace, tap }>` replaces the check that refuses profiles. `RunSpec::signatures_disk` becomes an `Option`.
- `NetworkRecord { dns: Vec<String>, requests: Vec<HttpRecord>, connections: Vec<..>, capture: PathBuf, limits }`
- `capture::PcapWriter::new(path, max_bytes)`

- [ ] Write failing tests: no `network-interfaces` entry for `none`, one entry and `--netns` for the other profiles, a valid pcap file header and size limit. In a user namespace (`unshare -Urn`): the helper has no route out, and it runs without privileges.
- [ ] Implement. The helper makes the tap device, opens its sockets, and then removes its privileges.
- [ ] Commit `feat(analyzer): add isolated run network with packet capture`.

### Task 6: Simulated services

**Files:** create `network/simulated.rs`, `network/ca.rs`.

**Interfaces:** `RunCa::new() -> Result<RunCa, NetworkError>` with `certificate_pem()` and `server_config(host) -> Arc<rustls::ServerConfig>`. `simulated::serve(sockets, ca, record)`.

- [ ] Write failing tests with a real client in the namespace: each name resolves to the gateway, HTTP and HTTPS to any host or address give `200`, SMTP accepts a message, and each request is in the record.
- [ ] Implement. Commit `feat(analyzer): add simulated network services`.

### Task 7: Recording proxy

**Files:** create `network/proxy.rs`, `network/address.rs`.

**Interfaces:** `address::is_public(IpAddr) -> bool`. `proxy::serve(listener, ca, limits, record, bodies: &Path)`. `HttpRecord { method, url, status, size, sha256: Option<Sha256Hex> }`.

- [ ] Write failing tests with a local origin server (a test-only setting permits its address): URL and hash of an HTTP and an HTTPS body, redirects give two records, `POST` gives `405`, a body above the limit stops, private and mapped IPv6 addresses are refused, a name with one public and one private address is refused, a client that pins its certificate leaves the host name in the record.
- [ ] Implement. The helper returns to the namespace of the host after it opens its listener, and removes its privileges before it reads guest data.
- [ ] Commit `feat(analyzer): add recording proxy`.

### Task 8: Verdict rules and pipeline

**Files:** create `pipeline/dynamic_run.rs`. Modify `verdict.rs`, `report.rs`, `pipeline/static_run.rs`.

**Rules:**

| Rule | Verdict |
|---|---|
| `dynamic.preload`: a write to `/etc/ld.so.preload` | `malicious` |
| `dynamic.encrypts_files`: 10 or more of the prepared user files have new content with high entropy | `malicious` |
| `dynamic.persistence`: a persistence change that is not in the payload of a package | `suspicious` |
| `dynamic.known_address`: a connection to an address from a FLOSS string | `suspicious` |
| `dynamic.stopped_early`: a signal stopped the sample, or the VM stopped without a result | `suspicious` |
| `dynamic.not_run`: the type needs a dynamic run, but the gate, the image or a failure prevented it | `unknown` |
| `dynamic.incomplete`: no tracer, or a limit | `unknown` |

- [ ] Write failing tests for each rule, for the interpreter of the job (R42), for a `malicious` static result that needs no dynamic run, and for each item of the review focus.
- [ ] Implement. The packet capture, the list of changed files and the bodies of `proxied` become encrypted artifacts.
- [ ] Commit `feat(analyzer): add dynamic run to the analysis pipeline`.

### Task 9: VM tests, CI and documentation

- [ ] Add KVM tests: a script with a cron entry gives `suspicious`, a clean ELF gives `clean`, an installer in `proxied` has the URL and the hash of its download, a sample with `sleep infinity` ends at the limit, the RPM package with a unit file gives `clean`.
- [ ] Run them in the CI job as root under `jailer`, and in the systemd unit.
- [ ] Update `web/src/content/docs/admin/deep-scan-analyzer.md`: CPU set, network profiles, new verdict rules, the report, and the data that a `proxied` run sends to the internet.
- [ ] Commit `test(analyzer): add dynamic analysis VM tests and documentation`.
