**English** | [日本語](2026-nvidia-nemotron-cascade-domain-rl.ja.md)

# Nemotron-Cascade: staged reinforcement learning and what its coding scores measure

## Overview

- After supervised fine-tuning (SFT), NVIDIA applies reinforcement learning in stages: human preference alignment (RLHF), instruction following, mathematics, competitive programming, and software engineering. The stages can use different rewards and settings. The 8B unified model supports thinking and non-thinking modes, while the 14B model evaluated here is thinking-only.
- For the unified 8B in thinking mode, LiveCodeBench v6 moved from 56.7 after SFT to 67.2 after RLHF and 71.1 at the final checkpoint (mean single-sample success over eight generations per problem). The final 14B-Thinking reached 74.6, versus 73.3 reported for its coding SFT teacher, DeepSeek-R1-0528. On Agentless SWE-bench Verified, the 14B instead scored 43.1 versus the teacher's reported 57.6 in the main table. The paper caps reasoning generations for its models at 64K tokens and uses published baselines when available.
- The authors report 343.37 points on IOI 2025, within the range of human silver scores, using 14B-Thinking with candidate generation, selection, and feedback over up to 50 judged submissions per problem. That is a multi-attempt system result, not a one-shot score or an official medal.

## Six practical points

- Set a separate validation suite for each training stage and rerun earlier suites before promoting the new checkpoint.
- Track output length and correctness together. A stage can improve one while weakening the other.
- Compare sequential and mixed-domain training from the same starting checkpoint with matched data and compute before crediting the ordering.
- Report thinking and non-thinking scores separately, using the same output budget when comparing them.
- For evaluation with multiple attempts, report total generation and submission budgets, available feedback, and single-attempt accuracy separately.
- Check competitive-programming results against repository-level tasks before using them to choose a model for software work.

## Sources and verification scope

- Boxin Wang et al., *Nemotron-Cascade: Scaling Cascaded Reinforcement Learning for General-Purpose Reasoning Models*. [arXiv record](https://arxiv.org/abs/2512.13607) and [versioned v2 full text](https://arxiv.org/html/2512.13607v2), revised 2026-03-27.
- Reviewed on 2026-12-10 JST. Checked the training stages, Tables 1–8, Section 5.1, and the evaluation appendix. Also checked the [NVIDIA model and data collection](https://huggingface.co/collections/nvidia/nemotron-cascade) and the [IOI 2025 human standings](https://stats.ioinformatics.org/results/2025). Did not train the models or reproduce benchmark scores.

## What the evidence supports

Stage-by-stage checkpoints show that the recipe improved the measured coding tasks. They do not isolate the effect of staging itself from the additional training data, reward choices, and compute. Scores on earlier domains generally held up, but not every metric improved at every stage. The strongest evidence is for the evaluated recipe and tasks, not a universal advantage over mixed-domain RL or across production workloads.
