**English** | [日本語](2026-aws-governed-bedrock-inference.ja.md)

# Governed Amazon Bedrock inference and its enforcement boundaries

## Overview

- An AWS walkthrough describes a non-production sample for shared sign-in and inference controls across supported Amazon Bedrock clients.
- In the direct federation path, AWS STS provides temporary credentials, IAM scopes model and Regional access, and clients invoke Bedrock directly. The sample is not an inline inference proxy.
- The optional user budget gates credential issuance in the client helper. It is not a hard per-request limit, and server-side usage metering records activity rather than stopping requests.

## Six practical points

- Separate interactive user federation from unattended workloads, which need their own workload identity.
- Document the allowed models and runtime endpoints in IAM rather than relying on the client’s model picker.
- Check both the request Region and possible processing Regions. Validate geographic profiles and organization-level restrictions against residency requirements.
- Treat quota checks, issued credential lifetime, and billed spend as separate controls. Reconcile metered use with billing rather than treating estimates as charges.
- Verify which accounts, Regions, models, and APIs are covered before enabling account-level Guardrails.
- In a non-production account, test expected allows and denies, identity attribution, and quota behavior separately before considering production adoption.

## Enforcement points in the documented sample

| Layer | What it does | Limit to retain |
| --- | --- | --- |
| Direct OIDC federation and IAM | AWS STS validates identity and issues temporary credentials. The federated role limits model and Regional access and denies the Mantle endpoint in the walkthrough. | A different identity path, such as IAM Identity Center, needs equivalent scoping on its own permission set. |
| Optional quota and telemetry | The helper checks quota before issuing fresh credentials. The walkthrough counts Claude Code telemetry by default. Invocation-log metering can cover more clients when enabled. | A budget decision does not revoke issued credentials or block each inference call. Client telemetry is not a complete accounting source. |
| Optional account-level Guardrails | Bedrock applies a configured guardrail to in-scope runtime invocations by account and Region. | Other workloads can be affected. The authors did not verify enforcement for the OpenAI Responses API calls made by Codex CLI. |

A request’s source Region is not necessarily the processing Region. AWS’s documentation distinguishes geographic profiles, which route within their defined geography, from global profiles, which can use supported commercial Regions worldwide. The sample can admit global profiles from an allowed source. Validate the inference profile and organization policy as well as the client settings.

## Sources and review scope

- Jorge Segura Muñoz and Jaime Lecocq, AWS Machine Learning Blog, 2026-12-07. On 2026-12-08 JST, checked the walkthrough, the linked sample README at a fixed revision, and the relevant Bedrock documentation. The Japanese-locale URL identifies the English article as canonical.
- No stacks were deployed. Actual denial, quota accounting, billing, and API-specific Guardrails behavior were not tested.
- [AWS walkthrough](https://aws.amazon.com/blogs/machine-learning/build-a-governed-generative-ai-inference-solution-on-amazon-bedrock/) · [Japanese-locale URL](https://aws.amazon.com/jp/blogs/machine-learning/build-a-governed-generative-ai-inference-solution-on-amazon-bedrock/) · [Sample README at a fixed revision](https://github.com/aws-samples/sample-governed-generative-ai-inference-solution-on-amazon-bedrock/blob/c0c8ae3a90240b75f32e22d44ae9ed81b5993b7b/README.md)
- [Cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html) · [Guardrails enforcement](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-enforcements.html)

## Related note

[The AWS IAM preview for agent and workload identity](2026-aws-iam-agent-workload-identity-preview.md)
