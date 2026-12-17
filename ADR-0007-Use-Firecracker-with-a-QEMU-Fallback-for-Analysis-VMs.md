# Use Firecracker with a QEMU fallback for analysis VMs

- **Status:** proposed
- **Date:** 2026-12-17
- **Decision-makers:** Zorva maintainers
- **Consulted:** None yet
- **Informed:** Zorva contributors

## Context and Problem Statement

Deep scan ([RFC-0010](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs))
starts hostile files in a VM and reads them with parsers in a VM. The
analysis service must operate on small hosts, for example a home
server with Intel Xeon CPUs from 2013. Which VM technology must the analysis
service use?

## Decision Drivers

* Strong isolation of hostile code from the host and from other
  workloads.
* A small attack surface in the VM monitor.
* A fast start, because each run uses a new VM.
* Low memory use on a shared home server.
* Wide host support, for small administrators with different hardware.
* A path to Windows guests in a subsequent milestone.
* A Rust code base that a small team can maintain.

## Considered Options

* Firecracker as the primary backend, with QEMU/KVM as the fallback
* QEMU/KVM only
* CAPEv2 with its KVM machinery
* DRAKVUF on Xen
* Containers (gVisor or Podman)

## Decision Outcome

Chosen option: "Firecracker as the primary backend, with QEMU/KVM as
the fallback", because it gives the smallest attack surface and the
fastest start for Linux samples. The QEMU backend gives wide host
support and the future path to Windows guests. A `SandboxBackend`
trait in `zorva-analyzer` hides the difference from the pipeline.

### Consequences

* Good, because each Linux run starts in about 1 second. A test on
  2026-12-17 measured 0.65 s to the guest on a 2013 Intel Xeon test host.
* Good, because Firecracker has a small number of emulated devices, and `jailer`
  adds chroot, cgroup, seccomp and a separate UID.
* Good, because QEMU operates on hosts where Firecracker does not, and
  it can start Windows guests in a subsequent milestone.
* Bad, because the project maintains two backends and does tests of the two backends.
* Bad, because the documentation must give the differences between the
  backends: start time, isolation and supported guests.
* Bad, because the Firecracker CI guest kernel has no BTF and no
  kprobes. The project must build its own guest kernel.
* Neutral, because the two options do not remove side-channel risk on
  CPUs from before 2018. The analysis service must use an isolated CPU set.

### Confirmation

* The backend parity test in RFC-0010 section 9 runs the same samples
  on both backends and gets the same verdicts.
* The analysis service reports its backend in its status. The console
  shows it.
* A code review makes sure that no pipeline code depends on one
  backend.

## Pros and Cons of the Options

### Firecracker as the primary backend, with QEMU/KVM as the fallback

The analysis service uses Firecracker when `/dev/kvm` and the
Firecracker binary are available. If they are not available, or if configuration
selects QEMU, the service uses QEMU.

* Good, because the start is fast and the memory overhead is small.
* Good, because the device model is small.
* Good, because the fallback gives wide support.
* Bad, because there are two backends to maintain.

### QEMU/KVM only

* Good, because there is one backend for Linux and Windows.
* Good, because many hosts already have libvirt and QEMU.
* Bad, because the start takes several seconds and uses more memory.
* Bad, because the device model is large, and so is the attack surface.

### CAPEv2 with its KVM machinery

* Good, because it is the most used open-source sandbox, with strong
  Windows analysis.
* Bad, because it is a large Python stack with a number of databases, and
  is hard for a small administrator.
* Bad, because its Linux analysis is weak, and Linux is the scope of
  the first version.

### DRAKVUF on Xen

* Good, because analysis from the hypervisor is hard for malware to
  find.
* Bad, because it needs Xen. Xen does not operate next to KVM guests
  on the same host.

### Containers (gVisor or Podman)

* Good, because they are light and easy to start.
* Bad, because Podman shares the host kernel with hostile code.
* Bad, because gVisor isolation is weaker than a hardware VM for any
  file type.

## More Information

* RFC: [RFC-0010](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs)
* Earlier backlog: [EEP #43](https://github.com/OpenHATOS/EEP/issues/43)
  (Firecracker detonation) and
  [EEP #44](https://github.com/OpenHATOS/EEP/issues/44) (INetSim).
* Firecracker kernel policy:
  <https://github.com/firecracker-microvm/firecracker/blob/main/docs/kernel-policy.md>
* Firecracker production host setup:
  <https://github.com/firecracker-microvm/firecracker/blob/main/docs/prod-host-setup.md>
* Examine this decision again before the Windows milestone starts.
