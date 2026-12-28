**English** | [日本語](2026-bedrock-managed-agents-openai.ja.md)

# Separating invoice checks from payment authority in Bedrock Managed Agents for OpenAI

## Overview

[The December 28 AWS walkthrough](https://aws.amazon.com/jp/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/) expands on the [re:Invent announcement](../articles/2026-openai-aws-reinvent-bedrock-fde.md). Amazon Bedrock Managed Agents for OpenAI (BMA) runs the Codex loop, inference and session storage on Bedrock. Commands and local tools run on customer-controlled compute such as AgentCore Runtime or a self-hosted machine.

### Two turns for one invoice

A supplier bills $18,400 for 400 units ordered at $16,000 in total. The agent checks the order and delivery records and puts payment on hold over the $2,400 discrepancy. When a correction arrives, the application starts another turn in the same session. The agent can verify the amount and clear the hold. A person pays. This separation comes from how the example grants tools to the agent.

### Case boundaries and access rights

The [AWS security guide](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html) describes no per-user isolation in preview. Principals with the relevant IAM permissions in the same account and Region can view, use and delete sessions and saved agents created by others. A session per invoice keeps history together. Restricting a reviewer to assigned invoices requires separate controls.

Bedrock retains conversation items and events in the session Region until deletion and does not send session data to OpenAI. Inference follows the profile, so a `global.` profile can use other commercial Regions. Deletion blocks access immediately. Erasure starts after 28 days and finishes within 31 days. Tool outputs in S3 or other systems remain.

[AWS lists](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html) Mumbai, Northern Virginia, Ohio and Oregon for the preview. Tokyo is absent. Check availability separately for the [Claude offering](2026-anthropic-claude-managed-agents-bedrock-preview.md). AWS charges for inference and resources used, with no separate preview fee for BMA.

## Six practical steps

1. Map invoice IDs to session IDs in the application.
2. Distinguish the caller, BMA session role and tool execution identity.
3. Grant checking and hold operations without a payment mechanism.
4. Verify that reviewers cannot see cases assigned to others.
5. Check storage location and inference geography separately.
6. Export required audit records and plan separate cleanup for sessions and external files.

## Sources and scope

Added 2026-12-29 JST. Reviewed the AWS post and guides on [prerequisites](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.html), IAM, retention, Regions and pricing. The invoice is illustrative. I did not verify account eligibility, deployed permissions or actual charges.

[Topic index](README.md)
