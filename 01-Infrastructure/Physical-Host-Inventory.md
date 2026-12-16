# Lab 1 — Enterprise Active Directory Infrastructure

## Stage 1: Infrastructure Planning and Architecture
### Substep 1.1.1 — Physical Host Infrastructure

**Status:** Physical host inventory complete — both hosts verified  
**Inspection date:** December 15, 2026  
**Environment:** Personal, isolated enterprise training lab

## 1. Objective

Inspect and document the physical infrastructure before deploying virtual machines. Establish a resource baseline and identify limitations that could affect virtual machine performance, network connectivity and service availability.

## 2. Physical host architecture

```mermaid
flowchart TD
    subgraph A[Host A - Edmonton HQ]
        A1[Physical laptop: i7-13700H / 16 GB RAM]
        A2[Windows 11 Home]
        A3[VMware Workstation - version pending verification]
        A4[Planned HQ virtual machines]
        A1 --> A2 --> A3 --> A4
    end
    subgraph B[Host B - Calgary Branch]
        B1[Physical laptop: Core Ultra 7 258V / 32 GB RAM]
        B2[Windows 11 Home]
        B3[VMware installation and operation pending verification]
        B4[Planned branch virtual machines]
        B1 --> B2 --> B3 --> B4
    end
```

The site names represent simulated enterprise locations. No cross-host connectivity or virtual network deployment is validated by this inventory.

## 3. Host A — verified inventory

| Category | Specification | Observed result |
|---|---|---|
| CPU | Model | 13th Gen Intel Core i7-13700H |
| CPU | Sockets | 1 |
| CPU | Physical cores | 14 |
| CPU | Logical processors | 20 |
| CPU | Base speed | 2.40 GHz |
| CPU | Hardware virtualization | Enabled |
| CPU | L1 / L2 / L3 cache | 1.2 MB / 11.5 MB / 24.0 MB |
| Memory | Installed RAM | 16.0 GB DDR4 |
| Memory | Usable RAM | 15.6 GB |
| Memory | Speed | 3200 MT/s |
| Memory | Form factor | SODIMM |
| Memory | Slots occupied | 2 of 2 |
| Memory | Hardware reserved | 368 MB |
| Storage | Disk type | NVMe SSD |
| Storage | C: volume capacity | 951 GB (as displayed by Windows) |
| Storage | C: free space | 587 GB |
| Storage | C: used space | Approximately 364 GB |
| Networking | Physical Wi-Fi adapter | MediaTek Wi-Fi 6E MT7902 |
| Operating system | Edition | Windows 11 Home |
| Operating system | Version | 26H2 (as displayed by winver) |
| Operating system | Build | 26300.10251 (as displayed by winver) |
| Hypervisor | VMware virtual adapters | Present; exact version and functionality pending |

### Resource utilization at inspection

| Metric | Observed result |
|---|---|
| CPU utilization | 16% |
| CPU current speed | 2.16 GHz |
| Memory in use | 9.1 GB |
| Available memory | 6.6 GB |
| Cached memory | 6.5 GB |
| Committed memory | 11.6 / 25.6 GB |
| Free C: volume capacity | Approximately 61.7% |

Utilization values are point-in-time observations, not fixed hardware specifications. Cached memory overlaps with available memory and should not be counted as additional capacity.

## 4. Network adapter inventory

| Adapter | Type | Observed status | Purpose |
|---|---|---|---|
| Wi-Fi | Physical wireless | Connected | Host network and internet connectivity |
| Bluetooth Network Connection | Bluetooth PAN | Not connected | Bluetooth networking |
| Ethernet 2 | VirtualBox host-only adapter | Enabled | VirtualBox host-only networking |
| VMware Network Adapter VMnet1 | Virtual | Enabled | Typically host-only; verify actual configuration later |
| VMware Network Adapter VMnet8 | Virtual | Enabled | Typically NAT; verify actual configuration later |

No adapters were disabled, removed or reconfigured. The existence of virtual adapters does not prove the associated hypervisor is fully operational.

## 5. Inspection procedure

| Activity | Tool / navigation | Validation |
|---|---|---|
| Processor | `Ctrl + Shift + Esc` > Performance > CPU | Model, cores, logical processors, virtualization |
| Memory | Task Manager > Performance > Memory | Installed, usable and available memory |
| Storage | `Win + E` > This PC; Task Manager > Performance > Disk | Volume capacity, free space and disk type |
| Network | `Win + R` > `ncpa.cpl` | Physical and virtual adapters |
| Host OS | `Win + R` > `winver` | Edition, version and build |

## 6. Findings and design implications

- Host A is the 16 GB laptop, assigned to HQ; Host B is the 32 GB laptop, assigned to the branch. This supersedes the earlier proposed host allocation.
- Hardware virtualization is enabled. Exact VMware compatibility and operation still require verification in Substep 1.1.2.
- Host A had only 6.6 GB available RAM at inspection. VM deployment must be phased, with host memory headroom and monitoring. Final RAM assignments are deferred to resource planning.
- The C: volume has sufficient free capacity to begin planning. Virtual disk growth and snapshots must be monitored.
- The drive icon appears to indicate unlocked encryption; actual BitLocker/device encryption status has not been independently verified.
- Windows 11 Home is the host OS. Domain-joined Windows client VMs require an appropriate edition such as Pro or Enterprise; the physical host itself need not join the lab domain.
- Existing VMware and VirtualBox adapters are retained until the virtual networking design is validated.
- Local snapshots and backups on the same physical disk do not protect against loss of that disk.

