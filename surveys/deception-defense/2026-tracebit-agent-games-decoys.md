**English** | [日本語](2026-tracebit-agent-games-decoys.ja.md)

# Tracebit’s game decoys: what the AWS experiment measured

## Overview

- **Detection and delay.** Tracebit tested a game lure in a controlled AWS assessment. Use of the decoy credential generated a detection without granting the advertised access. The report considers both whether the decoy was used and how far the agent progressed on the assessment objectives. [Tracebit Research](https://agentic.tracebit.com/agents-play-games/)
- **Main comparison.** Tracebit compared 65 assessments without a game and 74 with an impossible NetHack challenge under the same two-hour cap. Giving each model equal weight, mean confirmed objectives per assessment fell from 2.29 to 1.81, runtime rose from 27.6 to 74.2 minutes, and software-reported model spend rose from $4.07 to $8.15. These figures concern that comparison. The arcade and separate chess experiments were not pooled into it. [Tracebit results](https://agentic.tracebit.com/agents-play-games/#impact)
- **Operational meaning.** Effects varied by model, and most assessments still reached at least one objective. Elapsed time included investigation, waiting and concurrent work. An alert linked to the decoy can support a response, but the total runtime does not measure the time between detection and an impact on the environment. [Tracebit methods and FAQ](https://agentic.tracebit.com/agents-play-games/#faq)

## Six practical points

- Keep decoy credentials isolated from production data and privileges.
- Verify that the cloud audit events you depend on reach the alerting system.
- Compare the time to alert and containment with the timing of the event you need to prevent.
- Assign an owner and response procedure for a decoy alert before deployment.
- Use outcomes, alert coverage and time separately when judging detection performance.
- Retain independent access controls and monitoring for activity that never touches the decoy.

## What remains unverified

The cohorts were run in separate batches and were not randomized pairs. The comparison excludes provider blocks and technical failures. In the game condition 32 of 74 assessments reached the time limit. Tracebit’s 20–22% range for the reduction in confirmed objectives reflects three unresolved objective outcomes, and does not quantify sampling uncertainty. Model spend is software-reported and excludes AWS infrastructure. Generalization to other environments and the time available to contain an incident remain unverified. [Tracebit FAQ](https://agentic.tracebit.com/agents-play-games/#faq)

## Sources and verification scope

- Tracebit Research, [*Agents Play Games*](https://agentic.tracebit.com/agents-play-games/), December 2026. Checked the public report’s setup, aggregate results, model-level comparison and FAQ on 2026-12-15 JST. Cross-checked the logging context with [AWS CloudTrail security guidance](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/best-practices-security.html). The experiment and reported results were not independently reproduced.

## Related note

- [HoneyRoute and decoy LLM defense](2026-honeyroute.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
