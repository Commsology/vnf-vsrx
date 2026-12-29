# Design a same-zone MNHA pair for a vSRX on bare metal

<!-- evidence: cited -->

Plan two Juniper vSRX VMs on two VPC bare metal servers in one zone, joined by Juniper MNHA in route mode, with a public address range for internet traffic.

By the end of this page you will know:

- which parts of MNHA Juniper documents, and which it does not document for IBM Cloud;
- how the design brings internet and workload traffic to the active node;
- which design requirements apply, and what each one costs.

This page is a cited design. Every fact comes from IBM or Juniper documentation listed at the end. Nothing was built or tested, and the Juniper MNHA pages listed below do not name IBM Cloud (see requirement `VSX-MNHA-REQD-001`).

![In one zone, a public address range and an ingress route lead to a floating untrust VNI, and an egress custom route leads to a floating trust VNI. Both floating VNIs sit on bare metal host 1, which runs vSRX node 1. Host 2 runs vSRX node 2. A link subnet carries the MNHA link between the nodes.](images/06-same-zone-mnha.drawio.svg)

The diagram shows the design. Callout 1 is the public address range and its ingress route to the untrust VNI. Callout 2 is the pair of floating VNIs that the active node holds. Callout 3 is the pair of bare metal hosts in one zone. Callout 4 is the link subnet that carries the MNHA link. The egress route is grey because it already exists for the workload subnets. [Download the editable diagram](images/06-same-zone-mnha.drawio.svg).

## Terms used in this page

- **MNHA (multinode high availability):** a Juniper SRX feature where two nodes in different locations work as a pair over a routed network [Juniper: MNHA overview](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/mnha-overview.html).
- **SRG0:** the services redundancy group that Juniper keeps active on both nodes for stateful services such as firewall and NAT [Juniper: MNHA overview](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/mnha-overview.html).
- **SRG1:** a group that is active on one node and backed up on the other. It covers firewall, NAT and VPN services [Juniper: MNHA overview](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/mnha-overview.html).
- **ICL (interchassis link):** the IP-based logical link that connects the two nodes over a routed network [Juniper: MNHA overview](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/mnha-overview.html).
- **Route mode:** the MNHA deployment mode for a Layer 3 design [Juniper: MNHA overview](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/mnha-overview.html).
- **Floating VNI:** a VNI whose network attachment allows the interface to float to another bare metal server [IBM: About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about).

## What Juniper documents

Juniper describes SRG0 as active on both nodes and SRG1 as active on one node at a time. It says that you must encrypt the ICL with IPsec VPN, and that the ICL can be bound to loopback interfaces. When the ICL fails, the nodes send an ICMP activeness probe and use the response to decide which node takes the active role ([Juniper: MNHA overview](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/mnha-overview.html); [Juniper: MNHA monitoring options](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/topic-map/mnha-monitoring-options.html)).

Juniper supports MNHA for vSRX on KVM and VMware ESXi in private clouds and on AWS in public cloud. For a private cloud, it says to configure MNHA the same way as on physical SRX firewalls [Juniper: MNHA support for vSRX instances](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/multinode-high-availability-vsrx-instances.html). Juniper also publishes an example for Azure [Juniper: MNHA in Azure Cloud](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/example/mnha-azure-configure.html).

For public cloud deployments, Juniper states that multiple SRGs in active/active mode are not supported, that all VPN tunnels end on the node where SRG1 is active, and that the AE interface cannot be used [Juniper: MNHA in AWS deployments](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/topic-map/mnha-support-for-vsrx.html). A vSRX in KVM on a VPC bare metal server is a KVM deployment inside a public cloud, and the pages listed below do not say which rules apply to it. This design keeps to the public cloud limits.

## How the traffic reaches the active node

The IBM side of the design uses the pieces from page 5.

