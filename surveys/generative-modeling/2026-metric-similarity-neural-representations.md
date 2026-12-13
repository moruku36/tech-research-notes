**English** | [日本語](2026-metric-similarity-neural-representations.ja.md)

# Metric similarity analysis for neural representations

## Overview

- Metric similarity analysis (MSA) compares how two models stretch nearby variations of the same inputs. For a deterministic hidden layer, the pullback metric is the Gram matrix of the Jacobian with respect to input-manifold coordinates. MSA compares the extreme generalized eigenvalues of the two local metrics and averages the resulting distance over the input manifold. At each point it ignores a positive scalar rescaling of the metric, even when that scale varies across inputs. [§2 and Appendix A1.2](https://arxiv.org/html/2603.28764v2)
- In a one-hidden-layer classification experiment on a two-dimensional input domain, MSA separated feature-learning (rich) and near-initialization (lazy) regimes more clearly than Procrustes. In a two-angle delayed-recall task, including time as a coordinate distinguished the tested recurrent and state-space models by architecture and training stage. These are controlled demonstrations with known input coordinates. [§3.1–3.2, Figures 5–7](https://arxiv.org/html/2603.28764v2)
- For Stable Diffusion XL, the authors compared Fisher–Rao geometry across diffusion time and guidance strengths on a two-dimensional slice formed by interpolating four text embeddings. That scope supports comparisons on the chosen slice. The link between MSA and downstream outputs is left open. [§3.3–4, Figures 9–10](https://arxiv.org/html/2603.28764v2)

## Six practical points

- Specify the shared input coordinates and how inputs are sampled before comparing two representations.
- Use MSA when the relative stretching of nearby input directions is the feature of interest.
- Pair MSA with a scale-sensitive measure if absolute local expansion or contraction matters.
- Check the rank and conditioning of the pullback metrics before interpreting distances.
- Compare layers or time points using aligned inputs and report seed-to-seed variation.
- Validate whether differences seen on a low-dimensional slice carry over to the downstream task.

## Sources and verification scope

- N. Alex Cayco-Gajic and Arthur Pellegrino, [*Geometry-Aware Similarity Metrics for Neural Representations on Riemannian and Statistical Manifolds*](https://arxiv.org/abs/2603.28764v2), v2 dated 2026-11-07. Checked §§2–4, Figures 5–10, and Appendices A1–A3 on 2026-12-13 JST. The results are author-reported and were not reproduced. [v2 full text](https://arxiv.org/html/2603.28764v2)

## Limits of the evidence

MSA needs a differentiable model or a fitted map of its responses, and a well-specified input manifold. Sparse activations and unknown high-dimensional manifolds complicate estimation. Because the distance ignores local scalar changes, it provides no angular discrimination on a one-dimensional manifold. Similarity under this metric alone cannot establish that two models use the same mechanism. [§4 and Appendix A1.2](https://arxiv.org/html/2603.28764v2)
