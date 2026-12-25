**English** | [日本語](2026-abalashov-open-models-intro.ja.md)

# Comparing open-weight models on hosted APIs and local hardware

## Overview

[The primer by abalashov](https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0/3cd557c1d607c6d8476c969f5148ad61a0414264) distinguishes access to model weights from where inference runs. For coding tasks, separate the harness that manages tools and context, the inference API and the model. The author suggests OpenCode for terminal users, Kimi for difficult tasks and DeepSeek or GLM Flash variants for routine work. The author explicitly describes the relative performance estimate as illustrative.

### Hosted inference

[OpenCode](https://opencode.ai/docs/providers/) lets users connect a provider and then select a model. [OpenRouter routing](https://openrouter.ai/docs/guides/routing/provider-selection) can send requests for the same model to different providers. For chat, `allow_fallbacks` defaults to true. The separate `zdr` option restricts routing to zero-data-retention endpoints. Record the actual provider when comparing costs, as illustrated by [changes in displayed DeepSeek pricing](2026-deepseek-api-pricing-openrouter-provider-switches.md).

### Local inference

[LM Studio](https://lmstudio.ai/docs/app/offline) supports offline chat and local API inference once model files are on the machine. In-app model search and downloads require connectivity. If an agent using a local model queries a hosted issue tracker, review that transfer separately.

For example, evaluate the same bug fixes against identical tests and divide total spending, including retries, by the number of accepted fixes. A cheaper response can still cost more per accepted fix when revisions accumulate.

## Six practical steps

1. Select short fixes and multi-file changes.
2. Use identical starting states and acceptance tests.
3. Vary one of harness, model or endpoint at a time.
4. Check fallback providers and retention requirements.
5. Log local inference separately from external tool traffic.
6. Compare cost per accepted fix, elapsed time and human rework.

## Sources and scope

Added 2026-12-26 JST. Checked Gist revision `3cd557c` and the three linked product guides. Cost per accepted fix is a suggested evaluation here. No independent checks of model speed, quality, pricing or local hardware performance.

[Topic index](README.md)
