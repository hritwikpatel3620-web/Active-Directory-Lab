# Lab 1 — Substep 1.1.4: Virtual Networking

**Status:** Configuration and conceptual validation complete; guest connectivity and controlled break/fix deferred to deployment.

## 1. What and why

VMware virtual switches connect virtual network interfaces. The host virtual adapter is an optional endpoint on a virtual network; it is not the switch or the NAT gateway. Separate LAN segments support isolated enterprise site networks.

## 2. Dependencies

Physical hosts and hypervisor infrastructure completed; powered-off temporary VMs retained from 1.1.3. No guest operating system installed on the test VMs.

## 3. Observed configuration

| Network | Mode | Subnet address | Host connection | VMware DHCP |
|---|---|---|---|---|
| VMnet0 | Bridged, automatic | External network | Not applicable | Not applicable |
| VMnet1 | Host-only | 192.168.73.0/24 | Enabled | Enabled |
| VMnet8 | NAT | 192.168.104.0 (mask not independently inspected in available screenshot) | Enabled | Enabled |

VMnet1 mask 255.255.255.0 was verified in settings. These are observed defaults in the supplied editor screenshot, not the final enterprise LAN addressing plan or independently verified configurations for both hosts.

## 4. Traffic flow and use cases

| Mode | Host to VM | VM to internet by default | Use |
|---|---|---|---|
| Bridged | Via physical LAN | Yes, if upstream permits | Firewall WAN connectivity |
| Host-only | Via host virtual adapter | No | Local private testing |
| NAT | Via host virtual adapter | Yes, via VMware NAT | Guest updates and internet access |
| LAN Segment | No direct host adapter by default | No | Isolated enterprise LAN |

NAT example: VM -> VMnet8 switch -> VMnet8 host adapter -> host (same subnet). For external traffic: VM -> VMnet8 switch -> NAT gateway -> host physical uplink -> router -> internet. The virtual switch does not need an IP address; the host adapter and NAT gateway are separate endpoints. The host-only network has no built-in NAT gateway. All flows depend on valid addressing and firewall permissions.

## 5. Implementation

With each test VM powered off, open Edit virtual machine settings > Network Adapter > LAN Segment. Create/select the dedicated local site segment and save. Host A is the simulated HQ and Host B the simulated branch. Both site LAN segment configurations are reported complete by the user. The supplied VM summary confirms LAN Segment mode; exact selected segment names are not shown in the available evidence and are not independently recorded here.

Retain existing default VMnet settings. Do not enable a competing VMware DHCP service on the dedicated enterprise LANs. The planned pfSense WAN is bridged; site LANs use isolated LAN segments. Cross-host connectivity will require routing/VPN, not merely matching LAN segment names.

## 6. Evidence

![Virtual Network Editor and LAN Segment adapter configuration, cropped from original screenshots](evidence/virtual-network-evidence.png)

Top: observed VMnet configuration. Bottom: test VM network adapter in LAN Segment mode. Original screenshots cropped and converted to monochrome to retain only relevant configuration.

## 7. Validation and break/fix

- Editor defaults and LAN Segment adapter mode inspected.
- Both site segment configurations confirmed by user; exact names not shown in this evidence.
- Guest connectivity, DHCP, routing, DNS, cross-site VPN and deliberate network faults have not been tested. Defer to guest/pfSense deployment and validate with actual IP configuration, gateway reachability and traffic tests.

**Next:** 1.1.5 — Virtual Storage.
