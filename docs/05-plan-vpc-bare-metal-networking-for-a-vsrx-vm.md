# Plan VPC bare metal networking for a Juniper vSRX VM

<!-- evidence: cited -->

Plan the VLAN interfaces, virtual network interfaces, public address range and route rules that a Juniper vSRX VM in KVM on a VPC bare metal server depends on.

By the end of this page you will know:

- how a bare metal server's VLAN interfaces carry traffic for a VM;
- how a floating VLAN interface and a virtual network interface (VNI) can change servers;
- how a public address range and an ingress route bring internet traffic to the vSRX;
- how VPC chooses between routes, and where it does not check a next hop.

This page is a cited design. Every fact comes from IBM documentation listed at the end, and none was tested. Where two IBM pages differ, the page says so.

![A bare metal server runs KVM with a Juniper vSRX VM. A VLAN interface for the untrust side and one for the trust side connect through virtual network interfaces to an untrust subnet and a trust subnet. A public address range reaches the untrust VNI through an ingress route.](images/05-bare-metal-building-blocks.drawio.svg)

The diagram shows the building blocks. Callout 1 is the vSRX VM on the KVM host. Callout 2 is a VLAN interface on a PCI interface of the host. Callout 3 is a VNI in a subnet. Callout 4 is the public address range that an ingress route targets. [Download the editable diagram](images/05-bare-metal-building-blocks.drawio.svg).

## Terms used in this page

