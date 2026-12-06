**English** | [日本語](2026-photon-hierarchical-generation.ja.md)

# PHOTON for memory-efficient hierarchical language generation

## Overview

- This preprint proposes a language model that compresses token history into coarser states and generates tokens with local decoders.
- After prefill, recursive generation (RecGen) uses decoder summaries to update the only global KV cache that grows. It avoids re-encoding newly generated tokens from the bottom up.
- In the authors’ H200 benchmark, RecGen raises throughput per GiB of KV cache, but the reported language quality scores use standard hierarchical generation (HierGen), not RecGen.

## Six practical points

- Treat PHOTON as a model architecture and training choice, not an inference flag for an existing Transformer.
- Compare prefill-heavy and decode-heavy workloads separately at the same prompt and continuation lengths.
- Track tokens/s, per-request KV-cache memory, total GPU memory, and request latency separately.
- Test chunk sizes against a quality target, because coarser summaries can lose information that tasks need.
- Evaluate quality on outputs generated with RecGen before treating it as equivalent to HierGen.
- Vary context length and concurrency on your own workloads before using the reported ratios for capacity planning.

## Reported results and comparison conditions

The authors used an NVIDIA DGX H200 system and compared nominal 600M, 900M, and 1.2B parameter models, with baselines matched approximately in parameter count and aligned on training FLOPs. Inference used 2,048 input / 128 output tokens for the prefill-heavy case and 128 input / 2,048 output tokens for the decode-heavy case. The table below is the decode-heavy slice for the 600M class from Tables 1 and 2. TPM divides throughput by per-sample KV-cache memory, not total GPU memory.

| Model and generation method | Throughput (K tokens/s) | KV cache per sample (GiB) | TPM (K tokens/s/GiB) |
| --- | ---: | ---: | ---: |
| Vanilla Transformer | 1.69 | 0.230 | 7.35 |
| Block Transformer | 47.39 | 0.031 | 1,528.71 |
| PHOTON HierGen | 70.43 | 0.023 | 3,062.17 |
| PHOTON RecGen | 163.71 | 0.012 | 13,642.50 |

RecGen is about 2.3× higher in throughput and 4.5× higher in TPM than HierGen in this setting. The paper’s roughly 1,856× figure instead compares TPM with the vanilla Transformer. At the same nominal size, Table 1 reports WikiText perplexity of 22.38 for vanilla and 29.91 for PHOTON under HierGen (lower is better).

## Limits and open questions

Section 2.3.3 gives an exact-equivalence condition: the decoder reconstruction must match the encoder state at the bottleneck. Appendix B.3 reports falling reconstruction loss, not that exact equality was reached. It also says that perplexity and zero-shot accuracy were measured using teacher-forced HierGen. RecGen’s quality and distribution drift over long continuations remain open. The authors tested one pretraining corpus, a small set of downstream tasks, and models no larger than 1.2B. Production latency and performance beyond the benchmark settings were not independently verified for this note.

## Sources and review scope

- Yuma Ichikawa, Naoya Takagi, Takumi Nakagawa, Yuzi Kanazawa, and Akira Sakai. arXiv:2512.20687v2, revised 2026-01-08 UTC.
- Checked 2026-12-06 JST. Read the architecture, inference, experiments, and limitations in primary HTML, checked the relevant parts of Appendices A–C, and cross-checked Tables 1–2 in the PDF. No reproduction performed.
- [arXiv record](https://arxiv.org/abs/2512.20687) · [v2 full text](https://arxiv.org/html/2512.20687v2) · [v2 PDF](https://arxiv.org/pdf/2512.20687v2)

## Related note

[Adaptive execution planning for LLM generative inference](2026-adaptive-optimizer-generative-inference.md)
