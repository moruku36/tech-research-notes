**English** | [日本語](2026-anthropic-workload-authorization-grant.ja.md)

# Anthropic’s Workload Authorization Grant and the limits of agent identity

## Overview

- Anthropic describes Workload Authorization Grant (WAG) as an alternative to handing agents shared credentials for external tools. A trusted workload identity provider signs a short-lived JWT for an agent. The destination authorization server verifies it and, if policy permits, issues the access token that the agent presents to the protected service.
- The draft makes issuer registration the starting point. It does not require OAuth client registration for each agent, but it also does not give every agent from a trusted issuer access. The destination still decides which agents and scopes to allow. WAG identifies a workload acting on its own behalf, not a user delegating their authority.
- Anthropic announced public beta support in Claude Tag and private beta support in hosted and self-hosted Claude Managed Agents. The corresponding IETF document was an active individual Internet-Draft (`-02`), not an IETF-endorsed standard or a published RFC.

## Six practical points

- Register only the intended issuer and tenant. Verify the signature, audience, and expiry before applying authorization policy.
- Key identity and audit records by issuer and subject (`iss`, `sub`), not an agent’s display name or subject alone.
- Default to deny. Grant narrow scopes at the destination and enforce resource-level rules there even when the assertion asks for more.
- Keep service identity distinct from user delegation. Require separate evidence of user authority or approval for sensitive actions that depend on it.
- Link destination logs to agent-session and tool-call events. An agent identity alone does not identify a particular run.
- Test denial of new grants separately from rejection of already issued access tokens. Measure how long existing access lasts after permission is removed.

## Sources and verification scope

- Reviewed on 2026-12-09 JST. Compared the announcement’s text, the draft on issuer registration, token issuance and security, and the Claude Managed Agents client and server documentation. Did not run a token exchange, test revocation, or reproduce the vendor-reported partner and customer deployments.
- [Anthropic’s December 8 announcement](https://claude.com/resources/articles/workload-authorization-grant) and [submitted `/ja/` URL](https://claude.com/ja/resources/articles/workload-authorization-grant), which points to the English canonical URL.
- [IETF Datatracker status](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/) and [version `-02`, dated November 2](https://datatracker.ietf.org/doc/html/draft-carleton-workload-authz-grant-02). [RFC 7523](https://www.rfc-editor.org/rfc/rfc7523) is background on JWT bearer grants, not the WAG specification.
- Claude Platform Docs for [using workload authorization grants](https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants) and [accepting workload authorization grants](https://platform.claude.com/docs/en/managed-agents/accept-workload-authorization-grants).

## What the evidence supports

The docs make the beta concrete. In Claude Managed Agents, a vault credential names the destination, but each agent gets its own access token for that credential. Sessions of the same agent using that credential share the token. This supports agent-level attribution, not session-level attribution by the token alone. Likewise, stopping new exchanges does not by itself invalidate tokens already issued. The destination’s expiry and revocation enforcement determine when existing access stops. Neither cross-vendor compatibility nor revocation timing was verified here.

## Related note

[The AWS IAM preview for agent and workload identity](2026-aws-iam-agent-workload-identity-preview.md) covers a separate mechanism that distinguishes caller identity from role permissions.
