**English** | [日本語](2026-aws-agentcore-third-party-guardrails.ja.md)

# Using third-party guardrail detections to govern Amazon Bedrock AgentCore actions

## Overview

[AWS’s December 23 article](https://aws.amazon.com/jp/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/) describes general availability of third-party guardrails in AgentCore policy. Launch providers were Check Point, Netskope, Rubrik, SentinelOne and Zscaler. CrowdStrike support was planned. The [regional table](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-guardrails-in-policies.html#guardrails-regional-availability) lists Tokyo for third-party checks, streamed responses and request masking.

### Who makes the decision?

Coverage depends on traffic passing through AgentCore Gateway and matching the actions and data paths in policy. Customers register an existing provider subscription and manage credentials through AgentCore Identity. The provider inspects selected content. AgentCore evaluates detections and Cedar conditions to allow or deny the action. Teams can specify individual detectors and thresholds or use a managed provider profile. The [provider reference](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-third-party-guardrails-reference.html) lists available checks and return values.

### Log-only evaluation still sends content

AWS starts with `LOG_ONLY`, which records would-be decisions without blocking requests. Checks still run, so use content approved for external processing from the start. CloudWatch denial counts alone cannot identify false positives. Compare decisions with labeled examples of both legitimate and disallowed requests before switching to `ENFORCE`.

The [developer guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-third-party-guardrails.html) describes fail-closed enforcement. Provider unavailability or authentication errors deny the affected request or response and terminate an active stream. Each streaming evaluation sends all text received so far. A long response can trigger multiple synchronous calls, so estimate rate limits, latency and charges using representative output lengths.

## Six practical steps

1. Map actions routed through the gateway and paths outside it.
2. Check selected fields and provider retention terms.
3. Run labeled allow and deny cases in log-only mode.
4. Compare gateway decisions with provider detection details.
5. Measure call counts and provider latency on long responses.
6. Check the impact of an outage and what users will see.

## Sources and scope

Added 2026-12-25 JST. Checked the AWS article, regional table, provider reference and failure semantics. Regional feature availability does not establish third-party data residency. Contracts, processing locations, costs and false-positive rates remain unverified.

[Topic index](README.md)