- **Internet to workload.** A public address range is bound to the zone. An ingress route sends the range to the untrust VNI address [IBM: Getting started with public address ranges](https://cloud.ibm.com/docs/vpc?topic=vpc-about-par).
- **Workload to internet and between subnets.** An egress custom route sends workload traffic to the trust VNI address [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).
- **Moving to the other node.** A VNI whose network attachment can float follows the server that sends a gratuitous ARP (GARP) or reverse ARP (RARP), within the same resource group [IBM: Managing network interfaces for bare metal servers on VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers). The route addresses stay the same because the VNI keeps its IP [IBM: About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about).

No cited page says that MNHA itself moves a VNI. Check what the vSRX sends on a role change before you rely on the float.

## Design requirements

| Requirement ID | Design requirement | Justification | Implication |
|---|---|---|---|
| `VSX-MNHA-REQD-001` | Confirm Juniper's support for MNHA on IBM Cloud VPC before using the design in production. | - Juniper's vSRX MNHA page names KVM and ESXi private clouds and AWS, not IBM Cloud. [Juniper: MNHA support for vSRX instances](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/multinode-high-availability-vsrx-instances.html) | The design may be unsupported by Juniper. |
| `VSX-MNHA-REQD-002` | Place both bare metal hosts in the same zone. | - A VNI lives in one subnet. [IBM: About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)<br>- A floating interface moves between servers in one resource group. [IBM: Managing network interfaces for bare metal servers on VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers) | A zone failure takes both nodes down. |
| `VSX-MNHA-REQD-003` | Carry the ICL in a VPC subnet that both hosts attach to. | - The ICL is an IP-based link over a routed network. [Juniper: MNHA overview](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/mnha-overview.html)<br>- The two hosts are separate servers. | Each host needs one more VLAN interface and VNI. |
| `VSX-MNHA-REQD-004` | Encrypt the ICL with IPsec VPN. | - Juniper: "You must encrypt the ICL using IPsec VPN." [Juniper: MNHA overview](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/mnha-overview.html) | Each node needs an IPsec configuration for the link. |
| `VSX-MNHA-REQD-005` | Put the untrust and trust addresses on VNIs that can float, with IP spoofing allowed. | - A floating VLAN interface follows a GARP or RARP. [IBM: Managing network interfaces for bare metal servers on VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers)<br>- A forwarding firewall needs IP spoofing allowed. [IBM: About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about) | You cannot change the float setting after creation. |
| `VSX-MNHA-REQD-006` | Send workload egress and the public address range ingress route to those VNI addresses. | - Ingress next hops must be in the route's zone. [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes) | The route addresses are fixed. |
| `VSX-MNHA-REQD-007` | Run firewall services that must be single-homed, such as VPN, in SRG1. | - Juniper: all VPN tunnels end on the node where SRG1 is active. [Juniper: MNHA in AWS deployments](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/topic-map/mnha-support-for-vsrx.html) | VPN peers must reconnect after a role change. |
| `VSX-MNHA-REQD-008` | Do not use active/active with multiple SRGs until Juniper documents it for this platform. | - Juniper says multiple SRG configurations (active/active) are not supported in public cloud deployments. [Juniper: MNHA in AWS deployments](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/topic-map/mnha-support-for-vsrx.html) | SRG1 services run on one node at a time, so the two nodes do not share that load. |

*Table 1: Design requirements for a same-zone MNHA pair.*

## Next steps

[Design a cross-zone MNHA pair for a vSRX on bare metal](07-design-a-cross-zone-mnha-pair-for-a-vsrx-on-bare-metal.md) puts the nodes in two zones.

## Where these come from

- MNHA overview, Juniper: [https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/mnha-overview.html](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/mnha-overview.html)
- MNHA monitoring options, Juniper: [https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/topic-map/mnha-monitoring-options.html](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/topic-map/mnha-monitoring-options.html)
- MNHA support for vSRX instances, Juniper: [https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/multinode-high-availability-vsrx-instances.html](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/multinode-high-availability-vsrx-instances.html)
- MNHA in AWS deployments, Juniper: [https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/topic-map/mnha-support-for-vsrx.html](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/topic-map/mnha-support-for-vsrx.html)
- MNHA in Azure Cloud, Juniper: [https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/example/mnha-azure-configure.html](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/example/mnha-azure-configure.html)
- Managing network interfaces for bare metal servers on VPC: [https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers](https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers)
- About virtual network interfaces: [https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- About IP spoofing checks: [https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about)
- Getting started with public address ranges: [https://cloud.ibm.com/docs/vpc?topic=vpc-about-par](https://cloud.ibm.com/docs/vpc?topic=vpc-about-par)
- About routing tables and routes: [https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes)
