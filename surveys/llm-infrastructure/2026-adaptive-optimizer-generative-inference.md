**English** | [日本語](2026-adaptive-optimizer-generative-inference.ja.md)

# Adaptive execution planning for LLM generative inference

## Overview

- The paper proposes representing LLM inference with logical state, operators, and constraints. A separate planner chooses a physical execution using estimated costs for choices such as batching, chunking, and cache placement.
- During generation, the optimizer can retain the current plan, reconsider its physical implementation, or reconsider the logical continuation while preserving tokens already emitted.
- In the paper’s single-H100 vLLM case study, the engine admitted four concurrent 128K-token requests with BF16 KV state and eight with FP8 KV state. The authors also compared answer accuracy and execution performance.

## Six practical points

- Record quality and reproducibility constraints separately from execution speed objectives.
- Compare KV quantization, which can affect output, separately from batching and placement choices.
- Measure time to first token, time per output token, throughput, and KV occupancy.
- Vary context length and concurrency to find configurations that meet quality requirements.
- Include state transfer, conversion, and recomputation in the cost of replanning.
- Use a fixed configuration as a baseline and measure switching frequency and benefit under changing load.

## Source and review scope

- Ruben Mayer, Nikita Agrawal, and Alisa Pogodaeva. arXiv:2612.05420v1, 2026-12-03 UTC. Reviewed the framework, replanning design, and two case studies on 2026-12-06 JST. No experiment was reproduced.
- [arXiv record](https://arxiv.org/abs/2612.05420)
- [arXiv v1 full text](https://arxiv.org/html/2612.05420v1)

## Reading the results

Section 3 varies KV precision, batch size, and prefill chunk size in vLLM on one H100, then studies CPU cache offload on one A100. The example policy allowing a two-percentage-point accuracy loss is applied retrospectively. Operation under mixed workloads and the timing of replanning remain open research questions.

## Related notes

[Cache Engineering for Agents](2026-cache-engineering-for-agents.md)
