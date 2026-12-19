**English** | [日本語](2026-lepallas-tpu-kernel-verification.ja.md)

# LePallas checks TPU kernel execution safety and equivalence to JAX

## Overview

In the LePallas preprint, Tianle Liu and colleagues verify TPU Pallas kernels at the Mosaic MLIR stage before backend code generation. Two Lean 4 workflows check execution rules and agreement with a JAX reference. The authors report 13 kernels with arithmetic bugs despite a safety proof and four that matched the reference in a sequential model despite execution violations. [Paper v1 §3](https://arxiv.org/html/2612.14168v1#S3) · [§7.2](https://arxiv.org/html/2612.14168v1#S7.SS2)

## Six practical points

1. Review scheduling and memory use when changing a kernel. Without a reference implementation, Workflow 1 can check tile bounds, output coverage, revisits to output blocks, conflicting parallel writes, and asynchronous DMA synchronization. [§4](https://arxiv.org/html/2612.14168v1#S4)
2. Workflow 2 translates the kernel and the JAX reference separately into a shared Lean model. It proves equality over rational numbers for all inputs of the checked shapes. It models asynchronous DMA as synchronous copies, an explicit assumption for 27 proofs without Workflow 1 certification. [§6.1](https://arxiv.org/html/2612.14168v1#S6.SS1)
3. Inspect rounding policy. Of 156 exact rational proofs, one failed a separate precision check for narrowing an accumulator inside a loop. The 155 accepted cases include 24 warnings about narrowing matrix unit inputs from fp32 to bf16. Bitwise agreement on hardware remains unproved. [§6.2](https://arxiv.org/html/2612.14168v1#S6.SS2) · [Table 7](https://arxiv.org/html/2612.14168v1#A1.T7)
4. Retain each denominator. Across six public repositories, at least one workflow supported 242 kernels. Execution safety passed for 138 of 202 and equivalence for 155 of 240. Among the 200 supported by both workflows, 123 (61.5%) passed both. [Table 2](https://arxiv.org/html/2612.14168v1#S7.T2) · [Appendix A](https://arxiv.org/html/2612.14168v1#A1)
5. Separate violations from inconclusive cases. The authors confirmed 26 execution and 39 equivalence violations with 14 overlapping kernels, yielding 51 distinct kernels. The workflows left 38 and 46 cases inconclusive, respectively. Reasons include transfers across data-dependent branches and a memory limit during proof replay. [§7.1](https://arxiv.org/html/2612.14168v1#S7.SS1)
6. Archive tensor shapes, block sizes, and caller-supplied scalar bounds with each proof. The model assumes in-bounds HBM slices and SMEM lookups within the kernel. Compiled execution still depends on the translators and downstream compiler. Multi-chip collectives and SparseCore concurrency are outside scope. [§3.2](https://arxiv.org/html/2612.14168v1#S3.SS2) · [§7.4](https://arxiv.org/html/2612.14168v1#S7.SS4)

## Sources and verification scope

- On December 20, 2026 JST, we checked the [arXiv v1 record](https://arxiv.org/abs/2612.14168v1), [text and appendix](https://arxiv.org/html/2612.14168v1), and [Google Research entry](https://research.google/pubs/lepallas-lean-assisted-formal-verification-of-tpu-pallas-kernels/). We summed the six rows in Table 2 to check support, proofs, violations, inconclusive cases, and joint passes.
- Results cover supported kernels in the authors’ November 2026 snapshots. They cannot establish repository-wide defect rates. We did not replay Lean proofs, reproduce results on TPUs, or check fixes in current versions.

[Theme index](README.md)
