# Choose a Juniper vSRX deployment on IBM Cloud VPC

<!-- evidence: cited -->

Compare the Classic and VPC Juniper vSRX offerings on IBM Cloud, and the two VPC patterns: a catalog VNF on virtual servers or a vSRX VM in KVM on bare metal.

By the end of this page you will know:

- which vSRX offering each IBM Cloud documentation page describes;
- what a virtual network function (VNF) is in IBM Cloud VPC;
- which pages of this section cover each VPC pattern.

This page describes designs from IBM and Juniper documentation. None of the designs in this section was built or run, so the pages state what the documentation says and cite it.

![Two Juniper vSRX offerings: the Classic gateway appliance on Classic bare metal, and in VPC either a catalog VNF on a virtual server or a KVM host on bare metal with a vSRX VM that you install from an image you download.](images/01-choose-a-deployment.drawio.svg)

The diagram shows the three vSRX options. Callout 1 is the Classic offering, which this section does not cover. Callout 2 is the catalog tile that Schematics deploys. Callout 3 is the VPC virtual server that results. Callout 4 is the bare metal pattern. Callout 5 is the image that the bare metal pattern needs from Juniper. [Download the editable diagram](images/01-choose-a-deployment.drawio.svg).

## Terms used in this page

- **VNF (virtual network function):** a network service such as a router, firewall or load balancer that runs as a virtual machine on standard servers instead of on dedicated hardware [IBM: About virtual network functions over VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf).
- **vSRX:** Juniper's virtual firewall, which runs Junos OS.
- **BYOL (bring your own licence):** a model where you obtain the software licence from the vendor yourself.
- **KVM:** the Linux hypervisor that runs the vSRX VM on a bare metal host in the bare metal pattern.
- **Schematics:** IBM Cloud's Terraform service. The catalog tile runs through it.

## The two vSRX offerings

IBM documents the Classic vSRX in its own product docs. It is a Gateway Appliance on a Classic bare metal server, offered as stand-alone or as a high availability cluster. Associating a VLAN with the appliance trunks that VLAN and its subnets to the vSRX [IBM: About IBM Cloud Juniper vSRX](https://cloud.ibm.com/docs/vsrx?topic=vsrx-about-ibm-cloud-juniper-vsrx).

The VPC vSRX is a different offering. It is a VNF, a vendor image that runs as a virtual machine in your VPC and works with the IBM software-defined networking controller [IBM: About virtual network functions over VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf). IBM lists "Juniper vSRX" among the VNF offerings in the VPC catalog [IBM: Deploying a VNF](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf). The rest of this section covers VPC only.

## The VPC patterns

| Pattern | Where the vSRX runs | How it is deployed | Pages |
|---|---|---|---|
| Catalog VNF | VPC virtual server | The catalog tile, which uses Schematics [IBM: About virtual network functions over VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf) | 2 and 3 |
| vSRX in KVM | A VM on a VPC bare metal server | You install KVM and the vSRX image yourself [Juniper: Installing vSRX on KVM](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html) | 5 to 9 |

*Table 1: The two VPC patterns of a Juniper vSRX.*

For the catalog VNF, IBM documents high availability with a network load balancer (NLB) in routing mode [IBM: About HA VNF deployments](https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf-ha). For the bare metal pattern, no IBM page describes a vSRX design, and Juniper documents its multinode high availability (MNHA) for vSRX on KVM and VMware ESXi in private clouds and on AWS in public cloud, and publishes an Azure example [Juniper: MNHA in Azure Cloud](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/example/mnha-azure-configure.html). The page that lists the supported platforms does not name IBM Cloud [Juniper: MNHA support for vSRX instances](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/multinode-high-availability-vsrx-instances.html). Pages 6 to 9 therefore describe designs assembled from separate IBM and Juniper facts, and say where a fact is missing.

## Design requirements

| Requirement ID | Design requirement | Justification | Implication |
|---|---|---|---|
| `VSX-DEP-REQD-001` | Treat the Classic Gateway Appliance and the VPC vSRX as two separate offerings, and use only VPC documentation for a VPC design. | - IBM documents the Classic vSRX as a Gateway Appliance that receives trunked VLANs. [IBM: About IBM Cloud Juniper vSRX](https://cloud.ibm.com/docs/vsrx?topic=vsrx-about-ibm-cloud-juniper-vsrx)<br>- IBM documents VPC VNFs as virtual machines that work with the VPC SDN controller. [IBM: About virtual network functions over VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf) | A Classic procedure does not apply to VPC. |
| `VSX-DEP-REQD-002` | For the bare metal pattern, install KVM on the host and create the vSRX VM from an image that you download from Juniper. | - Juniper's KVM installation page says to download the vSRX QCOW2 image from the Juniper software download site. [Juniper: Installing vSRX on KVM](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html) | You manage the host operating system, KVM and the image version. |

*Table 2: Design requirements for choosing a deployment.*

## Next steps

Read [page 2](02-design-the-network-for-a-vsrx-vnf-on-a-vpc-server.md) for the network design of the catalog VNF.

## Where these come from

- About virtual network functions over VPC: [https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf](https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf)
- Deploying a VNF: [https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf)
- About HA VNF deployments: [https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf-ha](https://cloud.ibm.com/docs/vpc?topic=vpc-about-vnf-ha)
- About IBM Cloud Juniper vSRX (Classic): [https://cloud.ibm.com/docs/vsrx?topic=vsrx-about-ibm-cloud-juniper-vsrx](https://cloud.ibm.com/docs/vsrx?topic=vsrx-about-ibm-cloud-juniper-vsrx)
- Installing vSRX on KVM: [https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html)
- MNHA support for vSRX instances, Juniper: [https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/multinode-high-availability-vsrx-instances.html](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/concept/multinode-high-availability-vsrx-instances.html)
- MNHA in Azure Cloud, Juniper: [https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/example/mnha-azure-configure.html](https://www.juniper.net/documentation/us/en/software/junos/high-availability/topics/example/mnha-azure-configure.html)
