**English** | [日本語](2026-mkj-llm-post-training-five.ja.md)

# Five LLM post-training papers selected by Ota at Matsuo Institute

## Overview

[Ota’s 2026 retrospective](https://zenn.dev/mkj/articles/d3a23f94d49e63) selects work that influenced development at Matsuo Institute, including research published in 2025. What can an agent learn from a trajectory beyond the final outcome? The figures below come from the cited papers.

- [ECHO](https://arxiv.org/html/2605.24517v1) adds a terminal observation prediction loss to GRPO. On 89 TerminalBench-2.0 tasks, pass@1 estimated from five attempts per task rose from 2.70% to 5.17% for Qwen3-8B and from 5.17% to 10.79% for 14B (Terminus 2, temperature 0.6, 32k context). Predicting where internal documents reside is Ota’s proposed application.
- [GR3](https://arxiv.org/html/2603.10535v1) discounts a reward according to response length relative to the mean for the same prompt. With binary correctness rewards, even a very short wrong answer still earns zero.
- [SDFT](https://arxiv.org/html/2601.19897v2) gives a demonstration to the teacher evaluating student-generated continuations. The default teacher uses an exponential moving average of student weights.
- [MOPD](https://arxiv.org/html/2606.30406v1) routes each prompt to a specialist teacher for token-level feedback on the student’s own output. See also section 4.1 of the [MiMo-V2-Flash report](https://arxiv.org/html/2601.02780v2). In the earlier [Cascade-3 note](../coding-agents/2026-nvidia-nemotron-labs-cascade-3.md), the same acronym refers to multi-domain distillation.
- [Search Self-Play](https://arxiv.org/html/2510.18821v3) has a proposer search for a question leading to a given answer. A separate check tests whether retrieved evidence supports the answer. In Table 3, mixing in 0, 4 or 7 documents from other trajectories in the same batch during verification yielded Multi-HopQA averages of 38.2, 41.6 and 35.9 respectively. Skipping verification yielded 36.7. The best count may vary across corpora.

## Six practical takeaways

1. Score predictions of document location separately from answer correctness.
2. Track accuracy, output tokens and tool calls when adjusting length incentives.
3. Record teacher-only information and evaluate the student without it.
4. Compare the consolidated student with each specialist in its own domain.
5. Test generated questions with supporting evidence alone and again with distractors.
6. Have people sample accepted questions for alternative answers and missing evidence.

## Sources and scope

Added December 22, 2026 JST. Checked the December 21 Zenn article and references, the methods above, ECHO evaluation settings and Search Self-Play section 4.4 and Table 3. We did not rerun training or independently verify internal project outcomes.

[Topic index](README.md)
