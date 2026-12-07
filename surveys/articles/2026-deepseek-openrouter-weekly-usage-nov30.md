**English** | [日本語](2026-deepseek-openrouter-weekly-usage-nov30.ja.md)

# DeepSeek’s OpenRouter token and request rankings for the week of November 30

## Overview

- City News Service reports OpenRouter usage for 2026-11-30 through 2026-12-06, using both token volume and text requests.
- OpenRouter’s own weekly page shows DeepSeek V4.1 Flash 1017 first by model-variant token volume and DeepSeek first by model-author share of text requests.
- These are different measures of traffic routed through one platform. They are not market-wide usage shares, user counts, or model-quality scores.

## Six practical points

- Save the observation date, date window, platform, and metric when citing any leaderboard.
- Keep the per-variant token table separate from text requests grouped by model author.
- Record the full model variant rather than combining checkpoints on the basis of a shared display name.
- Check exclusions and bring-your-own-key (BYOK) adjustments before comparing traffic across providers and periods.
- Mark totals as reported unless they can be tied to the same primary dataset and denominator.
- Use usage rankings to identify candidates for testing. Choose a model using quality, latency, and cost per completed task on your own workload.

## What could be verified

| Metric | Scope and result | Verification |
| --- | --- | --- |
| Tokens by model variant | The weekly OpenRouter table through December 6 shows V4.1 Flash 1017 at 85.9 trillion and V4.1 Flash at 13.3 trillion, in first and second place. | Both rows checked against OpenRouter. |
| Text requests by model author | In OpenRouter’s complete week beginning November 30, DeepSeek led with 30.6% of text requests. | The share and rank checked against OpenRouter. |
| Platform-wide weekly totals | City News Service reports 235 trillion tokens and 8.16 billion text requests. | Reported totals, not independently verified against a primary aggregate. |

The two model variants sum to 99.2 trillion tokens on the rounded rows. Dividing by the article’s 235 trillion gives about 42.2%, consistent with its calculation for those two variants. This does not independently verify the denominator or count other DeepSeek variants. OpenRouter says its model token rankings add prompt and completion tokens, exclude private requests, and may cap eligible BYOK traffic. The dataset reference notes that provider tokenizers differ.

## Sources and review scope

- Zhou Weiran, City News Service, 2026-12-07. Read the publisher’s alternate-host copy and matched the reported leads to OpenRouter’s weekly rankings on 2026-12-08 JST. The older note covers a different week.
- Did not retrieve the underlying aggregate export, verify the reported streaks across weeks, or establish why demand changed. The live rankings page can change after this observation.
- [Publisher’s article](https://www1.citynewsservice.cn/articles/china-biz-buzz/tech/deepseek-tops-global-api-platform-in-both-token-volume-and-text-requests-zmab7l5n) · [OpenRouter weekly rankings and methodology](https://openrouter.ai/rankings?view=week) · [OpenRouter daily dataset reference](https://openrouter.ai/docs/api/api-reference/datasets/get-rankings-daily)

## Related note

[OpenRouter usage: reading a weekly token snapshot](2026-openrouter-weekly-token-volume.md)
