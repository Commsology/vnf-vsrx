# Design a chassis cluster for a vSRX on bare metal

<!-- evidence: cited -->

Plan a Junos chassis cluster of two vSRX VMs on two VPC bare metal servers in one zone, with floating VNIs that a watchdog moves to the surviving host.

By the end of this page you will know:

- which parts of the design rest on IBM documentation, and which rest on Juniper pages that you must read yourself;
- how a VNI moves between bare metal hosts through the VPC API;
- which design requirements apply, and what each one costs.

This page is a cited design. The IBM facts come from IBM documentation listed at the end. This page takes no fact from Juniper's chassis cluster pages, so it makes no claim about chassis cluster parameters. It lists them as items to check, with two Juniper pages for you to read. Nothing was built or tested.

![In one zone, a public address range with an ingress route leads to floating VNIs on bare metal host 1, which runs vSRX node 0 of the cluster. Host 2 runs vSRX node 1. VXLAN tunnels carry the control and fabric links between the hosts. A watchdog on each host moves the floating VNIs.](images/08-chassis-cluster.drawio.svg)

The diagram shows the design. Callout 1 is the public address range with its ingress route. Callout 2 is the pair of floating VNIs that sit on the primary host. Callout 3 is the pair of hosts that form one cluster. Callout 4 is the VXLAN tunnels that carry the control and fabric links. Callout 5 is the watchdog that calls the VPC API. [Download the editable diagram](images/08-chassis-cluster.drawio.svg).

## Terms used in this page

- **Chassis cluster:** a Junos feature that joins two SRX or vSRX nodes into one logical device. IBM's Classic vSRX offers it as a high availability cluster [IBM: About IBM Cloud Juniper vSRX](https://cloud.ibm.com/docs/vsrx?topic=vsrx-about-ibm-cloud-juniper-vsrx).
- **Control link and fabric link:** the two links between the cluster nodes in a chassis cluster. Their requirements are in Juniper's chassis cluster guide.
- **reth interface:** a redundant Ethernet interface of a chassis cluster. Juniper's chassis cluster guide defines it.
- **VXLAN:** a tunnel protocol that carries Layer 2 frames over a routed network.
- **Watchdog:** a process on each host, outside the vSRX VM, that checks health and calls the VPC API (page 9).

## What the IBM documentation supports

A VNI can detach from a bare metal server and attach to a new network attachment on another bare metal server. Its IPs, security groups, IP spoofing and infrastructure NAT settings, and its floating IPs, stay with it [IBM: About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about). IBM says that moving a VNI reduces failover to seconds because routes do not change [IBM: About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about).

So the design keeps the route next hops constant. An egress route names the trust VNI address, and an ingress route from the public address range names the untrust VNI address ([IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes); [IBM: Getting started with public address ranges](https://cloud.ibm.com/docs/vpc?topic=vpc-about-par)). A watchdog moves the two VNIs between the hosts through the VPC API, and does not edit routes.

Page 6 describes a second mechanism: a floating VLAN interface follows a GARP or RARP [IBM: Managing network interfaces for bare metal servers on VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers). This design uses the API move because the cluster, not a GARP, decides which host is primary. Whether the API move or the float is faster is not stated in the cited pages.

## What you must read in Juniper's documentation

Juniper's chassis cluster guide and its page on cluster provisioning for KVM are in the list at the end of the page. Read them for these items before you build:

- the requirements of the control link and the fabric link, including whether they need Layer 2 adjacency between the nodes;
- how reth interfaces map to the vSRX interfaces and VPC VLAN interfaces;
- which interface names the second node uses;
- how the cluster behaves when a reth child link has no VPC attachment on the standby host.

The design carries the control and fabric links in VXLAN tunnels between the two hosts, with one VPC subnet per link as the underlay. No page cited here states that this is needed or that it works.

## Design requirements

| Requirement ID | Design requirement | Justification | Implication |
|---|---|---|---|
| `VSX-CC-REQD-001` | Place both bare metal hosts in the same zone. | - A VNI lives in one subnet, and so in one zone. [IBM: About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about) | A zone failure takes down both nodes. |
| `VSX-CC-REQD-002` | Keep the route next hops constant by using floating VNIs for the untrust and trust addresses. | - A VNI keeps its IPs when it changes target. [IBM: About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about) | The VNIs need `auto_delete` set to false if the hosts can be deleted, and IP spoofing allowed. |
| `VSX-CC-REQD-003` | Move the VNIs between hosts with the VPC API: detach, then attach to a new network attachment. | - IBM allows reattaching a detached VNI to a new network attachment on a bare metal server. [IBM: About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about) | A short outage while the attachment moves. The cited pages give no duration. |
| `VSX-CC-REQD-004` | Check Juniper's chassis cluster requirements for the control and fabric links before choosing VXLAN tunnels. | - This page takes no fact from Juniper's chassis cluster pages. | The link design may change after reading them. |
| `VSX-CC-REQD-005` | Confirm Juniper's support for a vSRX chassis cluster on VPC bare metal with KVM. | - IBM documents a vSRX cluster for Classic only. [IBM: About IBM Cloud Juniper vSRX](https://cloud.ibm.com/docs/vsrx?topic=vsrx-about-ibm-cloud-juniper-vsrx) | The design may be unsupported. |

*Table 1: Design requirements for a same-zone chassis cluster.*

## Next steps

[Design a watchdog that updates VPC routes for vSRX failover](09-design-a-watchdog-that-updates-vpc-routes-for-a-vsrx-failover.md) describes the process that both pages 7 and 8 rely on.

## Where these come from

- About virtual network interfaces: [https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- Managing network interfaces for bare metal servers on VPC: [https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers](https://cloud.ibm.com/docs/vpc?topic=vpc-managing-nic-for-bare-metal-servers)
- About routing tables and routes: [https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes)
- Getting started with public address ranges: [https://cloud.ibm.com/docs/vpc?topic=vpc-about-par](https://cloud.ibm.com/docs/vpc?topic=vpc-about-par)
- About IBM Cloud Juniper vSRX (Classic): [https://cloud.ibm.com/docs/vsrx?topic=vsrx-about-ibm-cloud-juniper-vsrx](https://cloud.ibm.com/docs/vsrx?topic=vsrx-about-ibm-cloud-juniper-vsrx)
- Chassis Cluster User Guide for SRX Series, Juniper: [https://www.juniper.net/documentation/us/en/software/junos/chassis-cluster-security-devices/index.html](https://www.juniper.net/documentation/us/en/software/junos/chassis-cluster-security-devices/index.html)
- vSRX cluster staging and provisioning for KVM, Juniper: [https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-cluster-stage-provisioning-kvm.html](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-cluster-stage-provisioning-kvm.html)
