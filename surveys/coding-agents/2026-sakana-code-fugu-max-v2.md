**English** | [日本語](2026-sakana-code-fugu-max-v2.ja.md)

# Sakana Code and Fugu Max v2: release scope and benchmark conditions

## Overview

- **What shipped.** Sakana AI published the Rust core, CLI and plugin SDKs for Sakana Code. The repository’s first-party code is licensed under Apache 2.0, and the README describes the core and CLI as experimental. The announced desktop build is for macOS and the CLI for macOS and Linux. The desktop app defaults to the hosted Fugu Max v2 orchestration model. [Release](https://sakana.ai/sakana-code-release/) · [Public repository](https://github.com/SakanaAI/SakanaCode)
- **API model and pricing.** The official pricing page maps `fugu-max` to `fugu-max-v2.0` and documents `fugu-max-v1.0` for retaining the prior version. The v2 pay-as-you-go rates are US$1.00 for input, $4.50 for output and $0.10 for cached input per million tokens of each kind. Web search and fetch have separate per-call charges. [Official pricing](https://console.sakana.ai/pricing)
- **Same-model harness comparison.** Sakana AI ran the same tasks with each configuration and used the unweighted mean of five benchmark scores. With Fugu Max v2 at `xhigh`, Sakana Code scored 75.4%, Pi 73.4%, and Codex 72.5%. At `high`, Sakana Code scored 72.1% and Codex 72.2%. The article reports 1,120 tasks and 3,112 trials per harness and effort setting for those five benchmarks. [Release and comparison table](https://sakana.ai/sakana-code-release/)

## Six practical points

- Pin the model version and record the harness, effort setting and tool configuration.
- Match task sets, network access and test fixtures before comparing results.
- Report individual task families alongside the benchmark average.
- Compare costs on the same trial set and include evaluation calls and paid tools where applicable.
- Check acceptance tests, manual corrections and elapsed time on representative repository tasks.
- Inspect plugin permissions and production rollout controls before customizing execution.

## What the evaluations establish

The model comparison uses Sakana AI’s own runs for Fugu and published numbers for competitors under their sources’ settings. In the harness comparison, SWE-PolyBench Verified scores are excluded from the five-benchmark average because network isolation differed and some agents retrieved reference fixes. The displayed cost per task, including the $0.57 reported for Sakana Code with Fugu Max v2 at `xhigh`, is based on trials across all six benchmarks and excludes SWE-Atlas judge calls. The scores and costs therefore cover different trial sets. Co-evolving the model and harness is a direction described by the release. The comparison measures the released configurations and does not establish a recurring self-improvement loop in the product. [Release and benchmark notes](https://sakana.ai/sakana-code-release/) · [MASS research](https://sakana.ai/mass/)

## Sources and verification scope

- Sakana AI, [*Sakana Code and Fugu Max v2: Closing the Loop for Evolving Agents*](https://sakana.ai/sakana-code-release/), 2026-12-15. Read the English and Japanese text, tables and footnotes. Checked the [repository and license](https://github.com/SakanaAI/SakanaCode), [user guide](https://github.com/SakanaAI/SakanaCode/blob/main/docs/USER_GUIDE.md), and [pricing](https://console.sakana.ai/pricing) on 2026-12-15 JST. The software, API and benchmarks were not run for this note. Windows support was announced as future availability without a date.

## Related note

- [Sakana Fugu’s earlier orchestration report](../llm-infrastructure/2026-fugu-orchestration-report-review.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
