# Design a cross-zone MNHA pair for a vSRX on bare metal

<!-- evidence: cited -->

Plan two Juniper vSRX VMs on VPC bare metal servers in two zones, with a public address range and ingress route in each zone, and see what VPC does on failure.

By the end of this page you will know:

- why each zone needs its own public address range, ingress route and VNIs;
- why route priority is not a failover mechanism in VPC;
- which design requirements apply, and what each one costs.

This page is a cited design. Every fact comes from IBM or Juniper documentation listed at the end. Nothing was built or tested. The Juniper support limits on page 6 apply here too.

![Two zones each hold a public address range with an ingress route, an untrust VNI and a bare metal server that runs a Juniper vSRX node. The MNHA link crosses between the two servers.](images/07-cross-zone-mnha.drawio.svg)

The diagram shows the design. Callout 1 is the public address range and ingress route in each zone. Callout 2 is the untrust VNI in each zone. The trust VNI and the egress route are not drawn. Callout 3 is the bare metal host in each zone, with the MNHA link that crosses zones. [Download the editable diagram](images/07-cross-zone-mnha.drawio.svg).

## Terms used in this page

- **MNHA, SRG, ICL:** defined on page 6.
- **Route priority:** a value from 0 to 4 on a VPC route. The default is 2. It matters only between routes with the same destination [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).
- **ECMP (equal-cost multi-path):** VPC spreads traffic over two routes that have the same destination and priority [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).
- **System-implicit routing table:** the table VPC fills automatically. VPC uses it when no custom route matches [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).

## What a zone limits

A public address range binds to one zone [IBM: Planning considerations for public address ranges](https://cloud.ibm.com/docs/vpc?topic=vpc-par-planning). An ingress route's next hop must be an address on an interface in the route's zone [IBM: Getting started with public address ranges](https://cloud.ibm.com/docs/vpc?topic=vpc-about-par). So a design with two zones has two ranges, and each range's ingress route points at the node in its own zone.

A VNI lives in one subnet and so in one zone. A VNI cannot move to the server in the other zone. Every VNI in this design stays on the host in its zone.

An egress route's next hop can be in another zone [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes). An ingress route's cannot.

## What route priority does

IBM states that priority is considered only between routes with the exact same destination, and that VPC does not use reachability of the next hop to decide whether a route is used. VPC does not guarantee delivery to an unreachable next hop [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes). The backup route is chosen when the selected route is removed [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).

So two default routes with different priorities and next hops in two zones do not fail over by themselves. Something must remove or change the route when a node fails. Page 9 describes a watchdog for that.

For routes that are advertised to Transit Gateway or Direct Link with next hops in the same zone, the route with the higher priority is primary and the other is backup. When the next hops are in different zones, the Transit Gateway or Direct Link router chooses the oldest advertised route [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes).

## What each zone does when a node fails

The system-implicit table in a zone holds routes to that zone's interfaces. Ingress traffic that matches no custom route continues with that table. A default route with action `drop` prevents that [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes). Add one to each zone's ingress table, so that traffic cannot reach a server in the zone without passing the vSRX.

Which range clients use after a zone failure is a decision outside the cited documentation. IBM's pages say nothing about DNS failover for public address ranges.

## Design requirements

| Requirement ID | Design requirement | Justification | Implication |
|---|---|---|---|
| `VSX-MNHA-REQD-101` | Place one bare metal host in each of two zones. | - A zone has its own interfaces and its own ingress routes. [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes) | A zone failure takes down only that host. |
| `VSX-MNHA-REQD-102` | Reserve one public address range per zone and give each an ingress route to the VNI in its own zone. | - A range binds to one zone. [IBM: Planning considerations for public address ranges](https://cloud.ibm.com/docs/vpc?topic=vpc-par-planning)<br>- An ingress next hop must be in the route's zone. [IBM: Getting started with public address ranges](https://cloud.ibm.com/docs/vpc?topic=vpc-about-par) | Two public prefixes to manage. Clients need a way to choose between them. |
| `VSX-MNHA-REQD-103` | Create separate fixed VNIs in each zone's subnets. | - A VNI lives in one subnet. [IBM: About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about) | A VNI cannot take over from the node in the other zone. |
| `VSX-MNHA-REQD-104` | Do not use route priority as the failover mechanism. | - Priority applies only to the same destination, and next hop reachability is not considered. [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes) | A watchdog or similar automation must change routes (page 9). |
| `VSX-MNHA-REQD-105` | Add a `drop` default route to each zone's ingress routing table. | - Without a match, ingress traffic uses the zone's system table. [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes) | Unmatched ingress traffic is dropped. |
| `VSX-MNHA-REQD-106` | Carry the ICL between the zones over each zone's link subnet, and encrypt it. | - VPC subnets are zone-bound, and the system table holds routes to subnets in other zones. [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes)<br>- Juniper requires IPsec on the ICL. [Juniper: MNHA overview](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/mnha-overview.html) | One link subnet per zone. Latency across zones is not stated by the cited pages. |
| `VSX-MNHA-REQD-107` | Check Juniper's rule for a loopback-bound ICL before choosing a one-path or two-path link. | - On AWS, Juniper requires loopback communication over two or more physical interfaces. [Juniper: MNHA in AWS deployments](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/topic-map/mnha-support-for-vsrx.html) | The IBM equivalent is not documented. |

*Table 1: Design requirements for a cross-zone MNHA pair.*

## Next steps

[Design a chassis cluster for a vSRX on bare metal](08-design-a-same-zone-chassis-cluster-for-a-vsrx-on-bare-metal.md) describes the third design.

## Where these come from

- About routing tables and routes: [https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes)
- Getting started with public address ranges: [https://cloud.ibm.com/docs/vpc?topic=vpc-about-par](https://cloud.ibm.com/docs/vpc?topic=vpc-about-par)
- Planning considerations for public address ranges: [https://cloud.ibm.com/docs/vpc?topic=vpc-par-planning](https://cloud.ibm.com/docs/vpc?topic=vpc-par-planning)
- About virtual network interfaces: [https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- MNHA overview, Juniper: [https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/mnha-overview.html](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/mnha-overview.html)
- MNHA in AWS deployments, Juniper: [https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/topic-map/mnha-support-for-vsrx.html](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/topic-map/mnha-support-for-vsrx.html)
