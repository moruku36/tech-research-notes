**English** | [日本語](2026-microsoft-agent-365-connected-platforms.ja.md)

# Microsoft Agent 365 visibility and controls for third-party agents

## Overview

Microsoft’s December 16, 2026 article describes Connected Platforms, which synchronizes eligible third-party agents into the Microsoft 365 agent registry while they continue to run on their source platforms. The update covers a guided connection setup in preview, an Agent ID rollout across 11 named platforms, and risk signals for supported agents. Microsoft Learn documents the narrower conditions for telemetry, identifiers, administrative actions, and enforcement. [Microsoft article](https://techcommunity.microsoft.com/blog/agent-365-blog/how-microsoft-agent-365-brings-third-party-agents-into-view/4583016) · [Connected Platforms](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/connected-platforms)

## Six practical points

1. Reconcile the registry with the source platform. Record connected accounts, projects or workspaces, the last successful sync, and the owners. Removed connections keep their last synced entries, and source-side deletions can leave stale entries. [Connected Platforms](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/connected-platforms)
2. Check the capability matrix for each connector. The December rollout announcement names 11 platforms. The reviewed Learn matrix still lists Agent ID for SAP and secretless authentication for Claude Managed Agents as coming soon. Organization-wide scope and workload identity federation depend on the connector. [December announcement](https://techcommunity.microsoft.com/blog/agent-365-blog/how-microsoft-agent-365-brings-third-party-agents-into-view/4583016) · [Learn capability matrix](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/connected-platforms#management)
3. Verify which telemetry the platform actually exports. Activity is in preview and can include sessions, exceptions, runtime, and tool calls when supplied by the source. Check coverage, collection settings and provider query charges. [Third-party observability documentation](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/third-party-agent-observability)
4. Record the agent’s sign-in identity separately from its registry identifier. In supported discovery scenarios, Entra assigns a stable identifier linked to the original agent. The documented third-party runtime enforcement path is the private-preview Global Secure Access AI Connector for eligible Amazon Bedrock traffic. [Microsoft Entra documentation](https://learn.microsoft.com/en-us/entra/agent-id/discovered-agents)
5. Check where a requested action takes effect. Most connection operations read source data. An administrator can perform a supported lifecycle action, such as suspension for Databricks Unity Gateway in preview, if the source grants the optional permission. Removing a registry entry by itself can leave the source agent running. [Lifecycle operations](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/connected-platforms#where-you-manage-a-synchronized-agent)
6. Verify risk signal coverage for the actual agent type. Microsoft’s preview combines Defender, Entra and Purview signals. The reviewed Learn coverage table excludes agents running in third-party clouds from Dynamic Agent Risk. Partner signals through Sentinel were announced, with delivery dependent on each integration. [Risk coverage](https://learn.microsoft.com/en-us/entra/id-protection/concept-risky-agents) · [Microsoft article](https://techcommunity.microsoft.com/blog/agent-365-blog/how-microsoft-agent-365-brings-third-party-agents-into-view/4583016)

## Sources and verification scope

- Read the [canonical Microsoft article](https://techcommunity.microsoft.com/blog/agent-365-blog/how-microsoft-agent-365-brings-third-party-agents-into-view/4583016) on December 17, 2026 JST. Cross-checked the [Ignite announcement](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753), Learn’s [connector matrix and lifecycle operations](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/connected-platforms), [observability preview](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/third-party-agent-observability), [discovered agent identifiers](https://learn.microsoft.com/en-us/entra/agent-id/discovered-agents), and [risk assessment coverage](https://learn.microsoft.com/en-us/entra/id-protection/concept-risky-agents).
- Tenant-level completion of the December rollout, actual sync intervals, end-to-end telemetry coverage, and enforcement behavior were not tested.

Related reading covers the [Ignite 2026 product context](../articles/2026-microsoft-ignite-frontier-ecosystem.md) and [Microsoft’s December reference architectures](2026-microsoft-mcra-december.md).

[Theme index](README.md)
