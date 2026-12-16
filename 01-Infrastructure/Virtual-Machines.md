# Lab 1 — Substep 1.1.3: Virtual Machines

**Status:** Foundational configuration and inspection complete on Host A; remaining exercises deferred to relevant deployment stages.

## 1. What and why

A VM exposes virtual hardware to a guest operating system. VMware Workstation runs on the Windows host and manages access to physical resources. The temporary VmTest01 is used to learn hardware configuration before deploying the enterprise servers.

## 2. Dependencies

Both physical hosts were inventoried, VMware Workstation 26H1u1 installed, and temporary VMs successfully powered on in Substeps 1.1.1–1.1.2. No guest operating system is installed yet. The detailed hardware exercise below was performed on Host A, not independently repeated on Host B.

## 3. Configuration and hands-on validation

| Component | Observed or final configuration | Result |
|---|---|---|
| RAM | 2048 MB → 4096 MB → 2048 MB | Changes verified in screenshots |
| CPU topology | 2 sockets × 1 core → 1 socket × 2 cores | 2 vCPUs retained; verified |
| Nested virtualization, performance counters, IOMMU | Unchecked | Inspected |
| Disk | NVMe 0:0, 60 GB maximum, 7.6 MB current size at inspection | Growable, split, dependent disk; inspected |
| Disk file | VmTest01.vmdk | Observed in settings |
| Network | NAT, connect at power on enabled | Configuration inspected; connectivity not tested |
| Network emulation | Unlimited bandwidth, 0% packet loss, 0 ms latency in each direction | Inspected; no changes |
| Virtual optical drive | SATA, physical drive auto detect, no ISO attached | Inspected |
| Firmware | UEFI | Verified |
| Secure Boot | Enabled according to user confirmation | Boot behavior not yet validated |
| vTPM | Not configured in test VM | Deferred to Windows 11 |
| Power states | Power on and power off | Verified during preceding substep |

## 4. Implementation procedure

With the VM powered off, select Edit virtual machine settings > Hardware > Memory or Processors. Adjust values and save with OK. Reopen the settings to verify. Inspect Hard Disk, Network Adapter and CD/DVD settings without changing unrelated configuration. Under Options > Advanced, retain UEFI and enable Secure Boot for the test exercise.

## 5. Screenshot evidence

Cropped original Host A screenshot excerpts, with labels added and converted to monochrome. Personal details are omitted.

![RAM increase and virtual CPU topology validation](evidence/virtual-machine-evidence.png)

## 6. Important tips

- Virtual CPU topology does not change total vCPU count if sockets multiplied by cores remains unchanged.
- A growable disk consumes host storage as data is written; monitor physical free space.
- Prefer guest shutdown over forced power-off once an operating system is installed.
- Do not change firmware on an installed VM without checking boot compatibility.
- Use separate VM folders outside cloud-synchronized locations. The test VM configuration was observed in the lab root directory; separate directories will be enforced during actual deployments.

## 7. Configuration file concepts

| Extension | Purpose |
|---|---|
| .vmx | VM configuration |
| .vmdk | Virtual disk |
| .nvram | Firmware settings |
| .log | Operational diagnostics |
| .vmsd / .vmsn | Snapshot metadata and state |
| .vmem | Memory backing or saved state where applicable |
| .lck | File locking |

The file types were explained; directory inspection was not confirmed.

## 8. Troubleshooting and outstanding exercises

No new fault was intentionally introduced in this substep. Guest shutdown/restart, OS boot and Secure Boot validation, vTPM, advanced disk operations, network traffic tests, snapshots, and guided VM break-and-fix will occur during relevant deployment exercises rather than repeating empty-VM tests.

**Next:** 1.1.4 — Virtual Networking. Retain the test VMs for later exercises.
