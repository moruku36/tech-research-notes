[日本語](README.ja.md) | **English**

# Cloud resilience and SRE

Papers on fault injection, recovery decisions, safety and experiment coordination.

## Added 2027-01-01

- [Choosing a ticket for SRE Kaigi 2027](2027-sre-kaigi-tickets.md) — The February 20 event in Nakano offers a free hall-only stream and separate childcare registration.

## Added 2026-12-30

- [How GitHub separates zone replication from query forwarding in internal DNS](2026-github-dns-excelsior.md) — Trace how Excelsior serves local records and what must happen before a new zone becomes reachable.

## Added 2026-12-27

- [Where Azure SRE Agent sends incident context for inference](2026-azure-sre-agent-inference.md) — Check Anthropic EU settings, European routing for OpenAI Direct and the scope of the token surcharge.

## Added 2026-12-21

- [Cost visibility and permissions in the Azure SRE Agent FinOps plugin](2026-azure-sre-agent-finops-plugin.md) — Microsoft alpha and public implementation. Dashboard and alert scope, viewer access, updates, and cleanup.

## Added 2026-12-16

- [GKE Granular NAT and namespace-level egress](2026-google-gke-granular-nat.md) — Google Cloud preview and configuration guide. Source IP selection, routing prerequisites, and node-pool recreation.

## Added 2026-12-09

- [AWS Outposts ECMP and stateful firewall session handling](2026-aws-outposts-stateful-firewall-ecmp.md) — AWS guidance. Asymmetric return paths, session state, and uplink maintenance.
- [Mercari’s SRE Agent for alert triage and incident response](2026-mercari-sre-agent-alert-incident.md) — SRE Meetup slides. Two response paths, out-of-agent escalation, scoped tools, and unmeasured outcomes.

## Added 2026-12-07

- [Azure datacenter networking and failure boundaries](2026-azure-datacenter-network-evolution.md) — Zenn and primary sources. OneWAN, availability zones, host and switch offloads, and evidence boundaries.

## Added 2026-12-01

- [Practicing failover during ordinary deployments](2026-cane-failover-in-regular-operations.md) — Practitioner article. Standby drift, surviving capacity, and failure detection tests.

## Added 2026-11-28

- [Amazon Cognito Plus: the 99.99% availability SLA and application monitoring](2026-aws-cognito-plus-availability-sla.md) — AWS Security Blog and SLA. Regional measurement, historical aggregation, and application-level availability.

## Added 2026-11-22

- [HardwareDx: graph-based diagnosis and repair time in datacenters](2026-google-hardwaredx-datacenter-repair.md) — Paper v1. Machine-level production A/B, repair-time and QA definitions, and transfer scope.

## Added 2026-11-20

- [OpenAI Performance Factory: investigating and verifying regressions](2026-openai-performance-factory-regression-workflow.md) — Engineering account. Incident workflow, human release review, and backtest scope.

## Added 2026-11-19

- [AWS Emulator on WSL2: S3 and Lambda behavior](2026-aws-emulator-wsl2-s3-lambda.md) — Practitioner report. Local S3 and Lambda behavior and IAM fidelity limits.
- [AWS Well-Architected 2026: cloud foundations and workloads](2026-aws-well-architected-foundations-workloads.md) — Official guidance update. Shared controls, workload scope, and practice counts.

## Added 2026-11-17

- [Criticality-aware RAN placement: dependencies and failure impact](2026-criticality-aware-ran-placement.md) — Preprint v1. Simulated disruption gains and inconsistent active-site cost statements recorded.

## Added 2026-11-13

- [Greengrass inference for predictive maintenance](2026-greengrass-edge-predictive-maintenance.md) — Preprint v1. Measurement boundaries and numeric discrepancy recorded.
- [AWS Emulator for local application testing](2026-aws-emulator-local-testing.md) — AWS launch article. Scope and limitations checked.

## Added 2026-11-11

- [BEACON and asynchronous cloud anomaly detection](2026-beacon-cloud-anomaly-detection.md) — Preprint v1. Method and segment-level evaluation checked.

## Added 2026-11-09

- [Incident-Arena: Getting agents to the last nine of reliability](2026-incident-arena-sre-reliability.md) — Benchmark preprint v1; recovery/persistence/safety partly checked; abstract/HTML discrepancies recorded; not reproduced.

## Added October 28, 2026

- [Home servers over 25 years: virtualization to AI](2026-home-server-evolution.md) — Practitioner technology article. Primary HTML read; historical, price and productivity claims not independently verified.
- [tfdrift: severity classification for infrastructure drift](2026-tfdrift-severity-taxonomy.md) — Demo paper; text states IC2E 2026 acceptance, not independently verified. Primary HTML body and Table I checked; code not run. Search index date August 20 differs from HTML header August 17.

- [Cloud Computing & DevOps: Research Insights 2025–2026](2026-cloud-devops-research-insights.md) — Research report / technical article reading note. Partially reviewed; no reproduction.

- [SequenceFI: Non-intrusive Temporal Fault Injection for Microservice Systems](2026-sequencefi.md) — Primary sources partially checked; seven-line practical reading, comparison, limitations, and unexecuted check plan.

- [Adaptive Ephemeral Chaos Infrastructure for Resilience Validation in AWS Multi-Account Environments](2026-adaptive-ephemeral-chaos-infrastructure.md) ([publisher PDF](https://ijetcsit.org/index.php/ijetcsit/article/view/654/593), 2026) — AWS cross-account experiment and recovery design. Full PDF checked; Section 8 proposes future evaluation without measured results. Code and reproduction unverified. No multi-cloud or autonomous LLM SRE validation.

[Survey index](../README.md) | [Repository README](../../README.md)

- [AI-Generated Terraform in 2026: Benchmarks, Failure Modes, Guardrails](2026-ai-generated-terraform-guardrails.md) — Ajay Kumar, 2026-10-20, technical article; key sections checked; not reproduced.


- [Manufacturing ML pipeline on AWS](2026-manufacturing-ml-event-pipeline.md) — selected primary text checked; no reproduction.
