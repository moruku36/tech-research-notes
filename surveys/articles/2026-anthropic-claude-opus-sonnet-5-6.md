**English** | [日本語](2026-anthropic-claude-opus-sonnet-5-6.ja.md)

# Migrating to Claude Opus 5.6 and Sonnet 5.6 and measuring task costs

## Overview

[Anthropic’s December 21, 2026 announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) reports improvements in dense chart interpretation and spatial reasoning for Opus 5.6 and more reliable high-volume work for Sonnet 5.6. Paid Claude app plans include both models. Sonnet 5.6 is the Free plan default. The Claude Platform IDs are `claude-opus-5-6` and `claude-sonnet-5-6`.

[Standard prices](https://platform.claude.com/docs/en/about-claude/pricing) remain at 5.5 levels. Per million tokens, Opus costs $4 for input and $20 for output, while Sonnet costs $2 and $10 respectively. Anthropic says Sonnet 5.6 brings more tools into context and costs about 10% more in Claude Code at default settings. Both models reject requests that disable thinking.

## Six practical points

1. Test chart extraction and repetitive batch work separately, using the same inputs and rubric for both models.
2. Inspect outgoing requests for `thinking.type: disabled` injected by SDKs or shared defaults and remove it.
3. For Sonnet 5.5 workloads that disabled thinking, start with `low` effort and increase `max_tokens`. Measure latency and truncated responses.
4. Sonnet’s default effort moves from `high` in 5.5 to `medium` in 5.6. Compare both default settings and matched effort levels.
5. When resending a thinking block to Sonnet 5.6, preserve the preceding system prompt, tools and messages. Changes trigger HTTP 400 by default.
6. Include retries and tool usage when estimating total spend per accepted result.

## Sources and verification scope

- Added on 2026-12-22 JST. Checked access and cost examples in the [announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) and verified prices, thinking settings and history validation against the [pricing table](https://platform.claude.com/docs/en/about-claude/pricing) and [Sonnet 5.6 migration guide](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide).
- The 10% estimate applies to Anthropic’s Claude Code example at default settings. We did not call the API, reproduce benchmarks or verify customer bills.

[Theme index](README.md)
