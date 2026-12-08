**English** | [日本語](2026-aws-outposts-stateful-firewall-ecmp.ja.md)

# AWS Outposts ECMP and stateful firewall session handling

## Overview

- AWS describes an Outposts rack whose local gateway uses two equal-cost BGP paths. ECMP can put a flow’s return traffic on a different uplink from its forward traffic. A firewall that ties session state to one interface or security zone can drop those replies even when both links and BGP sessions are healthy.
- Keep equal-cost, active/active uplinks in steady state. The Outposts guide says traffic shifts for network-device maintenance depend on equal prefixes and attributes from the customer side. A permanently preferred uplink trades the firewall symptom for a maintenance problem.
- AWS gives three options that preserve inspection: use one firewall with session tracking across the two interfaces, share session state in a firewall cluster that handles asymmetric flows, or insert a redundant routing layer that keeps ECMP on the Outposts side and presents a symmetric path to the firewall.

## Six practical points

- Confirm that the failing traffic uses the local gateway. AWS’s example covers Direct VPC routing and customer-owned IP (CoIP) modes.
- Compare working and failing flows by their forward and return interfaces. Check captures and firewall session/drop logs rather than relying on BGP status alone.
- Keep the BGP advertisements equal in steady state. Use traffic shifts for scheduled maintenance, not permanent single-link operation.
- With same-zone interfaces or clustered firewalls, confirm the vendor’s behavior for session state, NAT, and the inspection features you actually enable.
- If using a routing layer, verify that firewall-facing symmetry survives a router failover and does not add a single point of failure.
- Under controlled maintenance, check long-lived sessions during uplink and firewall failover while confirming that stateful inspection remains active.

## Sources and verification scope

- Reviewed on 2026-12-09 JST. Compared the AWS article’s example topologies with the user guide and high-availability whitepaper. Did not capture live traffic, reproduce drops, or test vendor-specific failover.
- [AWS Compute Blog, 2026-12-07](https://aws.amazon.com/blogs/compute/keeping-aws-outposts-and-your-stateful-firewall-on-the-same-page/) and [submitted Japanese-region URL](https://aws.amazon.com/jp/blogs/compute/keeping-aws-outposts-and-your-stateful-firewall-on-the-same-page/).
- [Outposts local network connectivity guide](https://docs.aws.amazon.com/outposts/latest/userguide/local-rack.html) and [AWS high-availability whitepaper on network attachment](https://docs.aws.amazon.com/whitepapers/latest/aws-outposts-high-availability-design/network-attachment.html).

## What the evidence supports

The symptom is consistent with a mismatch between per-flow routing and how a firewall associates packets with existing state. It does not show that the second uplink is faulty, that every firewall will drop those packets, or that a proposed design preserves every session during failover.