- **PCI interface:** the physical network interface of a bare metal server. A server has at most eight [IBM: Managing network interfaces for bare metal servers on VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers).
- **VLAN interface:** a virtual interface tied to a PCI interface that tags its traffic with a VLAN ID [IBM: Managing network interfaces for bare metal servers on VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers).
- **VNI (virtual network interface):** a logical network interface in a subnet that keeps its addresses and policies when it moves between targets [IBM: About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about).
- **Public address range:** a block of public IPv4 addresses that you reserve and bind to a VPC in one zone [IBM: Getting started with public address ranges](https://cloud.ibm.com/docs/vpc?topic=vpc-about-par).
- **Ingress route:** a custom route that applies to traffic that enters a VPC zone from an external source such as the internet [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).

## Interfaces on the host

A VLAN interface is created on a PCI interface, and the PCI interface must list the VLAN ID in its `allowed_vlans` property. Each VLAN interface has its own security groups [IBM: Managing network interfaces for bare metal servers on VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers).

IP spoofing is off by default on a bare metal interface. A vSRX that forwards other servers' traffic needs it on, because VPC drops outbound packets whose source address is not the interface's address ([IBM: About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about)). IBM's two pages name different roles for changing it. The bare metal interface page names **Advanced Network Operator**, and the IP spoofing page names **IP Spoofing Operator**. Grant both roles to the user who builds the interfaces.

Infrastructure NAT, when on, makes VPC translate floating IP traffic to the private address. When off, VPC forwards packets without changing the destination, so the server can act as a network appliance and handle several floating IPs. IBM's pages disagree about turning NAT off on an interface that allows IP spoofing. The bare metal interface page says IP spoofing must be off when infrastructure NAT is off ([IBM: Managing network interfaces for bare metal servers on VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers)). The VNI page says a VNI that allows IP spoofing and has infrastructure NAT off can carry several floating IPs, and that only a bare metal server can use it ([IBM: About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)). A forwarding firewall needs IP spoofing on. When spoofing is on, the only infrastructure NAT setting that both pages allow is on, so the designs in this section have both on.

## Interfaces that move

A VLAN interface created with `allow_interface_to_float` set to true floats to another bare metal server in the same resource group when the network detects a gratuitous ARP (GARP) or reverse ARP (RARP) from that server. You cannot change the setting after creation, and the interface carries one floating IP [IBM: Managing network interfaces for bare metal servers on VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers).

A VNI is a logical interface in a subnet. Its primary and secondary IPs, security groups, IP spoofing and infrastructure NAT settings stay with it when you move it. Floating IPs stay attached [IBM: About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about). IBM says moving a VNI reduces failover to seconds because routes do not change [IBM: About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about). A VNI lives in one subnet, and a subnet is in one zone, so a VNI does not move to a server in another zone.

## Public address ranges and ingress routes

IBM says to point an ingress route at the next hop in the range's zone. The destination is the range, and the next hop is an IP bound to a network interface on a subnet in that zone [IBM: Getting started with public address ranges](https://cloud.ibm.com/docs/vpc?topic=vpc-about-par). IBM also says that a range can be used only as a destination in ingress custom routing tables with the Public internet traffic source. You cannot assign addresses from it to resources [IBM: Planning considerations for public address ranges](https://cloud.ibm.com/docs/vpc?topic=vpc-par-planning).

IBM's pages differ on moving a range. The overview says ranges are regional resources that can be moved between VPCs and zones. The planning page says you cannot bind a range to several VPCs or zones. Both agree that one range is bound to one VPC and one zone at a time.

IBM names a limit for shared virtual IPs behind an ingress route. An appliance that shares a virtual IP across bare metal VNI VLAN attachments can cause asymmetric routing, which disrupts the stateful handling of security groups. IBM's workarounds are to treat the security group rules as stateless for the range, or to allow all traffic and rely on the appliance's firewall [IBM: Planning considerations for public address ranges](https://cloud.ibm.com/docs/vpc?topic=vpc-par-planning).

## How VPC chooses a route

- Priority matters only between routes with the same destination prefix. A longer prefix always wins [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).
- IBM says the reachability of a next hop is not a factor in whether VPC uses a route, so traffic to an unreachable next hop is not guaranteed delivery [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).
- For ingress routes the next hop must be in the same zone as the route. For egress routes the next hop can be in another zone [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).
- If an ingress route table has no match, routing continues with the system table, which holds only routes to each interface in that zone. A default route with action `drop` prevents that [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).

## Design requirements

| Requirement ID | Design requirement | Justification | Implication |
|---|---|---|---|
| `VSX-BMN-REQD-001` | Give the vSRX VM one VLAN interface per VPC subnet it connects to. | - A VLAN interface tags traffic and has its own security groups. [IBM: Managing network interfaces for bare metal servers on VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers) | List each VLAN ID in `allowed_vlans` of the PCI interface. |
| `VSX-BMN-REQD-002` | Use a VNI for each interface that must change servers. | - A VNI keeps its IPs and policies when its target changes. [IBM: About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about) | A VNI stays in one subnet and so in one zone. |
| `VSX-BMN-REQD-003` | Allow IP spoofing on each interface that carries transit traffic, and leave infrastructure NAT on. | - A forwarding firewall needs IP spoofing allowed. [IBM: About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about)<br>- IBM's bare metal interface page requires IP spoofing off when infrastructure NAT is off, and IBM's VNI page does not. Both allow spoofing on with NAT on. [IBM: Managing network interfaces for bare metal servers on VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers) | With NAT on, an interface carries one floating IP. The user needs the IP Spoofing Operator role and, to change NAT, the Advanced Network Operator role. |
| `VSX-BMN-REQD-004` | Bring internet traffic in with a public address range and an ingress route in the range's zone. | - The next hop must be bound to an interface in the route's zone. [IBM: Getting started with public address ranges](https://cloud.ibm.com/docs/vpc?topic=vpc-about-par) | One range serves one zone at a time. |
| `VSX-BMN-REQD-005` | Add a default route with action `drop` to each ingress routing table. | - Without a match, ingress traffic uses the system table. [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes) | Traffic that matches no route is dropped, not delivered. |

*Table 1: Design requirements for bare metal networking.*

## Next steps

[Design a same-zone MNHA pair for a vSRX on bare metal](06-design-a-same-zone-mnha-pair-for-a-vsrx-on-bare-metal.md) builds on these blocks.

## Where these come from

- Managing network interfaces for bare metal servers on VPC: [https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers](https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers)
- About virtual network interfaces: [https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- About IP spoofing checks: [https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about)
- Getting started with public address ranges: [https://cloud.ibm.com/docs/vpc?topic=vpc-about-par](https://cloud.ibm.com/docs/vpc?topic=vpc-about-par)
- Planning considerations for public address ranges: [https://cloud.ibm.com/docs/vpc?topic=vpc-par-planning](https://cloud.ibm.com/docs/vpc?topic=vpc-par-planning)
- About routing tables and routes: [https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes)
