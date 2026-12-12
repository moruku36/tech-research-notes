**English** | [日本語](2026-evimad-evidential-agent-debate.ja.md)

# EviMAD: when evidence aggregation helps recover from an incorrect majority

## Overview

- EviMAD uses three debater models (DeepSeek-V3.2, GLM-Z1, and Qwen-3-Omni) and a separate DeepSeek-V3 referee. It converts the debaters’ stated confidence to Dempster–Shafer evidence masses over a predefined answer set and leaves some mass uncommitted to any one answer. It discounts evidence using the referee’s assessment of its quality and each debater’s current trust weight. Disagreement between sources and residual uncertainty have separate representations.
- Across six benchmarks converted to multiple choice, Table 1 reports 89.99% mean accuracy over three runs, compared with 85.99% for MAD-Follower, the strongest debate baseline by average accuracy (+4.00 percentage points). On LogiQA, EviMAD scored 82.13% versus 75.32% for Div-MAD (+6.81 points). The debate baselines shared the debater models, with their own round settings. [Paper, §4 and Appendix B](https://arxiv.org/html/2612.15896v1)
- On 617 cases where the round-one majority was wrong and at least one debater had already proposed the correct answer, EviMAD reached 42.46% accuracy, against 33.82% for GLM-Z1 alone (+8.64 points). Most cases in this subset still ended in error. The subset is defined with answer keys, so its reported result applies to cases selected after the fact. Figure 2 also shows final accuracy losses of up to 18 points relative to the round-one vote on benchmarks where the initial majority was correct. [Paper, Table 1, Figure 2, and Appendix C.1](https://arxiv.org/html/2612.15896v1)
- Appendix Table 11 reports averages of 1.9 rounds, 7.96 API calls, and 26,509 tokens for EviMAD versus 5 rounds, 15 calls, and about 6,721 tokens for MAD-Follower. An equal-budget accuracy comparison and production costs in dollars remain unverified. [Paper, Appendix C and Table 11](https://arxiv.org/html/2612.15896v1)

## Six practical points

- Record the first answer and rationale from each debater before sharing peer responses.
- Keep weak evidence distinct from a disagreement between plausible answers.
- Evaluate the referee on independently labeled examples, including cases where it shares a debater’s mistake.
- Track both recovery from a wrong initial majority and loss of a correct initial majority using answer keys.
- Compare with a strong single model and majority voting on the same tasks and with matched inference budgets.
- Tune thresholds on a held-out set and validate open-ended tasks separately before applying the method to them.

## Sources and verification scope

- Zituo Li et al., [*Beyond Debate Collapse: Evidential Aggregation in Multi-Agent Debate under Epistemic Uncertainty*](https://arxiv.org/abs/2612.15896), arXiv v1, submitted 2026-12-09 UTC.
- Checked on 2026-12-13 JST against the v1 full text, including the main results, prompts, tuning procedure, efficiency table, and failure cases in the appendices. The scores and token counts are author-reported. Appendix C.1 says the authors plan to release the diagnostic subset and evaluation splits. The release, availability of code and per-run outputs, and independent reproduction remain unverified. [arXiv v1 full text](https://arxiv.org/html/2612.15896v1)

## Limits of the evidence

The method updates trust using each agent’s estimated effect on aggregate uncertainty and has a rule to preserve well-rated dissent. Appendix C also gives a case where the system amplified misleading minority evidence and overturned a correct majority. Correlated errors across the referee and debaters remain a failure mode. The reported runs used existing model weights, with trust coefficients selected by a grid search on high-conflict PHD examples. The separation of that tuning subset from the PHD evaluation is unclear in v1. The six main results use fixed answer choices. Open-ended generation with a changing answer space remains untested here. [Paper, §3, Appendix B.3, and Appendices C–D](https://arxiv.org/html/2612.15896v1)

## Related note

[Agent Management Science](2026-asri-agent-management-science.md) reports how sharing peer work can increase both agreement on correct solutions and agreement on the same mistake in a separate math experiment.
