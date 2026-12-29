# Compare Juniper vSRX designs for IBM Cloud VPC

<!-- evidence: cited -->

Read these nine pages in order to compare Juniper vSRX designs on IBM Cloud VPC: a catalog VNF on virtual servers, and a vSRX VM in KVM on bare metal.

These pages are cited designs. Each fact comes from an IBM or Juniper page that the page lists. No design in this section was built or tested. The pages were written in December 2026, and their links were checked on 28 December 2026.

![Two patterns in a VPC. Pattern A is a network load balancer in routing mode in front of two Juniper vSRX VNFs on virtual servers. Pattern B is a custom route that names two bare metal servers, each running a Juniper vSRX VM in KVM.](images/README.drawio.svg)

The diagram shows both patterns. Callout 1 is the load balancer that sends traffic to healthy vSRX VNFs. Callout 2 is the pair of vSRX VNFs deployed from the IBM Cloud catalog. Callout 3 is the custom route that names the vSRX as next hop. Callout 4 is the pair of bare metal servers with vSRX VMs. [Download the editable diagram](images/README.drawio.svg).

## Terms used in this section

- **VNF (virtual network function):** a network service such as a firewall that runs as a virtual machine. Page 1 defines it.
- **MNHA (multinode high availability):** Juniper's two-node high availability feature. Page 6 defines it.
- **Design requirement:** a numbered row in a table on a page. It states one decision, why it is needed and what it costs.

## Reading order

| Page | What it covers |
|---|---|
| [1. Choose a Juniper vSRX deployment on IBM Cloud VPC](01-choose-a-vsrx-deployment-on-ibm-cloud-vpc.md) | Classic and VPC offerings, and the two VPC patterns |
| [2. Design the network for a Juniper vSRX VNF on a VPC server](02-design-the-network-for-a-vsrx-vnf-on-a-vpc-server.md) | Interfaces, IP spoofing, custom routes and zones |
| [3. Design a highly available vSRX VNF with a load balancer](03-design-a-highly-available-vsrx-vnf-with-a-load-balancer.md) | Network load balancer in routing mode, health checks, VPN |
| [4. Get the Juniper vSRX image and licence for IBM Cloud VPC](04-get-the-juniper-vsrx-image-and-licence-for-ibm-cloud-vpc.md) | Where the image and licence come from |
| [5. Plan VPC bare metal networking for a Juniper vSRX VM](05-plan-vpc-bare-metal-networking-for-a-vsrx-vm.md) | VLAN interfaces, VNIs, public address ranges, route selection |
| [6. Design a same-zone MNHA pair for a vSRX on bare metal](06-design-a-same-zone-mnha-pair-for-a-vsrx-on-bare-metal.md) | Two hosts in one zone |
| [7. Design a cross-zone MNHA pair for a vSRX on bare metal](07-design-a-cross-zone-mnha-pair-for-a-vsrx-on-bare-metal.md) | Two hosts in two zones |
| [8. Design a chassis cluster for a vSRX on bare metal](08-design-a-same-zone-chassis-cluster-for-a-vsrx-on-bare-metal.md) | Chassis cluster with floating VNIs |
| [9. Design a watchdog that updates VPC routes for vSRX failover](09-design-a-watchdog-that-updates-vpc-routes-for-a-vsrx-failover.md) | Process that changes routes after a failure |

*Table 1: Pages of the vSRX design series.*

## Next steps

Start with [page 1](01-choose-a-vsrx-deployment-on-ibm-cloud-vpc.md).

## Where these come from

Each page ends with the IBM and Juniper pages it cites.
