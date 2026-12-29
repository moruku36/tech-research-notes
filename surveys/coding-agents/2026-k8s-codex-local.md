**English** | [日本語](2026-k8s-codex-local.ja.md)

# Running Codex on local Kubernetes and reviewing commit history before a push

## Overview

[かいもの’s December 29 account](https://zenn.dev/nakamuloud/articles/k8s-codex-local-agentic-dev) starts with a familiar problem. The same `npm test` command can run different code as repository scripts change. Reviewing every dependency on each invocation is impractical, so the author limits what the environment and its external tools can do.

### Who can change the rules?

Apple container runs one Linux VM on a Mac. Codex and each MCP server occupy separate Kubernetes pods inside it. CiliumNetworkPolicy specifies connections from Codex to each server and from each server to external services separately. Codex lacks permission to create pods or change network policies. Argo CD syncs from main, so editing a manifest on a working branch alone cannot change the live policy.

### What can a connected tool do?

- **AWS** — To count running instances, only the AWS MCP pod receives temporary credentials for a role with ViewOnlyAccess. The author obtains them on the Mac and mounts them as a Kubernetes Secret. They remain usable until expiry. Direct retrieval from STS using a service account is a future plan.
- **Git** — The author’s Git MCP inspects every outgoing commit. Any change under `.github/` holds the push for human review in a browser on the host. Removing a CI test step in one commit and restoring it in the next leaves no net change to that file. Both commits still travel with the push, which explains the choice of review unit.

## Six practical steps

1. Inventory credentials on the host and list permissions needed for the task.
2. Record who initiates each connection and its destination.
3. Limit external actions and credential distribution per MCP server.
4. Separate permission to edit a branch from permission to change live policy.
5. Evaluate each outgoing commit when publishing history.
6. Test a change followed by a revert in a disposable repository and verify that the push pauses.

## Sources and scope

Added 2026-12-30 JST. Consulted the article and [the author’s related talk](https://speakerdeck.com/shoppingjaws/intent-as-code). Checked [Apple’s Cilium example](https://github.com/apple/container/blob/1.8.0/docs/cluster.md#example-cilium), [Cilium DNS policies](https://docs.cilium.io/en/stable/security/dns/) and [AWS ViewOnlyAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/ViewOnlyAccess.html). The author’s network enforcement and Git MCP implementation were not independently tested.

[Topic index](README.md)
