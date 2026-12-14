**English** | [日本語](2026-deepseek-flash-1214.ja.md)

# DeepSeek V4.1 Flash 1214: a model change behind the same API name

## Overview

- **API rollout.** The December 14 changelog says that DeepSeek moved the official web app, mobile app and API to V4.1-Flash-1214. The documented API name is still `deepseek-flash`, and DeepSeek reports unchanged call syntax and rates. The pricing page says the legacy `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` names also serve 1214. These aliases provide continuity for callers and do not pin the old checkpoint. [Chinese changelog](https://api-docs.deepseek.com/zh-cn/updates/) · [Model and pricing docs](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/)
- **Evaluation.** DeepSeek’s model card reports that Terminal-Bench 4.1 went from 39.2 on 1017 to 61.1 on 1214, and OSWorld 2.1 from 74.9 to 83.3 on the official 82-task offline subset. The card specifies Claude Code for the new checkpoint’s coding-agent scores and cites results from other reports for some comparator models. DeepSeek attributes shorter task completion to parallel tool calls at similar overall output length. [Model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
- **Computer use.** DeepSeek describes the model working with a separate agent harness and computer-use backend. The release lists supported combinations and links the downloadable checkpoint. Its demos describe specific workflows. Behavior and permissions depend on the actual harness and backend used. [DeepSeek release](https://api-docs.deepseek.com/zh-cn/news/news261214/)

## Six practical points

- Record the resolved checkpoint and run regression checks even when the API name stays fixed.
- Keep benchmark version, task subset, harness and tool access comparable.
- Record total elapsed time, retries and token use per successful task.
- Check that parallel tool calls preserve ordering where actions depend on each other.
- Scope computer access to the task and require confirmation before consequential actions.
- Compare billed usage under the relevant cache and time-band conditions.

## What remains unverified

The provider’s scores and timing do not establish the gains for a different app or harness. The OSWorld subset and model configuration must match before comparing results with another product such as Skydive. The release’s internal engineering evaluations concern tasks that support model training. They do not show that the model independently completed a recursive self-improvement cycle. [Model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) · [DeepSeek release](https://api-docs.deepseek.com/zh-cn/news/news261214/)

## Sources and verification scope

- DeepSeek, [Chinese change log](https://api-docs.deepseek.com/zh-cn/updates/), focused on the 2026-12-14 entry. Checked the entry, [release](https://api-docs.deepseek.com/zh-cn/news/news261214/), [model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214), and [model and pricing docs](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/) on 2026-12-15 JST. No live API call, benchmark rerun, or computer-use test was performed.

## Related notes

- [OpenAI Skydive and computer-use latency](../human-ai-collaboration/2026-openai-skydive.md)
- [DeepSeek API pricing and OpenRouter provider changes](2026-deepseek-api-pricing-openrouter-provider-switches.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
