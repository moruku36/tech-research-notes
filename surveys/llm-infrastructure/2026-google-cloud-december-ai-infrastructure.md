**English** | [日本語](2026-google-cloud-december-ai-infrastructure.ja.md)

# Google Cloud’s December AI infrastructure update and the million-sandbox GKE test

## Overview

[Google Cloud’s December 22 roundup](https://cloud.google.com/blog/topics/ai-infrastructure/whats-new-in-ai-infrastructure-this-month?hl=en) covers self-service scaling to 5,000 GKE nodes, Ray Dashboard visibility into Pod evictions and out-of-memory events, and desktop LiteRT acceleration. Agent Gateway ingress and external outbound controls were in preview. Sidecar-free governance inside the cluster was in gated preview.

### What finished in under 28 seconds?

[Google’s benchmark report](https://cloud.google.com/blog/topics/ai-infrastructure/scaling-agent-substrate-on-gke-1m-rl-sandboxes-in-28s) describes how Agent Substrate manages individual environments above the Pod layer. A single GKE cluster launched one million concurrent sandboxes in under 28 seconds using ephemeral database settings.

A separate simulated multi-turn RL run enabled durable commits on 628 VMs and streamed 55 TB on demand across 36,840 images. Cold time to first instruction reached 0.68 seconds at P95 and 1.47 seconds at P99. Same-node resume took 0.59 seconds at P99. Google reported zero failures across 6.57 million tasks. These figures leave training time and model accuracy open.

## Six practical steps

1. Separate burst and sustained tests.
2. Record database durability settings.
3. Match image preloading conditions.
4. Time the first instruction at P95 and P99.
5. Separate same-node resumes from cross-node recovery.
6. Measure accelerator idle time during real training.

## Sources and scope

Added 2026-12-23 JST. Checked the December section of the rolling roundup and the benchmark article. No replication, regional availability check or operating cost estimate.

[Topic index](README.md)
