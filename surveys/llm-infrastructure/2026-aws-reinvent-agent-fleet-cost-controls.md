**English** | [日本語](2026-aws-reinvent-agent-fleet-cost-controls.ja.md)

# AWS re:Invent 2026 on controlling and measuring agent fleet costs

## Overview

- **Inference budgets and routing.** In gated preview, Amazon Bedrock Gateway ties requests to identities and can stop model requests that pass through it after a budget is reached. Smart routing is a separate gated preview. AWS reports 40–50% lower inference cost at similar quality in early testing against always using the strongest model in the family. Shadow mode projects routing decisions and savings on live traffic. [AWS launch notice](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/)
- **Cost visibility.** AgentCore Observability estimates session, trace and span costs across inference, compute, memory, gateway and tools. Fleet costs in AWS Agent Registry cover AgentCore Runtime agents at preview launch. Both cost views were announced for Oregon, N. Virginia and Ohio. CloudWatch alerts on the estimates and is separate from a budget that blocks model requests. [AgentCore cost launch](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/)
- **Fleet governance.** AWS lists broader inventory coverage for Registry fleet view, with EKS shadow discovery in preview. The launch specifies that its quarantine action ends and blocks sessions for AgentCore Runtime agents. AWS also presents AgentCore Policy and Strands Box as enforcement layers for deployed agents. [Registry launch](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/) · [re:Invent recap](https://aws.amazon.com/blogs/machine-learning/reinvent-2026-recap-control-ai-costs-and-govern-agent-fleets-with-amazon-bedrock-agentcore-and-strands/)

## Six practical points

- Identify which requests use the budget-enforcing gateway and which paths have separate controls.
- Compare router choices and task quality in shadow mode before enabling live routing.
- Reconcile cost estimates against billing and include evaluations when comparing total spend.
- Assign owners and approval status to inventoried agents, with a check for missing runtimes.
- Test quarantine and reinstatement on a supported runtime, including effects on active work.
- Verify each preview’s eligibility and Region before depending on it.

## Sources and verification scope

- Phoebe Do, [AWS re:Invent recap](https://aws.amazon.com/blogs/machine-learning/reinvent-2026-recap-control-ai-costs-and-govern-agent-fleets-with-amazon-bedrock-agentcore-and-strands/), 2026-12-14. The [submitted Japanese path](https://aws.amazon.com/jp/blogs/machine-learning/reinvent-2026-recap-control-ai-costs-and-govern-agent-fleets-with-amazon-bedrock-agentcore-and-strands/) served the English article. Read it and checked the three individual launch notices above on 2026-12-15 JST. The routing figure concerns inference and does not measure end-to-end agent costs. Savings, billing reconciliation and policy enforcement were not tested.

## Related notes

- [AgentCore Continuous Insights and recurring failures](2026-aws-agentcore-continuous-insights.md)
- [Strands Box isolation on AgentCore Runtime](../security-governance/2026-aws-strands-box-agentcore-isolation.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
