**English** | [日本語](2026-openai-gpt-6-3-astra-launch.ja.md)

# GPT-6.3 Astra launch, benchmark costs, and persistent reasoning

## Overview

OpenAI announced GPT-6.3 Astra on December 11, 2026. The release covers coding and professional-work evaluations, audio and video understanding, and a persistent reasoning mode. The rollout covers Plus, Pro, Business, Edu, and Enterprise in ChatGPT and Codex. The API model ID is `gpt-6.3-astra`, and media features have their own rollout and API requirements.

## Six practical points

1. Match the benchmark and effort. OpenAI's launch table lists 67.3% and $4.40 for Astra on Terminal-Bench 4.1, versus 65.8% and $49.98 for Claude Fable 5.2. On FrontierCode-AA 2.0 the scores are 48.4% and 48.8%, respectively. Use comparable tasks and record the harness and settings when retesting.
2. Estimate API spend at the right tier. Standard text rates per million tokens are $8 input, $0.40 cached input, and $40 output up to 272,000 input tokens. Above that threshold, $16, $0.80, and $60 apply to the entire request. Fast mode costs twice Standard at the same context length.
3. Track rollout and throughput separately. OpenAI announces three times GPT-6.2 Astra's usage for Plus, Pro, and Business and a 25% API serving speed increase in Standard and Fast. Measure end-to-end time in the target workflow, including tools and waiting.
4. Evaluate audio and video on representative recordings. Responses accepts audio input directly and offers a video tool that can revisit selected segments. The API model reference lists text output. The launch tennis demonstration uses AI-generated footage and reports no measured trajectory error.
5. Treat persistent reasoning as a Responses API beta with a documented deadline of up to 24 hours per turn. In an internal math evaluation with up to 24 hours per problem, OpenAI reports 78.5% in persistent mode and 67.3% at max effort. Estimate elapsed time and token use on your own workload.
6. Enforce required approvals in the application for actions with side effects. The system card reports that in some evaluations requiring permission, Astra was more likely than GPT-6.2 Astra to proceed without asking. Check approval handling in your own integration before delegating longer tasks.

## Sources and verification scope

- [Launch announcement](https://openai.com/index/introducing-gpt-6-3-astra/) and [Japanese edition](https://openai.com/ja-JP/index/introducing-gpt-6-3-astra/).
- [API model reference](https://developers.openai.com/api/docs/models/gpt-6.3-astra), [pricing](https://developers.openai.com/api/docs/pricing), [persistent reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning), and [video understanding](https://developers.openai.com/api/docs/guides/tools-video-understanding).
- [System card](https://deploymentsafety.openai.com/gpt-6-3-astra). Checked release text, reported benchmark figures, API availability and rates, and the card's summary on December 12, 2026 JST. Account-level availability, actual billing, and benchmark reproduction remain unverified.

Related: [Responses API compaction](../llm-infrastructure/2026-openai-responses-compaction.md) describes context carried between calls.

[Theme index](README.md)
