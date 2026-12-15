**English** | [日本語](2026-aws-deep-insight-production-harness.ja.md)

# Deep Insight’s production harness and what AWS measured

## Overview

- AWS’s December 15 case describes Deep Insight, a sample that turns a CSV and analysis request into a DOCX report. The managed design separates orchestration in Bedrock AgentCore Runtime from generated analysis in Fargate, uses ALB stickiness for session routing, and stores notes and outputs in S3.
- In one 22.5-minute session on 830 sales records from 14 days, AWS reports 79 Fargate executions totaling 19.8 seconds of code execution. The estimated cost was about $4.13, including about $4.09 for model tokens, using public April 2026 us-west-2 prices and the article’s model mix. This is a breakdown of one run.

## Six practical points

- Measure whether generated code and orchestration need separate resource or isolation boundaries.
- Check what state survives loss of a session or container and what must be recomputed.
- Keep durable intermediate results and define retry and cleanup behavior by session.
- Separate runtime, model, storage, and network charges in cost analysis.
- Test the human review timeout and the behavior when the reviewer or tool is unavailable.
- Evaluate representative concurrency and tail latency before setting production expectations.

## What remains unverified

- The example has a single traced session and no matched architecture comparison. Typical cost, tail latency, concurrent failure rates, and recovery after container loss remain unverified.
- AWS documents an eight-hour maximum for the AgentCore microVM session. The lifecycle limit and the retention of artifacts in S3 are separate properties.

## Sources and verification scope

- Read the English AWS post, checked the public sample’s managed layout, and cross-checked the runtime quota on December 16, 2026 JST. No deployment or billing reproduction was performed. [AWS article](https://aws.amazon.com/blogs/machine-learning/harness-engineering-in-practice-moving-deep-insight-from-development-to-production/) · [Sample repository](https://github.com/aws-samples/sample-deep-insight) · [AgentCore quotas](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/bedrock-agentcore-limits.html) [Submitted Japanese-locale URL](https://aws.amazon.com/jp/blogs/machine-learning/harness-engineering-in-practice-moving-deep-insight-from-development-to-production/)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
