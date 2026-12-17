# Research: deep scan spikes

- **Date:** 2026-12-17
- **Related:** [RFC-0010](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs), [ADR-0007](ADR-0007-Use-Firecracker-with-a-QEMU-Fallback-for-Analysis-VMs)

This page gives the results of three short tests (spikes) for
RFC-0010. The tests used disposable code. The project did not keep the
code. Each section gives the question, the procedure, the result and
the change to RFC-0010.

## 1. Record the downloads of an install script

### Question

Can the `proxied` network profile record the URL and the SHA-256 hash
of each file that an install script downloads?

### Procedure

- Host: Fedora 45 workstation with KVM. Firecracker v1.19.0.
- Guest: the Firecracker CI kernel 6.1 and an Ubuntu 24.04 root file
  system, 2 vCPUs, 2 GiB memory.
- The host downloaded each script one time. A read-only disk gave the
  script to the guest.
- The only network route of the guest went to a mitmproxy 12.3 proxy in
  a rootless network namespace (`pasta`). A proxy add-on recorded the
  URL, the status, the size and the SHA-256 hash of each response.
- Two modes:
  - `mitm`: a CA for the run was in the trust store of the guest. The
    proxy decrypted TLS.
  - `pass`: no CA in the guest. The proxy passed TLS through and saw
    only the host name from CONNECT.
- In the guest, `strace -f` recorded the process tree. After the run, a
  scan found the files with a change time after the start, and
  calculated their hashes.
- Scripts: the installers of uv, rustup, nvm 0.40.3 and k3s.

### Result

| Script | `mitm` mode | `pass` mode |
|--------|-------------|-------------|
| uv | Success. URL and hash of the 17 MiB archive. | Success. Host names only. |
| rustup | Success. URLs and hashes of `rustup-init` and 3 toolchain archives (127 MiB). | Success. Host names only. |
| nvm | Success with `bash`. URLs and hashes of 3 scripts. | Success with `bash`. Host names only. |
| k3s | Success. URLs (with redirects) and the hash of the 78 MiB binary. | Success. Host names only. |

Each hash from the proxy agreed with the hash of the file on the disk
of the guest. For example, the hash of the k3s binary from the proxy and
from the disk scan was `ad6b0a99…` in the two places.

Other results:

- Without a CA in the guest, the proxy cannot calculate a hash of a
  download. Thus RFC-0010-R16 is not possible without TLS interception.
- The nvm installer stops when `sh` starts it. It requires `bash`. The
  sandbox and `zorva-cli run-script` must use the same interpreter as
  the install instructions.
- `tar` keeps the modification time of extracted files. A scan by
  modification time found no new files. A scan by change time found all
  new files.
- A scan of executable files only did not find `~/.nvm/nvm.sh` (a
  sourced script) or the change to `~/.bashrc`. The scan must include
  all new and changed files.
- Each run took 10 to 40 seconds, with the boot included.

### Change to RFC-0010

- The `proxied` profile uses a CA that the service makes for each run.
  The private key stays on the host. The service deletes it after the
  run.
- The disk scan in the guest gives a second record. It uses the change
  time and includes all files.
- `zorva-cli run-script` uses the interpreter from the shebang line, or
  the `--shell` option, and the sandbox uses the same interpreter.

## 2. Make a guest image for tracing

### Question

Can the project build a guest kernel with BTF, kprobes and syscall
tracepoints, and a Fedora 45 root file system that boots in
Firecracker and talks to the host over vsock?

### Procedure

- Kernel: Linux 6.18.68 (LTS) with the Firecracker file
  `microvm-kernel-ci-x86_64-6.18.config`, the Firecracker
  `ftrace.config` fragment and a Zorva fragment (BTF, kprobes, uprobes,
  BPF events, vsock, overlay). The build ran in a rootless
  `fedora:45` container.
- Root file system: `dnf --installroot` of Fedora 45 with `bash`,
  `coreutils`, `strace`, `bpftrace`, `python3`, `curl` and other base
  packages, without weak dependencies.
- Test init: start `bpftrace` on a syscall tracepoint and on a kprobe,
  then send a JSON line to the host over vsock (CID 2, port 5000) and
  read the reply.

### Result

| Item | Result |
|------|--------|
| Kernel build time | 316 s on 16 cores |
| Kernel size | 350 MiB with DWARF, 41 MiB after `strip --strip-debug`. The `.BTF` section stays. |
| Root file system | 430 MiB |
| Time to the guest init | 0.30 s (CI kernel 6.1: 0.59 s) |
| Time from start to exit of the VM | 2.1 to 2.7 s, with the tests |
| BTF, kprobes, syscall tracepoints | Yes |
| `bpftrace` tracepoint and kprobe | Operate |
| vsock in two directions | Operates |

The guest init must make `/dev/fd`, `/dev/stdin`, `/dev/stdout` and
`/dev/stderr`. Without them, `bpftrace` fails.

The build needs about 6 GiB of disk space. A build in a small `tmpfs`
fails.

### Change to RFC-0010

- The guest kernel is Linux 6.18 LTS from the Firecracker 6.18 file and
  a Zorva fragment, stripped of DWARF.
- Version 1 can use eBPF in the guest. `strace` stays as the fallback.

## 3. Limits on presigned upload URLs

### Question

Can a presigned PUT URL limit the size and the content of an upload on
R2 and on a self-hosted store?

### Procedure

- Stores: Garage v2.1.0 in a local container, and a temporary
  Cloudflare R2 bucket with a token for that bucket only. The test
  deleted the bucket and the token after the test.
- A Python `boto3` client made presigned URLs with different signed
  fields. A second client sent correct and incorrect bodies.

### Result

| Test | Garage | R2 |
|------|--------|----|
| No signed fields, any body | Accepted | Accepted |
| Signed `Content-Length`, other size | 403 | 403 |
| Signed `x-amz-checksum-sha256`, other body, correct header | 400 `InvalidDigest` | 400 `BadDigest` |
| Signed `x-amz-checksum-sha256`, header not sent | 400 | 403 |
| Signed `Content-MD5`, other body | 400 | 400 |
| Signed `Content-Type`, other type | 403 | 403 |
| Expired URL | 400 | 403 |
| Lifecycle rule (delete after a number of days) | S3 API accepted | Cloudflare API accepted. The bucket token got `AccessDenied` on the S3 API. |
| CORS for one origin | S3 API accepted. Preflight: 200 for the origin, 403 for other origins. | Cloudflare API accepted. Preflight: 204 for the origin, 403 for other origins. |

### Change to RFC-0010

- The submitter sends the SHA-256 hash and the size of the encrypted
  object. The server signs `Content-Length` and
  `x-amz-checksum-sha256` in the upload URL. The store rejects a
  different body.
- The presign credential has access to objects in one bucket only. The
  administrator sets the lifecycle rule and the CORS rule one time, at
  setup, with the store administration tools.
