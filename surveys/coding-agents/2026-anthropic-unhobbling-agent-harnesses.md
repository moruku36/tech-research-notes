**English** | [日本語](2026-anthropic-unhobbling-agent-harnesses.ja.md)

# Anthropic’s harness audits and the cost of redundant constraints

## Overview

- Anthropic argues that prompts and workflows sometimes compensate for problems a newer model no longer has. Its examples include repeated checks, intermediate reviews, mandatory delegation, fixed procedures, and miscalibrated resource signals. It still recommends verifying finished work and preserving controls that enforce real boundaries.
- In Anthropic’s toy support-desk benchmark with Claude Opus 5.5, forcing a second order lookup after refunds or escalations raised mean cost per ticket about 23% across 44 tickets without improving performance. Reviewing every tool call cost about 89% more than the baseline without improving accuracy. Requiring a specialist for fact-finding cost about 55% more than making that specialist optional.
- In a separate exercise, Anthropic injected eight patterns individually, then ran its matching prompt or harness audit on each. It reports about 23% lower cost per ticket on average and about 0.8 points higher accuracy. This tests detection and remediation of planted patterns on the same benchmark, not the expected savings of real deployments.

## Six practical points

- Give the agent the goal, constraints, and acceptance criteria. Prescribe the procedure only where order or coverage matters.
- Review the finished output against those criteria. Remove repeated checks only when evaluations show they add no value.
- Keep mandatory approvals, scoped permissions, and constrained tools that enforce real boundaries. Measure them separately from prompts intended to encourage care.
- Compare optional and forced delegation using the same tasks and model, and check for duplicate lookups.
- Expose realistic time and token budgets while retaining hard backstops. Measure whether the agent completes late-stage work, not just its first tasks.
- Treat `prompt-audit` and `harness-audit` suggestions as hypotheses. Change one thing at a time and compare accuracy, cost, latency, and severe failure cases.

## Sources and verification scope

- Reviewed on 2026-12-09 JST. Read the article and benchmark captions, and compared the guidance with the linked model documentation. Did not run the audit commands or reproduce the experiments.
- [Lance Martin, Claude Developers, 2026-12-08](https://claude.dev/blog/unhobbling-agent-harnesses/), [Claude Opus 5 prompting guide on over-verification](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5#task-scope-and-over-verification), and [public Claude API skill](https://github.com/anthropics/skills/tree/main/skills/claude-api).

## What the evidence supports

The controlled examples make redundant steps worth looking for, especially after a model upgrade. They cannot show that dropping checks preserves rare but important protections. The useful distinction is between a procedural habit that a capable model can replace and an approval, security, or correctness boundary that must remain enforceable.
