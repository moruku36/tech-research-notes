**English** | [日本語](2026-g-gen-wiz-cnapp-scc-transition.ja.md)

# G-gen’s Wiz guide and the Security Command Center transition

## Overview

G-gen’s Wiz guide, published October 14 and updated December 18, 2026, explains how Wiz Code covers development and CI/CD, Wiz Cloud assesses cloud posture, and Wiz Defend combines telemetry for detection and response. All three use the Security Graph to relate findings to cloud assets. Google completed its acquisition of Wiz on March 11, 2026 and said it would retain the brand and multicloud support. The guide’s most time-sensitive point is the retirement of Security Command Center (SCC) Enterprise. [G-gen guide](https://blog.g-gen.co.jp/entry/wiz-explained) · [Google acquisition announcement](https://cloud.google.com/blog/products/identity-security/google-completes-acquisition-of-wiz)

## Six practical points

1. Inventory what SCC Enterprise currently covers. Google documents a May 21, 2027 shutdown and automatic transition to Premium on or after that date. Premium covers Google Cloud. List the AWS and Azure connectors, alert routing, and compliance views your team relies on, then verify the coverage of the intended replacements. [SCC service tiers](https://docs.cloud.google.com/security-command-center/docs/service-tiers)
2. Record where snapshot scanning occurs and what roles it needs. Wiz describes cloud APIs for inventory and a workload scanner that reads disk contents from snapshots. Its hosted scanner can require permissions to create, share, and delete snapshots. Wiz also describes a customer-hosted design that scans locally and sends findings. Verify current availability, data regions, and audit records for each connector. [Wiz scanner architecture](https://www.wiz.io/blog/the-wiz-approach-to-agentless-scanning)
3. Set separate coverage targets for posture and runtime. Inventory and snapshots show what was present at scan time. Defend adds cloud and SaaS telemetry and can use an optional eBPF sensor for workload-level signals. Document which VM, Kubernetes, and managed workloads provide each signal, and measure detection delay on approved test workloads. [Wiz Defend](https://www.wiz.io/platform/wiz-defend) · [Runtime coverage](https://www.wiz.io/academy/cloud-security/runtime-cloud-security)
4. Use Security Graph findings to assign remediation. Wiz correlates findings with exposure, identity permissions, and data sensitivity. Check those inputs and confirm ownership before closing an issue. When Wiz Code links the finding to a repository, verify the mapping and confirm that the approved fix was deployed. [Wiz Cloud](https://www.wiz.io/platform/wiz-cloud) · [Wiz Code](https://www.wiz.io/platform/wiz-code)
5. Evaluate automated investigation alongside a human reviewer. Compare the evidence and disposition, retain approval for production changes, and audit any data sent through an MCP client. G-gen describes this as a phased rollout. The public materials reviewed give no independent accuracy or missed-detection figures for the operator’s environment. [G-gen guide](https://blog.g-gen.co.jp/entry/wiz-explained) · [Wiz Workflows](https://www.wiz.io/blog/introducing-wiz-workflows)
6. Request a quote using the actual mix of workloads and integrations. G-gen describes workload-based pricing with additional products. The vendor’s public page lists Wiz One, Wiz Go, and à la carte licensing and gives no unit prices. Confirm workload counting, sensor coverage, and which modules are included in the quote. [Wiz pricing](https://www.wiz.io/pricing)

## Sources and verification scope

On December 19, 2026 JST, reviewed G-gen’s sections on architecture, product coverage, automation, onboarding, and pricing, and cross-checked the public Google and Wiz documentation linked above. G-gen offers Wiz sales and implementation support. The review verifies what the sources describe. Connector permissions in a live tenant, actual coverage and detection performance, and contract pricing were not independently tested.

## Related notes

- [Multicloud security architecture](2026-multi-cloud-security-architecture.md)
- [Google’s VirusTotal and Wiz integration for AI skill scanning](2026-google-virustotal-wiz-skills-scan.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
