**English** | [日本語](2026-buffett-code-qd-rec.ja.md)

# How Buffett Code used QD-Rec to compare acquisition targets and rationales

## Overview

[Buffett Code’s Akiyama](https://blog.buffett-code.com/entry/2026/12/22/132932) used the [QD-Rec implementation](https://github.com/SakanaAI/QD-Rec) with Nintendo and Kura Sushi as hypothetical buyers. The [original paper](https://arxiv.org/html/2610.23470v1) used 6,332 US companies with financial data for its M&A task. Buffett Code used only business descriptions from roughly 1.6 million companies. GPT-6 Luna proposed and scored hypotheses, with text-embedding-3-small for embeddings. The author reports about 40 minutes for 1,000 evaluations.

### What candidate selection changed

Novelty picks companies at random and writes each rationale from scratch. Novelty+Evo draws on previous hypotheses while keeping random selection. QD-Rec also uses quality and diversity to guide company selection. Each retained entry pairs a company with a rationale. Multiple rationales can refer to one company.

| Hypothetical buyer | Method | Entries | Mean score out of 10 | Mean cosine distance |
|---|---|---:|---:|---:|
| Nintendo | Novelty | 221 | 3.07 | 0.3579 |
| Nintendo | Novelty+Evo | 236 | 3.29 | 0.3537 |
| Nintendo | QD-Rec | 310 | 3.32 | 0.3846 |
| Kura Sushi | Novelty | 273 | 3.61 | 0.4024 |
| Kura Sushi | Novelty+Evo | 296 | 3.62 | 0.4122 |
| Kura Sushi | QD-Rec | 353 | 3.64 | 0.4259 |

From section 4.4 and [Figure 5](https://cdn-ak.f.st-hatena.com/images/fotolife/s/shogoakiyama/20261222/20261222130408.png). Relative to Novelty+Evo, entry counts rose by 31.4% for Nintendo and 19.3% for Kura Sushi. Mean scores rose by just 0.03 and 0.02 points respectively. Distance measures variation in the embedded pairs and cannot establish economic value.

The model gave a Kura Sushi energy-saving proposal 6 points while noting that a partnership might deliver the same benefits. The case for adopting a technology and the case for acquiring its supplier warrant separate review.

## Six practical steps

1. Define the buyer’s objective and strategies to compare.
2. Distinguish pool size, evaluation budget and retained hypotheses.
3. Count distinct companies separately when rationales overlap.
4. Repeat runs with equal evaluation budgets to estimate variability.
5. Have reviewers check claims against financial and operational records.
6. Consider whether partnerships or procurement could achieve the same goal.

## Sources and scope

Added 2026-12-23 JST. Checked the December 22 article and Figure 5 against [Sakana AI’s overview](https://sakana.ai/qd-rec/) and the paper’s setup. Recalculated the percentage changes. See the [method note](../llm-infrastructure/2026-sakana-qd-rec-open-ended-recommendation.md). The highest score was 6/10. These examples imply no intent to buy or sell. We did not reproduce the private-data runs or verify independent expert assessments.

[Topic index](README.md)
