# Design a watchdog that updates VPC routes for vSRX failover

<!-- evidence: cited -->

Plan a process on each bare metal host that checks the vSRX VM, gets an IAM token from the metadata service, and changes a VPC route when a node fails.

By the end of this page you will know:

- why VPC needs a process outside the vSRX to change routes after a failure;
- how a bare metal host gets an IAM token without a stored API key;
- which design requirements apply, and which steps the cited pages do not cover.

This page is a cited design. Every fact comes from IBM documentation listed at the end. Nothing was built or tested. It contains no code, because no code was run.

![Each of two bare metal hosts runs a vSRX VM and a watchdog. The watchdog on host 1 gets an identity token from the metadata service, calls the VPC API to update a custom route, and checks the peer host. The route's next hop is the surviving node.](images/09-failover-watchdog.drawio.svg)

The diagram shows the design. Callout 1 is the watchdog on each host, outside the vSRX VM. Callout 2 is the metadata service with a trusted profile. Callout 3 is the VPC API. Callout 4 is the custom route whose next hop changes. [Download the editable diagram](images/09-failover-watchdog.drawio.svg).

## Terms used in this page

- **Watchdog:** a process that runs on the host operating system, so that it keeps running if the vSRX VM stops.
- **Metadata service:** an IBM Cloud service that a bare metal server calls from inside to get its identity token. It is disabled by default [IBM: Using the metadata service for bare metal servers](https://cloud.ibm.com/docs/vpc?topic=vpc-get-metadata-bare-metal).
- **Trusted profile:** an IAM identity that a compute resource can assume, so that applications on it call IBM Cloud services without stored API keys [IBM: Using the metadata service for bare metal servers](https://cloud.ibm.com/docs/vpc?topic=vpc-get-metadata-bare-metal).
- **IAM token:** the bearer token for IBM Cloud API calls.

## Why a process must change the route

IBM states that reachability of a custom route's next hop is not a factor in whether VPC uses the route [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes). VPC does not move traffic to a standby next hop when the active one stops. Something must change or remove the route.

The watchdog runs on the host operating system. A process inside the vSRX VM stops when the VM stops.

The chassis cluster design on page 8 uses the same watchdog, but moves two VNIs through the VPC API instead of changing a route. The token exchange in the next section is the same for both.

## Getting a token on a bare metal host

IBM documents two calls for a bare metal server:

1. A `PUT` to the metadata service's `identity/v1/token` path returns a bare metal server identity access token. The default lifetime is 5 minutes, and you can set 5 seconds to 1 hour.
2. A `POST` to `identity/v1/iam_tokens` with the identity token and the trusted profile ID returns an IAM token that you can reuse [IBM: Using the metadata service for bare metal servers](https://cloud.ibm.com/docs/vpc?topic=vpc-get-metadata-bare-metal).

The metadata service address in IBM's page is `api.metadata.cloud.ibm.com`, and the examples use API version 2025-06-30. IBM says the older IAM API for this exchange is being deprecated. Take the address, paths and version from the IBM page, not from older notes.

The IAM token is then used to call the VPC API [IBM: Using the metadata service for bare metal servers](https://cloud.ibm.com/docs/vpc?topic=vpc-get-metadata-bare-metal). The route-update operation is in the VPC API reference. This page does not give its request, because no cited page shows one that was run.

## What to check before building

- Which IAM role a trusted profile needs to update custom routes. The cited pages do not list it. Check the VPC IAM roles and actions page.
- How the watchdog checks the vSRX VM, the peer host and the paths. The cited pages do not describe checks.
- How two watchdogs avoid both changing the same route. Check the route's current next hop before changing it, and confirm that the peer is healthy. These are design steps, not IBM statements.

## Design requirements

| Requirement ID | Design requirement | Justification | Implication |
|---|---|---|---|
| `VSX-WD-REQD-001` | Run the watchdog on the bare metal host, outside the vSRX VM. | - VPC does not use next hop reachability when it selects a route. [IBM: About routing tables and routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes) | Each host needs the watchdog installed and monitored. |
| `VSX-WD-REQD-002` | Authenticate with a trusted profile and the bare metal metadata service, with no stored API key. | - IBM documents the token exchange for bare metal servers and trusted profiles. [IBM: Using the metadata service for bare metal servers](https://cloud.ibm.com/docs/vpc?topic=vpc-get-metadata-bare-metal) | The metadata service must be enabled, and each host linked to the profile. |
| `VSX-WD-REQD-003` | Refresh the IAM token before it expires. | - The token has a stated lifetime. [IBM: Using the metadata service for bare metal servers](https://cloud.ibm.com/docs/vpc?topic=vpc-get-metadata-bare-metal) | The watchdog stores a token in memory and renews it. |
| `VSX-WD-REQD-004` | Read the route's current next hop before changing it. | - Two watchdogs can act on the same route. | One extra API call per change. |
| `VSX-WD-REQD-005` | Take the metadata address, paths and API version from IBM's current page. | - IBM says the older IAM token API is being deprecated. [IBM: Using the metadata service for bare metal servers](https://cloud.ibm.com/docs/vpc?topic=vpc-get-metadata-bare-metal) | The configuration changes when IBM changes the page. |

*Table 1: Design requirements for the failover watchdog.*

## Next steps

Return to the [landing page](README.md) for the reading order of this section.

## Where these come from

- Using the metadata service for bare metal servers: [https://cloud.ibm.com/docs/vpc?topic=vpc-get-metadata-bare-metal](https://cloud.ibm.com/docs/vpc?topic=vpc-get-metadata-bare-metal)
- About routing tables and routes: [https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes)
