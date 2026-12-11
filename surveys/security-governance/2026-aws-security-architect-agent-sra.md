**English** | [日本語](2026-aws-security-architect-agent-sra.ja.md)

# Security Architect Agent for AWS: assessment scope, plans, and approvals

## Overview

Released December 10, 2026, Security Architect Agent for AWS (SA3) is a local, open-source MCP server for assessing AWS Organizations environments against AWS Security Reference Architecture guidance and preparing an implementation plan. It supplies checks and workflows. The model in the user's MCP client writes recommendations, and the plan is not a deployed fix.

## Six practical points

1. Start with the read-only assessment in a test organization. Initial coverage is AWS Organizations structure and selected GuardDuty, Security Hub CSPM, Config, and CloudTrail settings, not all AWS controls.
2. Show unassessed checks explicitly. The recommended setup avoids granting SA3 a role in the management account, leaving checks that require that role unevaluated, not passed.
3. Review the operator and member-account IAM roles separately. Temporary credentials and narrow operator trust reduce exposure, but a read-only role can still reveal sensitive organization and security configuration.
4. Map data flow for the MCP client, not just the server. AWS says the local client sends prompts and tool results to the chosen model provider. A local MCP process does not make the whole workflow local.
5. Treat the Bedrock knowledge base, recommendations, and saved artifacts as separate elements. AWS describes confirmation before saving or exporting plans. Review the proposed architecture and approve actual infrastructure changes separately.
6. Budget for proposal review and rollout, not just generation. AWS's internal example, about 300 accounts, reports roughly one minute for assessment and under two minutes to obtain a prioritized plan. That is not remediation time or a compliance result.

## Evidence and limitations

In the three-account demonstration, SA3 identifies logging gaps and proposes an organization trail and a dedicated Log Archive account. This is an advisory example. AWS explicitly says SA3 does not assess or certify PCI DSS or other compliance, and the README notes that assessment scope can vary by region and accessible accounts.

## Sources and verification

[AWS Security Blog](https://aws.amazon.com/blogs/security/introducing-security-architect-agent-for-aws-an-mcp-server-for-aws-sra-alignment/), [submitted Japanese-locale URL](https://aws.amazon.com/jp/blogs/security/introducing-security-architect-agent-for-aws-an-mcp-server-for-aws-sra-alignment/), and [public SA3 repository README](https://github.com/awslabs/security-architect-agent). Read the launch article and cross-checked documented roles, coverage, and the approval/data boundary on December 11, 2026 JST. No installation, AWS assessment, or independent benchmark was performed.

Related: [Strands Box on AWS AgentCore](2026-aws-strands-box-agentcore-isolation.md) covers runtime isolation, a separate layer.

[Theme index](README.md)
