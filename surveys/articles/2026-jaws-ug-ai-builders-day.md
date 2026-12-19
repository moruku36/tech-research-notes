**English** | [日本語](2026-jaws-ug-ai-builders-day.md)

# Agent design and operations at JAWS-UG AI Builders Day 2026

## Overview

Qiita author rindo_610 described nine sessions attended at the JAWS-UG event held at AWS Japan’s Azabudai office on December 19, 2026. One team found that colleagues already worked in Claude Code and exposed slide creation through an MCP server after trying a dedicated chat. Another team saw the same questions recur and prepared answers in advance. Both cases illustrate how usage patterns can guide decisions about which steps need live model inference. [Attendee report](https://qiita.com/rindo_610/items/3ec1ca0b1f550cc59b39) · [Event listing](https://jawsug.connpass.com/event/401200/)

## Six practical points

1. Turn requests into user stories and acceptance criteria. The attendee’s account of “Strong Models, Better Methods” warns that tests generated from an implementation can reproduce its assumptions. For a cost allocation sheet, decide the reporting period, how to handle unknown accounts, and who resolves exceptions before implementation. [Report](https://qiita.com/rindo_610/items/3ec1ca0b1f550cc59b39)
2. Separate authority to revise one output from authority to change shared procedures. Yokomachi’s prototype combines scripted checks, a separate reviewer agent, and human clarification. Only the outer review process can revise shared instructions across sessions. The allocation sheet demo reported 242/340, 243/290, and 290/290 matches. The denominator changed, so these counts cannot establish improvement across a fixed set of 340 checks or success on new requests. [Slides 10–17](https://speakerdeck.com/yokomachi/agents-inside-a-factory-of-agents-inside-a-factory-of-dot-dot-dot?slide=10)
3. Extract decision procedures from manuals into skills and use scripts or tools for calculations and permission checks. Suzuki recommends gerunds for skill names. The Agent Skills specification sets character, length, and parent directory matching rules while leaving grammatical form to authors. [Slides 14–20](https://speakerdeck.com/takanorig/ai-builders-day-2026-agentskill-first-development?slide=14) · [Agent Skills specification](https://agentskills.io/specification)
4. Keep SaaS credentials and approval records outside the agent. Endo’s team built an intermediary called DOG that holds provider keys and selects operations requiring approval by HTTP method and path. The business application sends the approved details directly to DOG, which checks the agent’s resubmission against them before calling the service. [Slides 32–39](https://speakerdeck.com/ruzia/20261219-dog?slide=39)
5. Record where queries run and which data they cover. The DuckDB exercise used 9.19 million vessel position records from one day. The slides note that preset buttons available during setup run on the server. A separate example joined ALB logs, an ownership table, and CloudTrail records. At the time, Athena’s DuckDB engine was in preview and required explicit workgroup selection. [Slides 15–18 and 29](https://speakerdeck.com/ryuki0947/duckdb-intro-from-ai-builders-day-2026?slide=15) · [AWS announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/) · [Engine selection](https://docs.aws.amazon.com/athena/latest/ug/duckdb-workgroups.html)
6. Account for suggested questions and free text separately. About 60% of questions to the Minorun agent came from suggestion buttons. The team generated and stored answers in advance so button clicks required no live model call. The speaker’s reported drop from ¥3.38 to ¥0.01 per question applies to that path. Include free-text responses and refreshing prepared answers in a total budget. [Slides 21–27](https://speakerdeck.com/minorun365/ai-builders-day?slide=23)

## Sources and verification scope

- On December 20, 2026 JST, we checked the full attendee report, the organizer’s event listing, the published text of five linked decks, the Agent Skills specification, and AWS documentation. The AWS opening, Raja’s talk, slide creation via MCP, and CopilotKit rely on the attendee’s account.
- We did not observe the live talks or demos or independently verify scoring data, DOG implementation, question logs, or invoices. The acceptance criteria and budget recommendations are our interpretation.

Related notes cover [AgentCore Continuous Insights](../llm-infrastructure/2026-aws-agentcore-continuous-insights.md) and [agent fleet costs](../llm-infrastructure/2026-aws-reinvent-agent-fleet-cost-controls.md).

The [slide collection from the same event](2026-ai-builders-day-slide-collection.md) covers six additional talks on routing, memory correction, evaluation, and auditing.

[Theme index](README.md)