## 7. Break-and-fix readiness

| Potential issue | Initial investigation |
|---|---|
| Hardware virtualization unavailable | Check processor support and BIOS/UEFI settings |
| Insufficient available memory | Review active applications and memory pressure; reduce concurrent VM workloads |
| Storage exhaustion | Review free space, VM disk growth and snapshot usage |
| Incorrect virtual network configuration | Inspect actual virtual network mappings before changes |

No intentional faults were introduced on the physical host. This is an inventory activity, not a completed troubleshooting exercise.

## 8. Host B — verified inventory

| Category | Specification | Observed result |
|---|---|---|
| CPU | Model | Intel Core Ultra 7 258V |
| CPU | Sockets | 1 |
| CPU | Physical cores | 8 |
| CPU | Logical processors | 8 |
| CPU | Base speed | 2.20 GHz |
| CPU | Hardware virtualization | Enabled |
| CPU | L1 / L2 / L3 cache | 832 KB / 14.0 MB / 12.0 MB |
| Memory | Installed RAM | 32.0 GB LPDDR5 (as displayed by Task Manager) |
| Memory | Usable RAM | 31.5 GB |
| Memory | Speed | 8533 MT/s |
| Memory | Form factor | Row of chips |
| Memory | Slots reported | 8 of 8 (not evidence of removable slots) |
| Memory | Hardware reserved | 463 MB |
| Storage | Disk type | NVMe SSD |
| Storage | C: volume capacity | 951 GB (as displayed by Windows) |
| Storage | C: free space | 820 GB |
| Storage | C: used space | Approximately 131 GB |
| Networking | Physical Wi-Fi adapter | Intel Wi-Fi 7 BE201 320 MHz |
| Operating system | Edition | Windows 11 Home |
| Operating system | Version | 26H2 (as displayed by winver) |
| Operating system | Build | 26300.10253 (as displayed by winver) |
| Hypervisor | VMware virtual adapters | Not visible; installation and configuration pending verification |

### Resource utilization at inspection

| Metric | Observed result |
|---|---|
| CPU utilization | 57% |
| CPU current speed | 2.20 GHz |
| Memory in use | 17.1 GB |
| Available memory | 14.5 GB |
| Cached memory | 14.6 GB |
| Committed memory | 21.2 / 33.5 GB |
| Free C: volume capacity | Approximately 86.2% |

### Host B network adapters

| Adapter | Type | Observed status |
|---|---|---|
| Intel Wi-Fi 7 BE201 | Physical wireless | Connected |
| Bluetooth Network Connection | Bluetooth PAN | Not connected |
| VMware VMnet1 / VMnet8 | Virtual | Not visible in Network Connections |

Both laptops appear connected to the same wireless network, but peer connectivity has not been tested. The absence of VMware adapters does not independently establish that VMware is uninstalled.

### Combined resource baseline

| Resource | Host A | Host B | Combined inventory |
|---|---:|---:|---:|
| Physical CPU cores | 14 | 8 | 22 |
| Logical processors | 20 | 8 | 28 |
| Installed RAM | 16 GB | 32 GB | 48 GB |
| Available RAM at inspection | 6.6 GB | 14.5 GB | 21.1 GB |
| C: volume capacity | 951 GB | 951 GB | 1902 GB |
| C: free space | 587 GB | 820 GB | 1407 GB |

These are separate physical hosts, not a shared compute or storage pool. Available resources fluctuate. Phase VM deployments and reserve host headroom. Final allocation, VMware version compatibility and actual networking will be validated in later substeps.

## 9. Evidence and progress

The Host A and Host B values above were transcribed from five user-provided screenshots per host: CPU, Memory, This PC, Network Connections and About Windows. Selected screenshot excerpts are included below; full original screenshots are withheld because some contain personal account or network identifiers.

- [x] Host A CPU and virtualization inventory
- [x] Host A memory inventory
- [x] Host A storage inventory
- [x] Host A network adapter inventory
- [x] Host A operating system inventory
- [x] Host B hardware and operating system inventory
- [x] Final two-host inventory validation
- [ ] Substep 1.1.2 — Hypervisor Infrastructure

**Next action:** Begin Substep 1.1.2 — Hypervisor Infrastructure. Both physical host inventories are complete; VMware compatibility and functional tests are still pending.

## Screenshot evidence

The following image contains cropped excerpts of the original validation screenshots, with host labels added and converted to monochrome for compactness. Personal identifiers and unrelated screen areas are omitted.

![CPU, virtualization, installed RAM and free storage on both hosts](evidence/physical-host-evidence.png)

*CPU, virtualization, installed RAM and free storage on both hosts.*
