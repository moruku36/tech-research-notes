**English** | [日本語](2026-deepseek-api-pricing-openrouter-provider-switches.ja.md)

# DeepSeek API pricing and OpenRouter provider switches

## Overview

- i10X compared daily OpenRouter model cards with provider-level rates to interpret apparent changes in DeepSeek pricing.
- The article traced several changes to different providers being shown on the card. It also reported a real repricing at Relace for V4 Pro 0423, an older checkpoint than V4 Pro 0813.
- A card price is not a quote for a request. The routed endpoint, cache hits, input/output mix, and time of day can change the bill.

## Six practical points

- Track the model checkpoint and endpoint variant separately from the card price. A provider switch and a rate change are different alerts.
- Estimate costs using separate counts for cache-hit input, cache-miss input, and output.
- For work that can wait, compare DeepSeek’s direct off-peak rate with provider rates for the same checkpoint.
- Keep promotional prices separate from regular rates. Check credit-purchase fees and taxes separately for budgeting.
- Use `provider.max_price` to filter on unit rates and choose an explicit fallback policy. A unit-price cap does not cap total spend.
- Check actual routing, billed cost, latency, and output quality on representative tasks before committing volume.

## What the article observed

Between the December 5 and 6 snapshots, V3.2's card output price fell from $0.80 to $0.42 per million tokens, a 47.5% decrease. i10X matched the two price pairs to SiliconFlow and Baidu, respectively. It found both pairs in the December 6 endpoint list (08:40 UTC). This explains why the card alone cannot prove a supplier cut. i10X had limited provider history, and this note did not reconstruct the historical snapshots.

The report attributed the V4.1 Flash 1017 card rate of $0.02 input / $0.20 output per million tokens to Sail Research, with 0% uptime for both endpoints in its 24-hour observation. OpenRouter’s page checked for this note still matched those prices but displayed different uptime figures. Both the Flash 1017 and Pro 0813 provider tables also showed a provider labeled DeepSeek. The December 6 observation does not establish which hosts or rates are available later.

## Comparison using the published rates

For V4 Pro 0813, the following estimates are recalculated from the official pages in USD. Each scenario assumes cache misses only and excludes promotional discounts, taxes, and platform fees.

| Route | Input / output per 1M tokens | 10M in / 1M out | 1M in / 2M out |
| --- | ---: | ---: | ---: |
| OpenRouter Relace | $0.1307 / $4.40 | $5.71 | $8.93 |
| DeepSeek direct, off-peak | $0.66 / $1.98 | $8.58 | $4.62 |
| DeepSeek direct, peak | $1.32 / $3.96 | $17.16 | $9.24 |

DeepSeek lists peak hours as Monday–Friday 01:00–04:00 and 06:00–10:00 UTC (10:00–13:00 and 15:00–19:00 JST), excluding Chinese public holidays. Other hours are half-price, including for cached input. For Flash 1017, the direct off-peak rates per million tokens are $0.003 for cache hits, $0.15 for cache misses, and $0.60 for output. The retired direct API aliases `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` now resolve to Flash 1017, not the older checkpoints.

## Sources and review scope

- Read the i10X News Desk article (published 2026-12-06 CET), including its examples and methodology. On 2026-12-07 JST, cross-checked direct rates and hours, the two OpenRouter provider tables, and routing behavior. Default routing weighs price and performance/reliability; `sort: price` and `:floor` bypass that default.
- No inference requests were sent. Actual routing, billing, performance, answer quality, and promotion end dates were not verified.
- [i10X article](https://i10x.ai/news/deepseek-api-pricing-december-2026-openrouter-provider-price-moves) · [DeepSeek official pricing](https://api-docs.deepseek.com/quick_start/pricing/) · [OpenRouter V4 Pro 0813](https://openrouter.ai/deepseek/deepseek-v4-pro-0813) · [OpenRouter V4.1 Flash 1017](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017) · [OpenRouter routing guide](https://openrouter.ai/docs/guides/routing/provider-selection) · [OpenRouter platform pricing](https://openrouter.ai/pricing)

## Related note

[Self-hosting LLMs versus paying for API inference](2026-shattered-self-hosted-llm-vs-api.md)
