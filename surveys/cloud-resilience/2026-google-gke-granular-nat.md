**English** | [日本語](2026-google-gke-granular-nat.ja.md)

# GKE Granular NAT and namespace-level egress

## Overview

- Google Cloud announced a preview of GKE Granular NAT on December 14, 2026. It assigns outbound identity by Kubernetes namespace on eligible Standard and Autopilot clusters. Matching traffic can use a dedicated public NAT IP or a private NAT subnet.
- A CloudNATGateway describes the Cloud NAT gateway and a TrafficSelector matches namespaces and destination CIDRs. GKE Dataplane V2 translates matching Pod traffic on the node before Cloud NAT applies the final translation. The preview operates at namespace granularity.

## Six practical points

- Verify a VPC-native cluster, Dataplane V2, and GKE version 1.37.1-gke.2611000 or later.
- Map each namespace and destination CIDR to the source IP or private subnet expected by the receiver.
- Check routes and firewall policy, including the link-local translation range where custom rules require it.
- Check Shared VPC permissions and the 128-rule gateway limit when sizing the deployment.
- Reserve a maintenance window for existing clusters. The preview guide says enabling the feature recreates all node pools.
- Check the observed source IP for matched and unmatched traffic after a test Pod is rescheduled.

## What remains unverified

- The blog shows public NAT with distinct namespace egress addresses and documents private NAT as an option. Throughput, failover, and availability during migration were not measured here.
- Private NAT in the guide covers supported NCC or hybrid connectivity. Intra-VPC and peered subnet destinations are excluded from the documented TrafficSelector use. Source IP allocation leaves access control and authentication to their own policies.

## Sources and verification scope

- Read the December 14 launch and cross-checked requirements, limits, traffic selection, and upgrade impact in the official documentation on December 16, 2026 JST. No cluster was changed. [Launch](https://cloud.google.com/blog/products/networking/gke-granular-nat) · [Concepts](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-granular-nat) · [Configuration](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/configure-granular-nat)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
