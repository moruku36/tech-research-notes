**English** | [日本語](2026-aftd-lean-research-agent.ja.md)

# How AFTD uses Lean 4 to check proofs and research progress

## Overview

Xinrun Wang and colleagues describe AFTD, a system that extracts open questions from papers in theoretical computer science and economics, poses its own questions, and publishes statements and proofs in Lean 4. Lean checks also inform whether to keep working on a long-running problem and whether to adopt a proposed change to the prover. [Hugging Face listing](https://huggingface.co/papers/2612.25922) · [Preliminary report, arXiv v1](https://arxiv.org/abs/2612.25922v1)

## Six practical points

1. Fix the unit and reporting period. Over 73 days from October 4 to December 15, 2026, Lean accepted 10,754 theorems and lemmas stated by AFTD, excluding imports. The December 16 cumulative count of 11,142 includes work outside that window. Of those, 9,160 were lemmas supporting other proofs. [§§7.1–7.2](https://arxiv.org/html/2612.25922v1#S7.SS1)
2. Track open problems separately. On December 16, the system had proved either the statement or its negation for 69 of 1,721 questions from papers and 48 of 2,015 questions it posed itself. Both totals include questions awaiting formalization, so the table cannot establish a success rate per attempt. [Table 4](https://arxiv.org/html/2612.25922v1#S7.SS1)
3. Name the next blocking lemma in the plan and count progress when it is proved. None of the first 15 campaigns finished under the old rules. One goal was later selected again and settled. Of the next 25 goals, 11 were proved and three refuted. The selection rules and the model picking goals also changed, so the effect of progress checks alone is unknown. [§4](https://arxiv.org/html/2612.25922v1#S4)
4. Test proposed self-edits on fixed cases. The team replayed each item with the library available at its first attempt, reserving 70 cases for development and 80 for held-out evaluation. The first prompt edit proved 41 development cases against the incumbent’s 44 and was rejected. Model weights stayed fixed. [§5](https://arxiv.org/html/2612.25922v1#S5)
5. Have a reviewer check definitions, assumptions, and quantifiers against the source. Lean checks a proof of the formal statement. Of 10,036 round trips between English and Lean, Lean decided equivalence in 3,803. Even a successful check compares the statement to the agent’s own English description. Fidelity to the paper needs a separate review. [§8](https://arxiv.org/html/2612.25922v1#S8) · [Appendix N](https://arxiv.org/html/2612.25922v1#A14)
6. Identify who assessed significance. Of 395 short-paper drafts, the project approved 215 internally, rating 81 low, 129 medium, and five top. One author audited agent ratings and moved three from top to medium. Independent domain specialists had yet to rate the results blind. [§7.3](https://arxiv.org/html/2612.25922v1#S7.SS3) · [Human involvement](https://arxiv.org/html/2612.25922v1#Sx1)

## Sources and verification scope

- On December 21, 2026 JST, we checked the methods, counts, and limitations in [v1](https://arxiv.org/html/2612.25922v1). We summed the counts by statement author (5,399 + 3,719 + 1,636) and short-paper ratings. The [agent repository](https://github.com/rainwangphy/aftd/blob/40e0ebe8f66857fc79e1bd0f921b3492cb35e1b3/README.md) listed as forthcoming was accessible. We checked the public library’s [Lean 4.33.1 toolchain](https://github.com/rainwangphy/aftd-platform/blob/f4809d060fe544de6b729cc3d5116120a57ba209/lean/lean-toolchain) and [Mathlib revision](https://github.com/rainwangphy/aftd-platform/blob/f4809d060fe544de6b729cc3d5116120a57ba209/lean/lake-manifest.json).
- We did not rebuild proofs, compare every statement to its source, or assess novelty independently. The reported US$3,358 covers the cheaper tier. Frontier agent subscriptions were unmetered, leaving total cost per result unknown. [Cost scope](https://arxiv.org/html/2612.25922v1#S7.SS2)

Related note on [ProofPatch and statement reviews across revisions](2026-proofpatch-lean-statement-review.md).

[Theme index](README.md)
