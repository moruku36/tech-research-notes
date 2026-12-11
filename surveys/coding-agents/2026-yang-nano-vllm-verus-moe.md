**English** | [日本語](2026-yang-nano-vllm-verus-moe.ja.md)

# Verus proofs and GPU measurements for MoE inference in nano-vLLM

## Overview

Jun Yang and colleagues added Qwen3-30B-A3B mixture-of-experts inference to nano-vLLM. Experts designed nine components and their required properties. An AI agent drafted Verus proofs, humans audited the contracts and assumptions, and a coding agent assembled the engine. The paper reports a machine-checked composition theorem and a separate GPU evaluation.

## Six practical points

1. Specify shapes, dtypes, routing, and sharding before asking an agent to draft proofs. Record the trusted primitives alongside their contracts.
2. Audit the proof and its assumptions. The authors removed 13 unintended trusted proof bodies and strengthened 21 vacuous postconditions. Matrix multiplication, sorting permutations, and collective postconditions remain assumptions.
3. Keep exact-model equivalence scoped to replicated input at data parallelism one. Four variants combine the loop or fused expert kernel with the all-to-all or all-reduce schedule. The source-to-model correspondence is manually audited.
4. Measure engineering outcomes separately. The fastest theorem-covered variant delivered 1,625 tokens/s, 1.43× its all-to-all per-expert baseline on eight A100-80GB GPUs with the full 1,319-item GSM8K set and greedy decoding. Production vLLM ran 1.46–2.60× faster across the four matched layouts.
5. Inspect output correctness at the component boundary. All ten layouts came within 0.9 percentage points of vLLM on strict GSM8K accuracy, while that benchmark exposed only one of four injected kernel defects studied in the paper.
6. Recheck proofs for broader execution modes. Partitioned and hybrid inputs have routing invariants, and end-to-end equivalence for them is future work. The model uses exact arithmetic, and the paper does not establish bitwise equivalence of floating-point GPU implementations.

## Sources and verification scope

- [arXiv v1](https://arxiv.org/html/2612.16993v1), submitted December 10, 2026. Checked sections 2–3, Table 2, Appendix A, and the [authors' artifact link](https://github.com/weidotwisc/moe_inference_verify_microbench) on December 12, 2026 JST.
- Verus proof execution and GPU reproduction remain unverified here.

Related: [Expert tiering on DGX Spark](../llm-infrastructure/2026-expert-tiering-unified-memory.md) covers a separate MoE inference optimization.

[Theme index](README.md)
