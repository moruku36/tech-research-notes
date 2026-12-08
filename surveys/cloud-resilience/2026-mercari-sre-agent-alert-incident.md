**English** | [日本語](2026-mercari-sre-agent-alert-incident.ja.md)

# Mercari’s SRE Agent for alert triage and incident response

## Overview

- Mercari’s hatappi describes changing who starts alert investigation. Rather than page a person first and then ask AI for help, the design starts triage at intake and brings in a person for clear impact, approval, or a stalled workflow.
- The talk separates proactive investigation when impact is unclear from the incident response loop when impact is evident. The proactive loop can escalate to the incident loop.
- A redacted example shows a structured root-cause analysis in Slack and a graph of observations and hypotheses. It does not establish diagnostic accuracy, time saved, or deployment coverage.

## Six practical points

- Define what evidence should page a person immediately and what permits a time-limited investigation first. Never equate unknown impact with no impact.
- Collect basic alert context with deterministic code, then record the routing choice against a case ID so a responder can reconstruct the handoff.
- Set stage-specific deadlines outside the agent and exercise the on-call fallback when classification, tooling, or the agent itself is unavailable.
- Treat logs and alert text as untrusted. Keep external service credentials out of the agent and have a gateway enforce case-scoped access.
- Set delegation per service and operation. Start with evidence collection or a proposed change, and require approval for actions that change production until validated.
- Use consistent tags and log levels. Measure missed or late escalations, validated diagnoses and their latency, and alert recurrence rather than just output volume.

## How the workflow is described

| Stage | What the slides show |
| --- | --- |
| Routing and execution (slides 13, 15–17) | A webhook feeds Case Intake. It collects alert context without AI and uses a Decisions API to choose the initial loop. Case Dispatcher starts an agent session on Nova per event rather than keeping an agent running. Case state and history are shared across components. |
| Report and handoff (slides 18, 20–22) | The illustrated Slack report separates impact, likely cause, next actions, and unknowns. Case Watchdog and PagerDuty escalation policy are shown as routes for notifying a person when time runs out. External tools go through an MCP gateway with per-tool scoping, illustrated by writes limited to the case’s Slack thread. Delegation is described as manual, approval-gated, or automatic per operation. |
| Measurement and plans (slides 23–26) | The speaker proposes measuring root-cause accuracy and time to diagnosis, PR merge rate, and recurrence of the same alert. Feature-flag changes, rollbacks, incident reports, and reusing past outcomes as memory are future extensions. The deck does not publish measurements for the proposed metrics or confirm general autonomous remediation. |

For a trial, compare the same alert classes against the existing on-call workflow and measure the cost of a missed or delayed page explicitly. A useful diagnosis that arrives after the mitigation window is not a successful first response.

## Sources and review scope

- On 2026-12-09 JST, checked the 28-slide Speaker Deck transcript and inspected the loop, architecture, redacted example, safeguards, metrics, and roadmap slides as images. The linked agenda places hatappi at Mercari’s SRE Meetup on December 8, 2026.
- Google’s description of its Decisions API provides context for choosing among pre-set outcomes, not evidence of Mercari’s exact model, thresholds, or routing accuracy. Mercari’s earlier IBIS write-up is background, not evidence that this agent uses the same implementation.
- No internal logs, configuration, code, or comparative outcome data were reviewed. The safeguards were not independently tested.
- [Talk slides](https://speakerdeck.com/hatappi/mercari-sre-agent-alert-incident-550ee83c-3de0-48d9-b68d-9577e28b9601) · [Mercari’s event listing](https://mercari.connpass.com/event/412578/) · [Google’s Decisions API announcement](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/) · [Mercari’s earlier IBIS engineering write-up](https://engineering.mercari.com/en/blog/entry/20250206-llm-sre-incident-handling-buddy/)

## Related note

[OpenAI Performance Factory](2026-openai-performance-factory-regression-workflow.md) describes a separate workflow that investigates regressions and leaves release decisions to humans.
