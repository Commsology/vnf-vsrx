# Juniper vSRX designs on IBM Cloud VPC

This repository holds nine design pages for running a Juniper vSRX as a network function on IBM Cloud VPC. They cover a virtual server pattern behind a network load balancer, and a vSRX VM in KVM on VPC bare metal in three high availability forms (same-zone MNHA pair, cross-zone MNHA pair and same-zone chassis cluster). They also cover how to get the image and licence, and a watchdog that updates VPC routes after a failover.

It is not an IBM product and not a Juniper product. IBM and Juniper do not support it.

## Status

These are cited designs. Each fact comes from an IBM or Juniper page that the design page lists. No design was built or tested, so treat every design as a proposal to check in your own account. The pages were written in December 2026, and their links were checked on 28 December 2026. The repository contains documentation only. It has no code to build or install.

## Requirements

You need a web browser or a Markdown viewer. To follow a design you need an IBM Cloud account with VPC, and your own Juniper vSRX image and licence. Juniper images, licence keys and Junos configurations are not in this repository.

## Read the pages

Start at [docs/README.md](docs/README.md). It gives the reading order. The diagrams in `docs/images` are editable draw.io SVG files.

The same pages are on the site: https://www.commsology.com/guides/vnf-vsrx/

## Contributions

Pull requests are not accepted. This repository is published from a private source, and the next publish replaces its contents. Use the site to get in touch.

## Licence

Apache-2.0. See [LICENSE](LICENSE).
