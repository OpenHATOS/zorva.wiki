# Deep Scan Phase 7 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task by task. Each task is one commit. Steps use checkbox (`- [ ]`) syntax for tracking.

**Tracking:** epic [#107](https://github.com/OpenHATOS/zorva/issues/107), phase 7 [#114](https://github.com/OpenHATOS/zorva/issues/114).

**Goal:** The analysis service operates on a host without Firecracker, with QEMU and KVM, and gives the same verdicts.

**Architecture:** A second `SandboxBackend` starts QEMU with the machine type `microvm`. A small start helper puts QEMU into its control group and its network namespace before it starts QEMU. The guest agent finds a virtio serial port by its name, and uses vsock without that port.

**Tech Stack:** Rust 2024, tokio, rustix, QEMU 10 or newer.

**Spec:** [RFC-0010](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs) section 6.9, requirements R18 and R19, and [ADR-0007](ADR-0007-Use-Firecracker-with-a-QEMU-Fallback-for-Analysis-VMs).

## Findings of 2026-12-22

A test started the present static image in QEMU 11.1.3 on Fedora 45.

- The machine type `microvm` starts the present kernel and disks without a change. It needs `acpi=on`, because the kernel finds the disks only through ACPI.
- The guest answered the host after 1.2 to 1.3 seconds. The RFC gives 3 to 10 seconds.
- The kernel has the virtio console driver. A virtio serial port to a Unix socket operates in the two directions. Its device number changes, so the guest must find it by its name.
- QEMU operates with `-sandbox on` and with `spawn`, `elevateprivileges`, `resourcecontrol` and `obsolete` set to `deny`.

## Decisions that change the RFC

| RFC-0010 text | Decision | Reason |
|---|---|---|
| The guest uses vsock. | With QEMU, the guest uses a virtio serial port to a Unix socket of the run. | A vsock address of QEMU is common to the full host. A sample could connect to vsock services of the host. |
| TCG without KVM operates, and the console shows a warning. | The service needs KVM. | The [QEMU security policy](https://www.qemu.org/docs/master/system/security.html) does not give TCG as a security boundary. |
| Many emulated devices. | `microvm` without PCI, USB and graphics. | A smaller attack surface. |
| `backend` is `auto`, `firecracker` or `qemu`. | `auto` uses QEMU only when Firecracker or `jailer` is not installed. An error of an installed Firecracker stops the service. | A silent change to a larger attack surface hides a problem. |

## Global constraints

- QEMU gets the same limits as Firecracker: memory, swap 0, processes, CPU, CPU set, file size, open files, one UID for each run, and an empty root directory (`-run-with chroot=…,user=…`).
- `unsafe_code` stays forbidden. The start helper uses the safe `exec` of the standard library.
- The CPU gate (R21) applies to the two backends.
- The images stay common to the two backends. The guest agent changes, so a new image is necessary.
- The status has `qemu` and the version. The console shows it already.

## Review focus

1. **The sample opens the serial port and sends its own result.** The port is not visible to the sample. Test in Task 1.
2. **QEMU continues after the service stops or fails.** The next start removes it. Test in Task 2.
3. **An operator has a Firecracker with an error.** The service says what is wrong, and does not change to QEMU. Test in Task 3.
4. **A run fills the memory or the disk of the host.** The limits stop it. Test in Task 2.
5. **An old image without support for the port.** The job fails with a clear message, not with a time limit. Test in Task 3.

---

### Task 1: Guest agent with a serial port

**Files:** Modify `server/crates/zorva-analyzer-guest/src/{client.rs,dynamic/sandbox.rs}`.

**Interfaces (produces):** the port name `org.openhatos.zorva.agent` as `protocol::AGENT_PORT_NAME`. `run` and `report_failure` keep their signatures.

- [ ] **Step 1: Write the failing tests:** `the_agent_finds_the_port_by_its_name` (with a directory in place of `/sys/class/virtio-ports`), `without_a_port_the_agent_uses_vsock`, `the_sample_cannot_see_the_port`.
- [ ] **Step 2:** Run them. Expected: FAIL.
- [ ] **Step 3:** Implement. Open the port without blocking and use `AsyncFd`.
- [ ] **Step 4:** Run the guest tests. Expected: PASS.
- [ ] **Step 5: Commit:** `feat(analyzer-guest): talk to the host through a serial port`.

### Task 2: QEMU backend

**Files:** Create `server/crates/zorva-analyzer/src/sandbox/{qemu.rs,start_helper.rs}`. Modify `sandbox/{mod.rs,jailer.rs,firecracker.rs}`, `main.rs`. Test in `tests/qemu_config.rs`.

**Interfaces (produces):** `QemuBackend::new(QemuBinary, BackendOptions)`, `qemu_args(&RunSpec, &JailPaths, uid) -> Result<Vec<OsString>, SandboxError>`, hidden command `zorva-analyzer start-vm`.

- [ ] **Step 1: Write the failing tests:** `the_arguments_have_only_the_necessary_devices` (complete list), `the_disks_have_the_order_of_firecracker`, `a_static_run_has_no_network_device`, `the_sandbox_options_are_on`, `the_control_group_has_the_limits_of_firecracker`, `a_failed_start_leaves_no_files`, `stale_runs_of_qemu_are_removed`, `a_path_with_a_comma_is_refused`.
- [ ] **Step 2:** Run them. Expected: FAIL.
- [ ] **Step 3:** Implement. The two backends use the same functions for the jail, the slots, the logs and the cleanup.
- [ ] **Step 4:** Run the analyzer tests. Expected: PASS.
- [ ] **Step 5: Commit:** `feat(analyzer): run analysis VMs with QEMU`.

### Task 3: Selection, parity and documentation

**Files:** Modify `sandbox/host.rs`, `config.rs`, `run_cmd.rs`, `tests/{common/vm.rs,kvm_static.rs,kvm_dynamic.rs}`, `.github/workflows/ci.yml`, `web/src/content/docs/admin/deep-scan-analyzer.md`.

**Interfaces (produces):** `BackendChoice::Qemu`, `sandbox.qemu_path`, `detect_backend(..) -> Result<Monitor, SandboxError>` with `Monitor::{Firecracker, Qemu}`. The tests read `ZORVA_TEST_BACKEND`.

- [ ] **Step 1: Write the failing tests:** `auto_uses_qemu_without_firecracker`, `a_wrong_firecracker_does_not_select_qemu`, `qemu_needs_kvm`, `an_old_qemu_is_refused`, `an_old_image_gives_a_clear_error`, and the parity test: the KVM tests run with each backend and compare the verdict and the rules of each sample.
- [ ] **Step 2:** Run them. Expected: FAIL.
- [ ] **Step 3:** Implement. The documentation has a table with the differences, and says when to use which backend.
- [ ] **Step 4:** Run all server and documentation checks, and the KVM tests with the two backends. Expected: PASS.
- [ ] **Step 5: Commit:** `feat(analyzer): use QEMU when Firecracker is not installed`.
