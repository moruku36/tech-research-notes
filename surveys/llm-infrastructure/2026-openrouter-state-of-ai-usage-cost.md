**English** | [日本語](2026-openrouter-state-of-ai-usage-cost.ja.md)

# OpenRouter State of AI 2026: agentic traffic and blended cost

## Overview

- OpenRouter’s annual report covers 3.13 quadrillion tokens and about 209 billion generations from December 2025 through November 30, 2026. A generation is one model API request that returned a response. The totals describe this gateway, not all inference.
- Keys classified as agentic accounted for much more token volume than request volume. The classifier describes monthly key usage, not whether a person supervised it or whether a task was completed.
- Across the paid series, spend per million tokens fell, but total spend rose. A lower blended unit price does not imply that a completed task became cheaper.

## Six practical points

- Budget by successful task and retain its request count, model/provider, total billed cost, retries, and latency.
- Split uncached input, cached input, and output in cost telemetry. Test prompt reuse with representative workloads.
- Compare open- and closed-weight options at the same acceptance criteria and latency target, not on share or sticker price alone.
- Measure routing outcomes by provider and model pair. A low input rate can lose to better cache reuse or fewer retries.
- Calibrate behavioral key labels against known workloads if using them to set budgets or to report automation adoption.
- Record the time window and whether the denominator is tokens, generations, spend, accounts, or successfully completed tasks.

## What the published data show

| Measure | OpenRouter’s result and boundary |
| --- | --- |
| Annual gateway totals (Fig. VIII.1) | 3.13 quadrillion input and output tokens and 209.3 billion generations in Dec 2025–Nov 2026. The preceding Dec–Nov period had 127.1 trillion tokens and 30.1 billion generations. |
| Agentic traffic (Figs. III.2–III.3) | Agentic keys went from 19% of charted tokens in Dec 2025 to about 79% in Nov 2026. In November they represented about 54% of spend and 21% of generations in the same figure. Seven weighted behavior signals classify each key monthly. A score of at least 0.5 is agentic, below 0.25 is human, and the remainder is mixed among classified keys. |
| Open weights (Fig. IV.1) | In the week starting Nov 23, open-weight models were about 78% of tokens and 29% of spend in the figure, excluding stealth models. Token share is not revenue share or a quality ranking. |
| Paid unit price and spend (Figs. V.1, V.11) | From the week of Jan 5 to the week of Nov 23, spending per million paid tokens fell from about $0.88 to $0.14. Paid tokens rose about 52× and spend about 8.4×. This paid series excludes free models, BYOK, resellers, and internal accounts. The report’s decomposition attributes much of the blended decline to cache reuse and traffic mix. It is not a uniform list-price cut or a causal estimate for an individual workload. |

Direct vendor traffic, inference routed elsewhere, and local inference are outside the gateway view. The report does not demonstrate that the growth was mainly autonomous work, that it was productive, or that lower prices caused the increase.

## Sources and review scope

- Checked the canonical report body, its official Markdown and the published JSON values and definitions for the listed charts on 2026-12-09 JST. Stripe’s December 8 article is by OpenRouter’s Head of Insights and summarizes the same study, not an independent sample.
- Checked selected chart values against the report’s rounded figures. Did not have request-level records, rerun the classifier or decomposition, or inspect all interactive views.
- [OpenRouter report](https://openrouter.ai/state-of-ai/2026) · [Official Markdown](https://openrouter.ai/state-of-ai-2026.md) · [Chart data and definitions (JSON)](https://openrouter.ai/state-of-ai-2026.json) · [Stripe summary](https://stripe.com/blog/analyzing-quadrillions-of-tokens-processed-on-openrouter-2026)

## Related note

[DeepSeek API pricing and OpenRouter provider switches](2026-deepseek-api-pricing-openrouter-provider-switches.md) distinguishes a displayed endpoint price from a broader pricing change.
