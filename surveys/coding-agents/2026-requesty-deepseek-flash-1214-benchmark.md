**English** | [日本語](2026-requesty-deepseek-flash-1214-benchmark.ja.md)

# DeepSeek Flash 1214 on Requesty’s private Go benchmark

## Overview

Requesty’s December 16, 2026 article reports 113 of 129 tasks solved by DeepSeek V4.1 Flash 1214, or 87.6%, at a billed total of $14.86. That tied Claude Sonnet 5.5 and GPT-6 Astra for fourth in the article’s 36-model table. The ranking reflects Requesty’s private Go backend tasks and harness. The gateway operator ran the evaluation and recorded the bills. [Benchmark article](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark)

## Six practical points

1. Match the evaluation to the kind of work you do. Requesty uses changes to its own Go routing, billing, adapters and analytics. The agent starts from the commit before each change, in a separate container with an 80-turn limit. A solve requires all task-specific hidden tests and existing tests to pass. [Benchmark methodology](https://www.requesty.ai/coding-benchmark)
2. Give the same-day comparison the most weight. Requesty ran 1017 and 1214 once each on December 15 using the same tasks and harness, with 12 tasks running concurrently. 1017 solved 94/129 and 1214 solved 113/129, a 14.7 percentage-point increase. Both solved 91, with 22 solved only by 1214 and three only by 1017. Check paired results on your own difficult tasks. [Benchmark article](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark)
3. Check possible answer exposure before using the ranking. The harness flagged four successful 1214 runs and one successful 1017 run. Counting those flagged solves as unsolved while retaining all 129 tasks gives 109/129 (84.5%) and 93/129 (72.1%), respectively. This sensitivity check leaves the paired comparison positive. It cannot establish a revised rank without equivalent filtering for other models. [Benchmark caveats](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark)
4. Track billed cost for all attempts alongside cost per solve. At Requesty, 1214 cost $0.132 per solve using $14.86 divided by 113. The run included unsuccessful attempts, with a reported 96.6% prompt-cache share. Requesty’s $76.10 estimate for the same tokens without cache is a calculation. Check that your workload has a comparable cache profile before budgeting from the observed bill. [Benchmark cost breakdown](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark)
5. Time the whole task directly. For the 91 tasks both solved, Requesty reports median turns falling from 26 to 22. Requests through its gateway took a longer median time per call for 1214, despite higher output throughput. These aggregates describe different parts of the run. Record elapsed time and tool wait time per task on the serving route you plan to use. [Benchmark article](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark)
6. Keep the checkpoint and serving configuration in your evaluation record. Most other rows ran on earlier dates. Provider, price and deployment changes limit comparisons across those rows. The official DeepSeek release also reports improvements on different benchmark suites and describes the updated checkpoint behind its API aliases. [Requesty leaderboard and caveats](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark) · [DeepSeek release](https://api-docs.deepseek.com/zh-cn/news/news261214/)

## Sources and verification scope

- Reviewed Thibault Jaigu’s report, Requesty’s public methodology and original benchmark announcement, and the model provider’s release on December 18, 2026 JST. Recomputed the percentages and cost per solve above from the published figures. The 36-model table is from the December 16 article. The general leaderboard page reviewed here is labeled December 2 and shows 32 models. [Report](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark) · [Methodology](https://www.requesty.ai/coding-benchmark) · [Original benchmark announcement](https://www.requesty.ai/blog/requesty-coding-benchmark-2026)
- The 129 tasks are private. I did not rerun the harness or independently check individual traces, unflagged answer exposure, billing records, or rank stability under repeated runs.

Related notes cover [DeepSeek’s 1214 checkpoint rollout and model-card evaluations](../llm-infrastructure/2026-deepseek-flash-1214.md) and [DeepSeek prices and OpenRouter provider changes](../llm-infrastructure/2026-deepseek-api-pricing-openrouter-provider-switches.md).

[Theme index](README.md)
