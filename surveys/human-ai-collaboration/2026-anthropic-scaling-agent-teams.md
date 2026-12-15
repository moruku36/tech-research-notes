**English** | [日本語](2026-anthropic-scaling-agent-teams.ja.md)

# Anthropic’s agent teams and the evidence for faster results

## Overview

- Anthropic reports about 43,000 agents active concurrently on its most-used internal platform in October 2026. On that platform, 72% of working agents belonged to teams of at least 10, compared with 1% in March. A team is defined by simultaneous work on the same project. These are activity measures.
- Anthropic used Claude Sonnet 5.5 to estimate human completion times and judge difficulty and success for about 20,000 sampled sessions per month. Tasks estimated to take a person at least a workweek accounted for about 70% of agent output tokens in October, up from 4% in March. The estimated volume of work in human time was 195 times March’s level in Figure 8. These estimates depend on the model’s appraisal and the mix of work.
- In 14 internal tasks on Claude Fable 5.2, teams of 10, 30, and 100 ran for 180, 60, and 18 hours, respectively, with equal allotted agent-hours. In Figure 11’s average curves, the 100-agent team reached 95% of its final score in about one-tenth the time taken by the 10-agent team, using about 1.14 times as many output tokens. Figure 10 fits a task-specific exponent of 0.38–0.91 using a different target, 95% of the 10-agent team’s score after 18 hours.

## Six practical points

- For a benign, verifiable task, choose a target quality level before comparing elapsed time across team sizes.
- Record the model, tools, runtime limit, and aggregation method so the results can be interpreted later.
- Measure setup and coordination separately from time spent checking the accepted result.
- Track input and output tokens, tool compute, and human review effort alongside elapsed time.
- Compare collaboration with independent attempts under a comparable budget to see what coordination adds.
- Audit a sample of success and difficulty labels against artifacts a human can verify.

## What remains unverified

- The internal data do not isolate the effect of collaboration on company-wide R&D. Models, tooling, team sizes, and the tasks attempted all changed. Concurrent agent count and model-estimated human time do not establish realized productivity or human labor displaced.
- The reported output-token ratio does not estimate total cost, including tool compute and review. The score threshold, task selection, and model limit the applicability of the 14-test result. The internal logs and benchmark runs were unavailable for independent verification.
- In a separate experiment, METR reports that coordinated teams can outperform or underperform the best independent attempt under a comparable token budget. Its tasks and setup differ from Anthropic’s, and the configurations tested were unevenly sampled. [METR capability update, Appendix J](https://metr.org/blog/2026-11-20-q4-2026-capability-update/#j-swarm-experiments)

## Sources and verification scope

- Zhengdong Wang, Marina Favaro, and Jack Clark, December 15, 2026. On December 16 JST, checked the public article and the corresponding technical report sections and captions for team counts, model-rated sessions, controlled comparisons, and oversight. [Anthropic Institute article](https://www.anthropic.com/institute/scaling-agents) · [Technical report](https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf)
- Read the overview and comparison method in METR’s Appendix J for context on independent attempts as a baseline. [METR capability update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/#j-swarm-experiments)

## Related notes

- [Google’s AI in Science study and what the usage data shows](2026-google-ai-in-science-early-insights.md)
- [OpenAI on preserving human understanding in AI research](../agent-safety/2026-openai-preserving-human-understanding.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
