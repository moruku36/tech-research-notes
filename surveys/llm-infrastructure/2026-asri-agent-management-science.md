**English** | [日本語](2026-asri-agent-management-science.ja.md)

# Agent Management Science: what changes when agent teams are organized differently

## Overview

- The Agent Sciences Research Initiative (ASRI) proposes using organizational science to form hypotheses about agent coordination. Its math system separates independent exploration, collaborative proof writing, and judging. It saves earlier search states so it can try alternative approaches when a proof is rejected.
- On 23 selected hard September–October 2026 ArXivMath problems with GPT-6.1 Sol at medium effort for solving, independent retries solved 8/23, a four-agent proof team 13/23, and the full system 18/23 (35%, 57%, 78%). The October median reported model cost per problem was USD 27.13 for the full system versus USD 10.36 for the four-agent team. These are not equal-cost comparisons. A solve required the paper’s answer to match and the proof to be accepted by an LLM judge, not a human reviewer or formal proof checker.
- On 25 MathArena problems, letting eight Qwen3.5-9B agents read peer work every turn increased both-correct pairs from 28.4% to 43.7% and same-wrong-answer pairs from 11.3% to 32.9% versus no sharing. The pairs share agents and problems. The experiment used one seed and did not control for the extra turns used to read.
- With ten GPT-6 Luna agents on 18 ProgramLab tasks, one group won on 14 tasks and two groups of five won on four, with one run per task and configuration. Separately, ASRI reports that only 33 of 150 initially winning harness edits on τ²-Bench retained a lead of at least one standard error on re-evaluation. The raw records for this last result were not yet in the public repository at the revision checked.

## Six practical points

- Have agents propose approaches independently before sharing results when diversity matters.
- Separate writing from judging, and use a formal check or human review when a false acceptance would matter.
- Compare against a simple single-agent or small-team baseline with matched token, retry, and elapsed-time budgets.
- Track both agreement on correct answers and convergence on the same mistake. Aggregate by task across seeds as well as by agent pair.
- Compare team structures on representative task types before adopting one structure across the workflow.
- Re-evaluate proposed harness improvements on reserved cases and multiple runs before retaining them.

## Sources and verification scope

- Barrett Lattimer et al., [*The New Science of Managing Agents*](https://agent-sciences.org/blog/ams/), ASRI research blog, 2026-12-01.
- Checked on 2026-12-11 JST. Compared the article with the [authors’ experiment README](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/README.md) and the pinned [prover](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/prover/README.md) and [optimizer](https://github.com/agent-sciences/agent-management-science-results/blob/01d0d184fbe47448c908afdca060dee4e1374b6a/superstitious-learning/README.md) notes. Did not rerun the systems or verify the individual proofs.

## What the evidence supports

These experiments make communication, role separation, and re-evaluation worth testing as design choices. They do not isolate the effect of each component of the full prover, establish a universal best organization, or show that automated search cannot discover useful designs. That last point is an argument about the difficulty of learning general principles, not a head-to-head experimental result.

## Related note

[Scaling agent systems through task–architecture alignment](2025-scaling-agent-systems.md) studies related coordination trade-offs under different tasks and conditions.
