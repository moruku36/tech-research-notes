**English** | [日本語](2026-expert-tiering-unified-memory.ja.md)

# Expert tiering on DGX Spark: fitting a 188 GB MoE model into 128 GB

## Overview

Hiromu Nishiuchi and Tazro Ohta run the 188 GB Q8_0 Qwen3.8-Flash-Next MoE on a 128 GB DGX Spark (GB10) by moving only selected experts from NVMe into unified DRAM. The Strata extension keeps one resident copy per cached expert, reads misses into GPU-readable host slots, and predicts next-layer reads. All routed expert computations remain on the GPU.

## Six practical points

1. Profile the memory paths first. On GB10, CPU and GPU share DRAM bandwidth, so duplicating experts or moving compute to the CPU need not improve throughput.
2. Compare at a similar memory footprint and toggle multi-token prediction (MTP) on both sides. At 60% residency the proposed tier uses 82 GiB versus 86 GiB for the selected exact Strata 0.2.6 baseline with unbuffered reads.
3. Under those conditions the paper reports 30.0 versus 11.6 tokens/s with MTP, and 17.6 versus 10.2 without. The claim is decode speed on that device and workload, not a speedup for every phase.
4. Budget separately for prompt processing, time to first token, and SSD read volume. At 60% residency the proposed tier reported 25.5 GB per request without MTP and 28.1 GB with it in the tested decode runs.
5. Preserve the baseline in correctness tests. All six tier configurations matched their own 45%-resident, drafts-off baseline's output strings across six prompts run twice. This does not establish token or logit equality, equivalence to all other engines, or quality under sampling.
6. Retest before extrapolating to production. The main comparison uses one GB10, one model family, a 32K context for the main Strata runs, output of 256 tokens, temperature zero, and no request batching. Supplementary runs also document exclusions and reruns.

## Sources and verification

[arXiv v1 full text](https://arxiv.org/html/2612.15161v1), [supplement](https://arxiv.org/src/2612.15161v1/anc/supplement.pdf), and [author-linked artifact repository](https://github.com/dsc-chiba-u/uma-moe). Checked the design, evaluation protocol, Table V, limitations, and supplementary per-request rates and exclusions on December 11, 2026 JST. Author-reported measurements were not reproduced and no hardware or code tests were run.

Related: [Network of Theseus](2026-mit-network-of-theseus.md) addresses inference efficiency through model architecture conversion rather than storage tiering.

[Theme index](README.md)
