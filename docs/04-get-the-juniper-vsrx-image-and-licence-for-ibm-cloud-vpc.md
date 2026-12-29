# Get the Juniper vSRX image and licence for IBM Cloud VPC

<!-- evidence: cited -->

Find where the image for each vSRX pattern comes from, which sizes Juniper's KVM page uses, and which Juniper pages hold the licence and download terms.

By the end of this page you will know:

- which image the catalog VNF pattern uses and which the bare metal pattern needs;
- the VM size in Juniper's KVM installation example;
- which questions Juniper's licensing documentation must answer before you build.

This page is a cited design. Everything on it comes from IBM or Juniper documentation listed at the end, and none was tested.

![Two sources feed the designs. The Juniper support download portal supplies the qcow2 image for the vSRX VM on bare metal. The IBM Cloud catalog supplies the image for the VNF on a virtual server. The Juniper licensing portal supplies the licence for both.](images/04-downloads-and-licences.drawio.svg)

The diagram shows where each item comes from. Callout 1 is the image download from Juniper. Callout 2 is the licence from Juniper. Callout 3 is the image that the catalog tile uses. Callout 4 is the virtual server pattern. Callout 5 is the bare metal pattern. [Download the editable diagram](images/04-downloads-and-licences.drawio.svg).

## Terms used in this page

- **QCOW2:** the disk image format that KVM uses. Juniper distributes the vSRX for KVM as a QCOW2 file [Juniper: Installing vSRX on KVM](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html).
- **Catalog tile:** an entry in the IBM Cloud catalog that deploys a product with Schematics.
- **BYOL (bring your own licence):** you obtain the product licence from the vendor.

## Where the image comes from

For the virtual server pattern, the catalog tile supplies the image. IBM lists the Juniper vSRX among the VNF catalog offerings [IBM: Deploying a VNF](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf). Read the tile's page in the IBM Cloud catalog to see which Junos release each region uses. This page does not give that list.

For the bare metal pattern, you download the vSRX QCOW2 image from Juniper's software download site [Juniper: Installing vSRX on KVM](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html). Check which Juniper account or entitlement the download needs on the download page.

## VM size in Juniper's example

Juniper's KVM installation page creates a vSRX VM with 4096 MB of memory, 2 vCPUs and a disk of up to 16 GB. The first network interface of the VM is `fxp0`, the management interface [Juniper: Installing vSRX on KVM](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html). The page does not state a minimum disk size. Check Juniper's vSRX release notes for the sizes of the release that you install.

## Licences

Check these points in Juniper's licensing documentation before you build, because no IBM page answers them:

- which licence type each feature of the vSRX needs;
- what each vSRX instance in a two-node design requires;
- what the serial number or identifier is that the licence binds to;
- what stops working when a licence expires.

Juniper's licensing user guide is in the list at the end of the page.

## Design requirements

| Requirement ID | Design requirement | Justification | Implication |
|---|---|---|---|
| `VSX-LIC-REQD-001` | Take the image for the bare metal pattern from Juniper's software download site. | - Juniper's KVM installation page names that site as the source of the QCOW2 image. [Juniper: Installing vSRX on KVM](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html) | You track the image release yourself. |
| `VSX-LIC-REQD-002` | Settle the licence terms with Juniper before building a two-node design. | - IBM's documentation does not describe the licence terms of the vSRX VNF. | The cost of a design depends on terms outside IBM's documentation. |

*Table 1: Design requirements for images and licences.*

## Next steps

[Plan VPC bare metal networking for a vSRX VM](05-plan-vpc-bare-metal-networking-for-a-vsrx-vm.md) starts the bare metal designs.

## Where these come from

- Deploying a VNF: [https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf](https://cloud.ibm.com/docs/vpc?topic=vpc-deploy-vnf)
- Installing vSRX on KVM, Juniper: [https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html)
- Juniper vSRX software downloads: [https://support.juniper.net/support/downloads/?p=vsrx3](https://support.juniper.net/support/downloads/?p=vsrx3)
- Juniper licensing user guide: [https://www.juniper.net/documentation/us/en/software/license/juniper-licensing-user-guide/juniper-licensing-user-guide.pdf](https://www.juniper.net/documentation/us/en/software/license/juniper-licensing-user-guide/juniper-licensing-user-guide.pdf)
