**English** | [日本語](2026-nvidia-specialized-model-investment.ja.md)

# NVIDIA on what to keep investing in as AI models improve

## Overview

- **The proposal.** NVIDIA argues that task data, evaluation sets and workflows can retain their value across model upgrades. It recommends keeping a strong model for planning or difficult cases and assigning well-defined, frequent work to a specialist where the economics justify it. NVIDIA publishes this advice as part of its Nemotron series. [NVIDIA article](https://blogs.nvidia.com/blog/investing-when-models-keep-getting-better/)
- **Shopify’s GraphQL case.** Shopify reports that the Nemotron 3.5 Lightning score on its GraphQL judge went from 37.7 to 74.5 after six iterations and 61,000 corrected examples. The frontier model scored 73 on the same judge. In a separate replay of production GraphQL traffic, median response time was 0.87 s for the specialist and 6.50 s for the frontier API, with about 90% lower serving cost for the specialist. [Shopify Engineering](https://shopify.engineering/open-model-task-experts)
- **Glean’s search case.** Glean reports about 50% lower latency and 25% fewer tokens at similar quality across its workflow after adding a post-trained search model and routing queries by reasoning need. The comparison measures the combined workflow change. It does not isolate the contribution of post-training. [Glean engineering article](https://www.glean.com/blog/waldo-launch)

## Six practical points

- Pick a recurring task with a measurable outcome and an owner who can verify corrections.
- Measure a baseline with the current model, prompts, retrieval and tooling.
- Keep a held-out and time-separated evaluation set outside the training feedback loop.
- Compare prompt and retrieval changes, routing and post-training on the same tasks.
- Track fallback rate, tail latency and full cost per successful task, including maintenance.
- Recheck safety, data handling and regression results before replacing a checkpoint.

## What remains unverified

Shopify’s judge score is specific to its GraphQL task. The replay measures serving cost for that traffic and leaves the cost of collecting examples, post-training and operating the service outside the reported comparison. Glean and Shopify report their own results. Similar gains on other tasks, and the time needed to recover the setup and maintenance costs, remain unverified. [Shopify Engineering](https://shopify.engineering/open-model-task-experts) · [Glean engineering article](https://www.glean.com/blog/waldo-launch)

## Sources and verification scope

- Joey Conway, [NVIDIA’s article on continuous specialization](https://blogs.nvidia.com/blog/investing-when-models-keep-getting-better/), 2026-12-14 (publisher date). Read the public text and checked the selected Shopify and Glean cases against the companies’ reports on 2026-12-15 JST. The other examples, evaluation datasets, and measurements were not independently audited.

## Related note

- [Nemotron Cascade and domain-specific reinforcement learning](../coding-agents/2026-nvidia-nemotron-cascade-domain-rl.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
