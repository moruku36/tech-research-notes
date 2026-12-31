**English** | [日本語](2026-cast-serving.ja.md)

# How Cast chooses which agents share an inference replica

## Overview

[Lim and colleagues](https://arxiv.org/abs/2612.46239) study which agent roles should share replicas of a model. While one agent waits for a tool, another agent’s long prompt can evict cached keys and values for the first agent’s conversation prefix. Returning to the same replica then requires recomputation, which can slow generation for other calls. The preprint was submitted on December 29, 2026.

### When placement changes

Cast uses role profiles including call rates and input and output lengths to estimate prefix retention, prefill work on cache misses and shared step time. For mixture-of-experts models it also accounts for reuse of expert weights across calls. The runtime changes placement when predicted cost falls by at least 5%. It keeps ongoing work on the current replica when eligible and otherwise transfers reusable KV between calls.

### Where placement helped

The authors replayed traces from workflows built on SWE-bench, AppWorld, GDPval and GAIA. With Qwen3-30B-A3B, mean call latency fell relative to Agentix by 11–44% on two replicas across four RTX A6000 GPUs and by 1–23% on four replicas across four RTX PRO 6000 GPUs. Both hardware and parallelism changed, so replica count alone cannot explain the difference.

In Figure 11, all four workflows ran together on two replicas at 1.2 tasks per minute. For reuse intervals above 128 seconds, Agentix hit on 8% of reusable tokens and Cast on 62%. At saturation, active requests occupy most KV space, leaving less room for long reuse intervals and reducing the benefit of separating roles.

## Six practical steps

1. Record input length, output length and time between calls by role.
2. Measure hits as a share of reusable tokens by reuse interval.
3. Time the overlap between long prefills and decoding for other calls.
4. Compare routing policies on identical hardware under equal load.
5. Separate call latency from job completion time including tool waits.
6. Increase load and include placement and KV transfer costs in the evaluation.

## Sources and scope

Added 2026-12-31 JST. Checked [Hugging Face](https://huggingface.co/papers/2612.46239) and [v1](https://arxiv.org/html/2612.46239v1), sections 4–5 and figures 9–12. Results are author-reported. Independent reproduction, production gains and effects on answer quality remain unverified.

[Topic index](README.md)
