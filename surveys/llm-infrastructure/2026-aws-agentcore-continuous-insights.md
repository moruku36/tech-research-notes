**English** | [日本語](2026-aws-agentcore-continuous-insights.ja.md)

# AWS AgentCore Continuous Insights and recurring failures

## Overview

- **How it works.** Online evaluation applies `Builtin.FailureAnalysis` to sampled sessions. With the Agent Insight Store enabled, AWS groups related failures by the agent’s OpenTelemetry service name and updates the resulting Insights. The developer guide identifies each Insight by application and ID and says display names can change. Batch evaluation produces findings for a selected dataset at a point in time. [AWS article](https://aws.amazon.com/blogs/machine-learning/track-agent-failures-with-continuous-insights-in-amazon-bedrock-agentcore/) · [How Insights works](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/insights-how-it-works.html)
- **What the walkthrough measured.** AWS ran the same 100 sample claims before and after changing the claims agent, with each claim as a session. Across the table’s seven Insights, the sum of affected-session counts fell from 73 to 19, while one pattern for submitting decisions despite missing information rose from 7 to 17. The sum counts sessions per pattern and the table gives no deduplication across patterns. It cannot establish the unique-session failure rate or results on unseen claims. [AWS walkthrough](https://aws.amazon.com/blogs/machine-learning/track-agent-failures-with-continuous-insights-in-amazon-bedrock-agentcore/)
- **Costs and action.** AWS reports no additional charge for Insights at launch. Failure Analysis is billed as evaluation usage. Root causes and fixes are generated suggestions, and AWS recommends checking the source traces before changing an agent. [AWS walkthrough](https://aws.amazon.com/blogs/machine-learning/track-agent-failures-with-continuous-insights-in-amazon-bedrock-agentcore/) · [Developer guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/insights-how-it-works.html)

## Six practical points

- Confirm that the expected service name and relevant spans appear in CloudWatch.
- Choose a sampling rate that balances evaluation cost and coverage of uncommon failures.
- Compare session counts with evaluated traffic and break them out by release and cohort.
- Track patterns by application and Insight ID and examine evidence for changes in grouping.
- Check generated causes against traces and review which data the evaluation can access.
- After changes, check per-pattern regressions and business outcomes on held-out cases.

## Sources and verification scope

- Shiyu Yuan and colleagues, [AWS walkthrough](https://aws.amazon.com/blogs/machine-learning/track-agent-failures-with-continuous-insights-in-amazon-bedrock-agentcore/), 2026-12-10. The [submitted Japanese path](https://aws.amazon.com/jp/blogs/machine-learning/track-agent-failures-with-continuous-insights-in-amazon-bedrock-agentcore/) served the English article. Read the online setup and walkthrough and checked [the online evaluation guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/online-evaluations-insights.html) on 2026-12-15 JST. The walkthrough was not reproduced. Classification accuracy, discovery speed for rare failures, and production impact remain unverified.

## Related note

- [AWS re:Invent 2026 on agent fleet costs](2026-aws-reinvent-agent-fleet-cost-controls.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
