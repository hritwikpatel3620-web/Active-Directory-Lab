# Lab 1 — Enterprise Active Directory Infrastructure
## Stage 1 / Substep 1.1.2 — Hypervisor Infrastructure

**Status:** Installation, service and adapter inventory, and basic power-on validation complete on both hosts. Guest OS and network functionality testing deferred to their respective deployment steps.

## 1. Objective and architecture

Use VMware Workstation Pro, a hosted (Type 2) hypervisor, to run an isolated enterprise training environment while retaining Windows on both physical laptops.

```mermaid
flowchart TD
  subgraph A[Host A - HQ]
    A1[16 GB RAM / Intel i7-13700H] --> A2[Windows 11 Home]
    A2 --> A3[Workstation Pro 26H1u1]
    A3 --> A4[VmTest01 - powered off]
  end
  subgraph B[Host B - Branch]
    B1[32 GB RAM / Intel Core Ultra 7 258V] --> B2[Windows 11 Home]
    B2 --> B3[Workstation Pro 26H1u1]
    B3 --> B4[VmTest01 - powered off]
  end
```

The sites are simulated; network connectivity between hosts has not yet been validated.

## 2. Dependencies and software baseline

| Component | Host A | Host B |
|---|---|---|
| Hardware virtualization | Enabled | Enabled |
| Host OS | Windows 11 Home 64-bit | Windows 11 Home 64-bit |
| Workstation prior to activity | 17.5.0 build 22583795 | Installation not previously verified |
| Final product | Workstation Pro 26H1u1 | Workstation Pro 26H1u1 |
| Final version | 26.0.1 | 26.0.1 |
| Final build | 25688693 | 25688693 |
| Application launch | Verified | Verified |

Host A's in-product update check advertised 26.0.1 with functional and security fixes. The user reported upgrading Host A and installing the same release on Host B. The About dialogs confirmed the final versions. Exact host-build vendor support and future security updates must be checked as needed; a successful launch is not a full compatibility certification.

## 3. Guided implementation and validation

| Activity | Procedure | Result |
|---|---|---|
| Identify installed version | Workstation > Help > About | Host A baseline recorded |
| Review available update | Help > Software Updates | 26H1u1 offered |
| Upgrade/install | User performed installation on both hosts | Completed, user reported |
| Verify version | Help > About on each host | Matching versions and builds |
| Inspect Windows services | Win + R > services.msc | Services present on both hosts |
| Inspect network adapters | Win + R > ncpa.cpl | VMnet1 and VMnet8 enabled on both |
| Create temporary VM | File > New Virtual Machine > Typical | Creation verified through power-on |
| Power on temporary VM | Power on this virtual machine | UEFI boot sequence reached on both |
| Power off test VMs | Power off both temporary VMs | User confirmed both powered off |

## 4. VMware service inventory

| Service | Host A | Host B | Startup type | Purpose |
|---|---|---|---|---|
| VMware Authorization Service | Running | Running | Automatic | Privileged VM operations |
| VMware Autostart Service | Stopped | Stopped | Manual | Configured automatic VM startup |
| VMware DHCP Service | Running | Running | Automatic | Address assignment on applicable virtual networks |
| VMware NAT Service | Running | Running | Automatic | NAT network connectivity |
| VMware USB Arbitration Service | Running | Running | Automatic | USB passthrough support |

No services were changed. Autostart is not required for manual VM startup.

## 5. Virtual network adapter inventory

| Adapter | Host A | Host B |
|---|---|---|
| VMnet1 | Present and enabled | Present and enabled |
| VMnet8 | Present and enabled | Present and enabled |

Host B's VMware adapters were not visible before installation and appeared afterward. These observations establish adapter presence, not connectivity. Actual virtual network mappings, DHCP, NAT, bridging and isolation will be examined during Substep 1.1.4 and network deployment.

## 6. Temporary test virtual machines

| Setting | Test configuration |
|---|---|
| Name | VmTest01 |
| Guest OS profile | Windows Server 2025 |
| OS installation | Deferred |
| Hardware compatibility | Workstation 25H2 or later (Host A wizard) |
| CPU | 2 vCPUs |
| Memory | 2048 MB |
| Virtual disk | 60 GB maximum, split, growable |
| Network | NAT |
| Firmware | UEFI (observed boot sequence) |
| Proposed local directory | C:\VM-WareADLab\VmTest01 |

Host A's last wizard screenshot showed C:\VM-WareADLab; the dedicated VM subfolder was recommended but its final location was not independently verified. Host B was instructed to use the same test configuration; its actual hardware settings will be inspected in the next substep. Active VM files should remain outside cloud-synchronized folders.

### Observed console output on both hosts

```text
Attempting to start up from:
 EFI VMware Virtual NVME Namespace (NSID 1)... No Media.
 EFI VMware Virtual SATA CDROM Drive (1.0)... No Media.
 EFI Network...
```

**Result:** Basic VM creation and power-on successful. The firmware reached its boot-device selection process. This does not validate guest OS execution, network traffic, disk I/O performance or all hypervisor capabilities.

## 7. Guided troubleshooting — no bootable media

| Stage | Finding |
|---|---|
| Symptom | Blank VM reaches firmware but does not boot a guest OS |
| Evidence | No Media for NVMe and SATA CD-ROM; network boot attempted |
| Diagnosis | No bootable OS or installation ISO was provided; expected for this test |
| Resolution plan | Attach verified bootable installation media and install the guest OS |
| Revalidation | Pending actual OS deployment |

This was a guided diagnosis of an expected blank-VM condition, not a repaired failure. No physical host services were intentionally disrupted. The test VMs are retained for virtual hardware inspection.

## 8. Evidence and completion

Source: user-provided screenshots of About dialogs, update notification, services, network connections, VM wizard and boot console, plus user confirmation of installation and power-off. Selected screenshot excerpts are included below; full original screenshots, hostnames, account details, Wi-Fi identifiers and personal paths are excluded from this public repository.

- [x] Verify hardware virtualization on both hosts
- [x] Verify matching Workstation version and build
- [x] Inspect VMware services
- [x] Inspect virtual adapter presence
- [x] Perform basic VM power-on test on both hosts
- [x] Diagnose expected no-bootable-media condition
- [x] Power off both test VMs
- [ ] Install and validate guest OS during deployment
- [ ] Validate network configurations and connectivity
- [ ] Resolve and revalidate boot-media condition during OS installation

**Next:** Substep 1.1.3 — Virtual Machines. Reuse VmTest01 to inspect virtual hardware; no new VM creation is required for that inspection.

## Screenshot evidence

The following image contains cropped excerpts of the original validation screenshots, with host labels added and converted to monochrome for compactness. Personal identifiers and unrelated screen areas are omitted.

![Workstation version and UEFI power-on test on both hosts](evidence/hypervisor-evidence.png)

*Workstation version and UEFI power-on test on both hosts.*
