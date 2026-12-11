**English** | [日本語](2026-anthropic-claude-managed-agents-bedrock-preview.ja.md)

# Claude Managed Agents for Amazon Bedrock and its preview boundaries

## Overview

- Claude Managed Agents for Amazon Bedrock is in public preview, with AWS operating the agent loop and processing data.
- Prompts, outputs, session history, and memory stay within AWS. Tools and code execution environments stay in the customer's AWS account.
- AWS documents preview Regions and boundaries for project isolation, retention, and API compatibility.

## Six practical points

- Tokyo is among the preview Regions. Match the workload to a listed endpoint.
- AgentCore Runtime uses one container per session. AgentCore Gateway applies the customer-defined IAM roles to tool access.
- Preview projects have no per-user isolation within a project. Check session container isolation and data access separately.
- Session transcripts, events, and memory stores are retained until deleted. Define retention and deletion responsibilities.
- Check CloudTrail records and contractual audit rights. AWS states that customer audit rights do not apply during preview.
- There is no extra Managed Agents fee. Bedrock model usage and the AWS resources used by the agents are billed.

## Source and review scope

- Anthropic announcement dated 2026-12-02 and AWS availability announcement dated 2026-12-01. Reviewed the official English Anthropic article and AWS documentation on 2026-12-03 JST. No deployment was tested.
- [Japanese URL supplied](https://claude.com/ja/resources/articles/claude-managed-agents-for-amazon-bedrock)
- [Anthropic announcement reviewed](https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock)
- [AWS availability announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/)
- [AWS preview limitations](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html)

## Preview compatibility

AWS lists session budgets and the Files API among the Anthropic API features outside the preview. Review project roles and the visibility of mounted storage even when the tool environment is in the customer's account.

## Details from the December 11 AWS walkthrough

- Built-in tools run on AgentCore Runtime or a self-hosted tool runner. The application runs custom tools. The service calls AgentCore Gateway for MCP tools as the session IAM role. A file read by the runner can reach the service as a tool result.
- AWS describes Auto for built-in and MCP calls as model review. Choose Always ask for human approval. Commands run with the runner's OS user permissions, so restrict the files, credentials, and network the runner can reach.
- The reference lists an eight-hour lifetime from startup for the AgentCore Runtime container. An active call can stop and restart from the beginning in a replacement container. Make writes to external systems safe to retry.

Checked the [AWS walkthrough](https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/), [submitted Japanese-locale URL](https://aws.amazon.com/jp/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/), [user guide](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html), and [API reference](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-reference.html) on December 12, 2026 JST. Deployment behavior remains unverified.

## Related notes

[Claude deployment options on AWS and AWS AI Factories](2026-anthropic-claude-aws-deployment-options.md)

## A small proposed check

Use a test project and non-sensitive data to check data visibility by role, recovery after an approval wait, CloudTrail events, and the state after session deletion.
