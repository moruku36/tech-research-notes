**English** | [日本語](2026-azure-sre-agent-inference.ja.md)

# Where Azure SRE Agent sends incident context for inference

## Overview

[Microsoft’s December 23 announcement](https://techcommunity.microsoft.com/blog/appsonazureblog/azure-sre-agent-expands-inference-options-with-anthropic-eu-data-zone-and-openai/4584936) describes how users select a provider and Azure SRE Agent normally picks a model within it for each task. Existing agents retain their settings until changed.

### Defaults in Japan and Europe

New agents in Japan East default to global Anthropic processing. Selecting OpenAI Direct there also uses a global endpoint. East Asia is a separate Azure region where Azure OpenAI is the default and OpenAI Direct is unavailable.

In supported European regions, new agents default to OpenAI Direct. Eligible requests from UK South and UK West are processed in the EU and EFTA, outside the UK. Azure OpenAI keeps GPT inference on Azure. Both routes charge the same Azure Agent Unit (AAU) rates for the same GPT model.

### Keeping Claude inference in the EU

Explicitly select Anthropic’s EU data zone in supported European regions excluding both UK regions. With API version `2026-11-01-preview`, set `properties.defaultModel.dataResidency` to `DataZone`. Omitting it selects global processing on creation and retains the setting on update. Changing providers clears it.

The [pricing example](https://learn.microsoft.com/en-us/azure/sre-agent/pricing-billing) raises one million Claude Opus 5.5 input tokens from 80 to 88 AAUs. Only token usage carries the 10% premium. When reviewing costs with the [FinOps plugin](2026-azure-sre-agent-finops-plugin.md), budget separately for always-on charges.

## Six practical steps

1. Identify where incident logs may be processed.
2. Check provider availability for the region and subscription.
3. Read each existing agent’s settings.
4. Test API creation and updates separately.
5. Recheck the EU setting when switching back to Anthropic.
6. Reconcile tokens and always-on charges separately.

## Sources and scope

Added 2026-12-27 JST. Checked the announcement and Microsoft Learn on [regions](https://learn.microsoft.com/en-us/azure/sre-agent/supported-regions), [provider settings](https://learn.microsoft.com/en-us/azure/sre-agent/model-provider-selection), [processing locations](https://learn.microsoft.com/en-us/azure/sre-agent/data-privacy) and pricing. Subscription-specific availability, live routing and billing were not tested.

[Topic index](README.md)
