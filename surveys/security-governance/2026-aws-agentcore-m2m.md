**English** | [日本語](2026-aws-agentcore-m2m.ja.md)

# How unattended coding agents reach models through AgentCore

## Overview

[The AWS walkthrough](https://aws.amazon.com/jp/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/) from December 29, 2026 gives Claude Code in CI a way to call models without interactive browser login. The [earlier guardrails note](2026-aws-agentcore-third-party-guardrails.md) covered inspection of actions. Here the focus is caller identity and permission to invoke models.

### Two authentication steps

AgentCore Identity manages the OAuth client secret and obtains a short-lived JWT from Cognito using the client credentials grant. The container configuration names the credential provider. Claude Code presents the JWT to Gateway, which checks the signature, client and scope before using its own IAM role to call Bedrock. The runtime role has no Bedrock permissions. The caller invoking the sample runtime still needs IAM permissions and must identify a user.

### When access ends

Disabling the client stops issuance. Existing JWTs remain usable until expiry. The sample obtains a token for each turn and starts a fresh Claude Code process. A long-lived process can outlast the token it reads at startup. AWS suggests a proxy that handles token freshness per request.

## Six practical steps

1. Issue clients at the team or workload level needed for attribution and revocation.
2. Specify accepted clients and scopes on Gateway.
3. Review runtime and gateway roles separately.
4. Configure model targets explicitly if agents should see only a subset of the gateway role’s models.
5. Test a long job across token expiry.
6. Record both the time issuance stops and when outstanding tokens expire.

## Sources and scope

Added 2026-12-30 JST. Checked the [developer guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-targets-inference.html) and [sample README](https://github.com/awslabs/agentcore-samples/tree/main/01-features/02-host-your-agent/01-runtime/04-coding-agents/07-claude-code-with-gateway-inference-targets). Deployment and revocation were not tested on AWS.

[Topic index](README.md)
