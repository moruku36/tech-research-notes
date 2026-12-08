**English** | [日本語](2026-aws-strands-box-agentcore-isolation.ja.md)

# Strands Box on AWS AgentCore and what each isolation layer enforces

## Overview

- AgentCore Runtime gives each session a Firecracker microVM. Inside it, Strands Box uses OS isolation and Dogwood rules to limit file, command, HTTP, and MCP operations. The two layers protect different boundaries, and Box shares the microVM’s kernel.
- For the described deployment, an AgentCore gateway outside the microVM attaches downstream tool credentials to approved destinations. The default `contained` profile is not the same as `private-vpc`. The latter adds network isolation without an internet route. When enabled, AgentCore Memory is reached directly through AgentCore, not through the Box gateway.
- The generated gateway does not enforce Dogwood rules. AWS’s walkthrough shows an authenticated, read-only GitHub request, not proof that the sandbox withstands compromise or that a permitted operation is appropriate for the user’s intent.

## Six practical points

- Define what each of Dogwood, the runtime execution role, the gateway, and the network must block if the other layers fail.
- Keep tool secrets outside the agent, and give downstream credentials and the runtime role only the permissions they need.
- Start with default-deny rules. Test allowed and denied file access, commands, and tool calls using representative tasks.
- Verify deployed egress, endpoint policies, and any direct Memory path separately from local policy tests.
- Enforce boundaries for sensitive writes at the gateway or target service rather than relying solely on in-Box policy.
- Correlate Box’s policy verdicts with gateway and resource logs. A permit verdict is not evidence that the intended business action succeeded.

## Sources and verification scope

- Reviewed on 2026-12-09 JST. Compared the AWS walkthrough with the AgentCore developer guide and the Strands Box limitations. No AWS deployment, independent containment test, or credential-isolation test was performed.
- [AWS Machine Learning Blog, 2026-12-08](https://aws.amazon.com/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/) and [submitted Japanese-region URL](https://aws.amazon.com/jp/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/).
- [AgentCore guide to Strands Box](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-get-started-box.html) and [Strands Box protection limits](https://strandsagents.com/docs/user-guide/box/limitations/).

## What the evidence supports

The same Box policy can be exercised locally and in Runtime, but the enforcement environment differs. In the walkthrough, allowed local calls go directly to destinations, whereas the deployed version uses the gateway and optional VPC. Treat the local test as evidence about policy behavior, not verification of the deployed network or credential boundary.

## Related note

[Anthropic’s Workload Authorization Grant](2026-anthropic-workload-authorization-grant.md) addresses how a destination recognizes an agent. It is a separate problem from containing execution.
