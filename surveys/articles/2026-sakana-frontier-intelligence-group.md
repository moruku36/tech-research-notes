**English** | [日本語](2026-sakana-frontier-intelligence-group.ja.md)

# Learning efficiency and search diversity at Sakana AI’s Frontier Intelligence Group

## Overview

[Sakana AI’s September 18, 2026 announcement](https://sakana.ai/frontier-intelligence-group/) describes the Frontier Intelligence Group (FIG), a collective that grew inside the company. The group sees value in learning with less data and energy even if scaling Transformers eventually leads to AGI. Regular discussions and exchanges with outside researchers give unconventional ideas time to develop before they yield benchmark gains.

Three of the five examples span [CTM](https://sakana.ai/ctm/), which represents information through neural synchronization, [sparse Transformer research](https://sakana.ai/twell/), which accelerates sparse computation on GPUs, and [Smart Cellular Bricks](https://sakana.ai/smart-cellular-bricks/), which use local communication to recognize the larger structure. The other two illustrate how the choice of measurement affects the conclusions.

- **Local learning.** The [PC-ALM authors](https://pub.sakana.ai/pc-alm/) report MNIST test accuracy within roughly two percentage points of backpropagation through 1,000 layers for width-32 residual ReLU MLPs trained for five epochs. Each minibatch uses twice the depth in inference steps before a weight update, or 2,000 steps at 1,000 layers. Local updates alone establish no savings in elapsed time or energy.
- **Open-ended search.** [AI Picbreeder](https://sakana.ai/picbreeder-ai/) let vision-language models select images for further evolution. In [Table 1 and the discussion](https://arxiv.org/html/2605.23908v1), the historical human archive led on most metrics. In Figure 3(e), an agent seeking terracotta red produced many similar swatches. A separate 1,000-agent setting scored highest on semantic coverage and tree balance. Examining ancestry can reveal whether a branch actually changed direction.

## Six practical takeaways

1. Identify an observation that existing methods struggle to explain and what would change your hypothesis.
2. Vary the number of training examples and test generalization under unfamiliar conditions.
3. Log depth, width, inference steps and weight updates for local learning experiments.
4. Compare time, communication and energy to reach the same target accuracy.
5. Keep parent links so reviewers can trace transitions to new subjects.
6. Sample high-diversity regions for visually repetitive outputs.

## Sources and scope

- Added December 22, 2026 JST. Checked both languages of the announcement, the PC-ALM project page and [paper v2](https://arxiv.org/html/2605.31022v2), and the Picbreeder post and paper v1. The 1,000-layer figures come from the project page. The other three summaries follow the announcement.
- We did not rerun training or image search. Human results are historical. See also [Sawara and recursive self-improvement](2026-sakana-sawara-rsi-interview.md).

[Topic index](README.md)
