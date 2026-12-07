# Design the network for a Juniper vSRX VNF on a VPC server

<!-- evidence: cited -->

Plan the interfaces, IP spoofing setting, custom routes and Junos zones that a Juniper vSRX needs to act as a next-hop firewall on an IBM Cloud VPC server.

By the end of this page you will know:

- why VPC drops a firewall's forwarded packets unless IP spoofing is allowed, and who may allow it;
- how a custom route sends workload traffic to the vSRX;
- what the source address of internet traffic is after the vSRX forwards it;
- which design requirements apply to the network of one vSRX VNF.

This page is a cited design. Every fact comes from IBM or Juniper documentation listed at the end, and none was tested.

![A VPC zone holds a management subnet with a floating IP, an external subnet, and a workload subnet with a workload server. A custom route sends workload traffic to the Juniper vSRX VNF, which has three interfaces.](images/02-vsi-network.drawio.svg)

The diagram shows the design. Callout 1 is the vSRX VNF with IP spoofing allowed on its data interfaces. Callout 2 is the floating IP on the management interface. Callout 3 is the custom route that names the vSRX as next hop. The workload server is grey because it exists before the design. [Download the editable diagram](images/02-vsi-network.drawio.svg).

## Terms used in this page

- **Custom route:** an entry in a VPC routing table that sends traffic for a destination to a next hop that you choose [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).
- **Egress route:** a route that controls traffic that starts in a subnet [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).
- **Next hop:** the address that receives packets for a route. Here it is a vSRX interface address.
- **IP spoofing check:** a VPC check on each interface that drops outbound packets whose source address differs from the interface's address [IBM: About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about).
- **Security zone:** a Junos group of interfaces. Junos policies allow or block traffic between zones [Juniper: Performing advanced tasks on vSRX on IBM Cloud](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-consolidated-deployment-guides/topics/topic-map/security-vsrx-performing-advanced-tasks-ibm-cloud.html).
- **Delegate route:** a custom route action that hands the packet back to VPC system routing instead of delivering it to the next hop [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).

## Interfaces and zones

The first interface of a vSRX on KVM is `fxp0`, the management interface [Juniper: Installing vSRX on KVM](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html). Juniper maps each remaining vSRX interface to a security zone. Policies between zones are stateful, so return packets need no separate rule [Juniper: Performing advanced tasks on vSRX on IBM Cloud](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-consolidated-deployment-guides/topics/topic-map/security-vsrx-performing-advanced-tasks-ibm-cloud.html).

Table 1 shows the layout used in this section. It is an example, not a requirement.

| Interface | Role | Junos zone (example) |
|---|---|---|
| `fxp0` | Management | none |
| `ge-0/0/0` | Faces the internet or upstream network | untrust |
| `ge-0/0/1` | Faces the workload servers | trust |

*Table 1: Example interface layout for one vSRX.*

## IP spoofing

VPC checks every outbound packet on every interface. If the source address differs from the interface's address, VPC drops the packet. When the check is off, packets with other valid source addresses pass [IBM: About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about).

A firewall forwards packets whose source addresses belong to other servers. [IBM's IP spoofing page](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about) says that the network interfaces of a server used as a custom route next hop should allow IP spoofing. For a VNF that sits behind a network load balancer, IBM's deployment page requires the data interface to show `Allow IP Spoofing` as enabled [IBM: Deploying a VNF](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf).

Only a user with the IAM role **IP Spoofing Operator** can turn the check on or off. IBM says that role also lets the holder configure an instance to send traffic for another instance [IBM: About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about).

IP spoofing does not change what leaves toward the internet. The source is the floating IP if one is attached, an address in the public address range if one is used, or the public gateway's address if one is attached [IBM: About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about). MAC address spoofing is not supported, and VPC drops traffic that leaves with a spoofed MAC address [IBM: About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about).

## Steering traffic to the vSRX

By default, servers in different subnets reach each other directly. A custom egress route changes that. A route with destination `0.0.0.0/0` and the vSRX's workload-side address as next hop sends the subnet's traffic to the vSRX [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).

IBM's edge proxy example adds Delegate routes for the private networks first, so that only internet-bound traffic goes to the proxy [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes). The example also attaches a floating IP to the proxy interface for public flows and keeps stateful security groups and ACLs on the interfaces.

A custom route does not check that its next hop is reachable. IBM states that reachability of the next hop is not a factor in whether VPC uses the route [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes). Page 3 covers failover.

## Design requirements

| Requirement ID | Design requirement | Justification | Implication |
|---|---|---|---|
| `VSX-NET-REQD-001` | Allow IP spoofing on every vSRX interface that carries transit traffic. | - VPC drops outbound packets whose source differs from the interface address. [IBM: About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about)<br>- IBM requires the setting on a VNF data interface behind an NLB. [IBM: Deploying a VNF](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf) | Needs a user with the IP Spoofing Operator role. |
| `VSX-NET-REQD-002` | Do not send traffic from a MAC address other than the interface's own. | - MAC spoofing is not supported and the drop cannot be disabled. [IBM: About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about) | Rules out features that need a second MAC address on the interface. |
| `VSX-NET-REQD-003` | Send workload traffic to the vSRX with an egress custom route whose next hop is the vSRX workload-side address. | - Egress routes control traffic that starts in a subnet. [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes) | VPC does not check that the next hop is reachable. |
| `VSX-NET-REQD-004` | Add Delegate routes for private prefixes that the vSRX does not inspect. | - IBM's edge proxy example exempts private networks with Delegate routes. [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes) | Delegated traffic bypasses the vSRX. |
| `VSX-NET-REQD-005` | Keep security groups and network ACLs on the vSRX interfaces and subnets. | - IBM's edge proxy example uses stateful security groups and ACLs on the instance interfaces and VPC subnets. [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes) | Each rule set must permit the flows that cross the vSRX. |
| `VSX-NET-REQD-006` | Map each data interface to a Junos security zone and write zone-to-zone policies. | - Juniper maps each interface to a zone and applies stateful policies between zones. [Juniper: Performing advanced tasks on vSRX on IBM Cloud](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-consolidated-deployment-guides/topics/topic-map/security-vsrx-performing-advanced-tasks-ibm-cloud.html) | Junos policy is separate from VPC security groups. |

*Table 2: Design requirements for the network of one vSRX VNF.*

## Next steps

[Design a highly available vSRX VNF with a load balancer](03-design-a-highly-available-vsrx-vnf-with-a-load-balancer.md) adds a second vSRX and a network load balancer.

## Where these come from

- About routing tables and routes: [https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes)
- About IP spoofing checks: [https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about)
- Deploying a VNF: [https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf)
- Installing vSRX on KVM, Juniper: [https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html)
- Performing advanced tasks on vSRX on IBM Cloud, Juniper: [https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-consolidated-deployment-guides/topics/topic-map/security-vsrx-performing-advanced-tasks-ibm-cloud.html](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-consolidated-deployment-guides/topics/topic-map/security-vsrx-performing-advanced-tasks-ibm-cloud.html)
