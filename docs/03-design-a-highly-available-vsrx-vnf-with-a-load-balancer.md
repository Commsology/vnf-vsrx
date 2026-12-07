# Design a highly available vSRX VNF with a load balancer

<!-- evidence: cited -->

Plan two Juniper vSRX VNFs behind a private network load balancer in routing mode, so that VPC sends traffic only to a vSRX that passes its health check.

By the end of this page you will know:

- how IBM documents high availability for a VNF in VPC;
- which addresses the custom routes and health checks use;
- what the health check can and cannot show;
- how a vSRX connects to VPN for VPC.

This page is a cited design. Every fact comes from IBM documentation listed at the end, and none was tested.

![In one zone, a workload server sends traffic to a private network load balancer in routing mode. The load balancer checks two Juniper vSRX VNFs and forwards to the healthy ones. A custom route names the load balancer address as next hop.](images/03-vsi-high-availability.drawio.svg)

The diagram shows the design. Callout 1 is the custom route whose next hop is the load balancer address. Callout 2 is the network load balancer (NLB) that checks each vSRX and forwards to healthy ones. Callout 3 is the pair of vSRX VNFs. [Download the editable diagram](images/03-vsi-high-availability.drawio.svg).

## Terms used in this page

- **NLB (network load balancer):** an IBM Cloud load balancer for VPC. In routing mode it forwards packets to VNF devices that pass health checks [IBM: Creating a network load balancer with routing mode](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-nlb).
- **Routing mode:** an NLB setting that supports only VNF devices as back-end targets. It is available only on a private NLB and carries TCP and UDP traffic [IBM: Creating a network load balancer with routing mode](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-nlb).
- **Health check:** a TCP or HTTP probe that the NLB sends to each VNF [IBM: Deploying a VNF](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf).
- **Transit Gateway:** an IBM Cloud service that connects VPCs and other networks.

## How IBM documents the design

IBM documents high availability for a VNF with the routing mode of the NLB. You add the VNFs to the NLB's pool, and the NLB sends traffic to the healthy ones [IBM: About HA VNF deployments](https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf-ha).

Custom routes name the NLB as next hop instead of one VNF. IBM's deployment page says the NLB runs as an active/passive cluster with two addresses, and that custom routes must use the active address [IBM: Deploying a VNF](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf). IBM's load balancer page adds that you must create an IAM service authorization so that the NLB may change custom routes when it fails over [IBM: Creating a network load balancer with routing mode](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-nlb).

The NLB changes custom routes only inside its own VPC. For traffic that arrives from a transit gateway, IBM creates an ingress route with the transit gateway as source, so that the next hop follows an NLB failover [IBM: About HA VNF deployments](https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf-ha). Routes in other VPCs are not updated automatically.

## Health checks

The VNF data interface must share one subnet with the NLB [IBM: About HA VNF deployments](https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf-ha). The NLB supports TCP and HTTP health checks [IBM: Deploying a VNF](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf). A TCP or HTTP check shows that the probed port answers. It does not show that Junos policy is correct or that a VPN tunnel is up.

The NLB's two addresses can each send probes. IBM says to configure the VNF to accept health check requests on both addresses [IBM: Deploying a VNF](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf). On a vSRX that means a Junos policy for both source addresses on the probed port.

IBM's pages do not describe session sharing between two VNFs behind an NLB. Check Juniper's documentation before you rely on open connections surviving a failover.

## Connect the vSRX to VPN for VPC

IBM documents a vSRX configuration for VPN for VPC based on Junos 23.2R1-S1. The Phase 1 settings are IKEv2 and Diffie-Hellman group 19. When the vSRX requires perfect forward secrecy (PFS) in Phase 2, create a custom IPsec policy on the VPN for VPC side, because VPN for VPC disables PFS by default [IBM: Connecting a Juniper vSRX peer](https://cloud.ibm.com/docs/vpc?topic=vpc-juniper-vsrx-config).

## Design requirements

| Requirement ID | Design requirement | Justification | Implication |
|---|---|---|---|
| `VSX-HA-REQD-001` | Deploy two vSRX VNFs behind a private NLB in routing mode. | - IBM documents VNF high availability with NLB routing mode. [IBM: About HA VNF deployments](https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf-ha)<br>- Routing mode supports only VNF back ends. [IBM: Creating a network load balancer with routing mode](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-nlb) | The NLB is private and carries TCP and UDP only. You cannot change routing mode after the NLB is created. |
| `VSX-HA-REQD-002` | Put each vSRX data interface and the NLB in one subnet. | - IBM lists this as a known limitation. [IBM: About HA VNF deployments](https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf-ha) | The design needs a subnet that holds both. |
| `VSX-HA-REQD-003` | Use the NLB's active address as the next hop in custom routes. | - The NLB is active/passive with a distinct address per node. [IBM: Deploying a VNF](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf) | Look up the address in the load balancer details. |
| `VSX-HA-REQD-004` | Create the IAM authorization that lets the NLB modify custom routes. | - The NLB changes routes when it fails over, and the authorization is required once per account. [IBM: Creating a network load balancer with routing mode](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-nlb) | Needs a user who can create IAM authorizations. |
| `VSX-HA-REQD-005` | Allow health check probes from both NLB addresses in the Junos policy. | - IBM says to accept health checks on both addresses because failovers occur. [IBM: Deploying a VNF](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf) | A policy that omits one address can fail a probe after an NLB failover. |
| `VSX-HA-REQD-006` | Add an ingress route with the transit gateway as source for traffic from other VPCs. | - The NLB updates routes only in its own VPC. [IBM: About HA VNF deployments](https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf-ha) | One route per ingress source. |

*Table 1: Design requirements for a vSRX VNF pair behind an NLB.*

## Next steps

[Get the Juniper vSRX image and licence for IBM Cloud VPC](04-get-the-juniper-vsrx-image-and-licence-for-ibm-cloud-vpc.md) lists what to obtain from Juniper.

## Where these come from

- About HA VNF deployments: [https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf-ha](https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf-ha)
- Deploying a VNF: [https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf)
- Creating a network load balancer with routing mode: [https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-nlb](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-nlb)
- Connecting a Juniper vSRX peer: [https://cloud.ibm.com/docs/vpc?topic=vpc-juniper-vsrx-config](https://cloud.ibm.com/docs/vpc?topic=vpc-juniper-vsrx-config)
