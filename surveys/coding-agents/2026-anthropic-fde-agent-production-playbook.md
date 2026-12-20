**English** | [日本語](2026-anthropic-fde-agent-production-playbook.ja.md)

# Anthropic’s playbook for taking agents into production

## Overview

- Anthropic’s forward deployed engineering (FDE) team describes five phases and 13 steps for moving one enterprise agent into production.
- The process makes approval criteria explicit before launch, then compares the agent and the current process on live cases in shadow mode without acting on the agent’s outputs.
- This is a vendor field guide informed by deployment experience, not a comparative study of delivery times or outcomes.

## Six practical points

- Select a bounded workflow with a business owner, an expert who can grade cases, and access to the systems needed for the work.
- Agree with approvers on critical errors, read/write scope, review points and the go/no-go evidence. Freeze the criteria before production testing.
- Capture representative inputs and the reasoning behind expected outcomes. Version the development evaluation set and reserve a separate holdout.
- Group failures before changing prompts, tools, or skills. Re-run the same tests so the team can detect improvements and regressions.
- In shadow mode, score the agent and current process on the same live cases with the same rubric. Keep proposed actions out of production decisions.
- Start with supported case types, name the owner, and document when to roll back or reduce human review. Re-test after changes.

## From design to an operating decision

In Phase 2, the team records the current process and defines where the agent, its tools, and people take responsibility. The article allows targets to be refined on real data, but recommends freezing them before production testing. In Phase 3, it proposes representative snapshots or appropriately masked historical data, an evaluation baseline, and repeated improvement runs, while reserving unseen cases for release checks. Shadow mode is a different test: it exercises live integration and reveals cost, latency, and errors without letting the agent decide the actual cases.

For an application of this guidance, keep a short decision record with the baseline, held-out and shadow results, remaining failure modes, approver, and rollback trigger. Agree on data access and handling before creating any snapshots. Exact thresholds, acceptable data retention, and how much review can be reduced depend on the workflow and are not established by the article.

## When a decision conflicts with the evaluation label

In the article’s insurance example, a reviewer marked a claim for approval. A policy revision in the previous quarter could make the agent’s denial correct. Ask a subject expert which policy version applies. If the expected decision changes, recording the reason and label history helps distinguish an agent improvement from a change in grading. [Steps 7–8 on evaluation and iteration](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents#phase-3-build-evaluate-and-prove-it-in-production)

Add errors found in shadow mode to the development evaluation set so future changes are tested against them. When operating procedures change, update the agent’s instructions at the same time. [Step 10 on shadow mode](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents#phase-3-build-evaluate-and-prove-it-in-production) · [Step 13 on maintenance](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents#phase-5-sustain)

## Sources and review scope

- Abby Sticha, Anthropic, 2026-12-07. On 2026-12-08 JST, the Japanese URL displayed English text in the sections we checked.
- On 2026-12-20 JST, we confirmed the Japanese text and compared the five phases and 13 steps, acceptance criteria, evaluations, shadow mode, sign-off, rollout, and maintenance with the English article. The insurance claim is the author’s illustration. Keeping the policy version and label history is our suggestion.
- The guide’s recommendations were not tried here. No customer-level outcomes or causal effect on deployment lead time were independently verified.
- [English original](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) · [Japanese translation](https://claude.com/ja/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents)

## Related note

[Anthropic’s Claude Forward Deployed Engineer learning path](2026-anthropic-claude-fde-learning-path.md)
