**English** | [日本語](2026-google-gemini-helium.ja.md)

# Gemini Helium’s launch, runtime settings, and cost evidence

## Overview

On December 18, 2026, Google announced Gemini Helium, a text-output model adapted from Gemini 4 Hydrogen for high-volume work, including coding, documents, and parallel worker agents. The launch spans the Gemini API and consumer and business products with different rollout conditions. Google’s platform guide lists roughly one million tokens of combined input, thinking, and output context. [Launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · [Model card](https://deepmind.google/models/model-cards/gemini-helium/) · [Platform guide](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)

## Six practical points

1. Check the endpoint and effort settings before migrating. The model ID is gemini-helium. Google’s platform guide lists global and us, with no eu endpoint. HIGH is the default, and the API adds MINIMAL alongside LOW, MEDIUM, HIGH and XHIGH. MINIMAL is unavailable in Antigravity. Test routing or classification on your own accuracy targets first. [Platform guide](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)
2. Compare equal effort and equal result quality separately. Artificial Analysis v5.1 reports 50 for default HIGH Helium and for XHIGH Hydrogen, with benchmark cost per task of $2.28 and $3.61, respectively. At the same XHIGH setting the benchmark reports about 166,000 and 169,000 output tokens per task, respectively. Google’s claim of over 40% fewer output tokens compares Helium’s default with Hydrogen at its top scoring setting. [Artificial Analysis results and chart](https://artificialanalysis.ai/articles/gemini-helium) · [Launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
3. Measure cost per successful coding task on your own queue. Google’s internal coding study reports 20–30% lower estimated cost at MEDIUM and up to twice the turn speed at XHIGH compared with Hydrogen. Keep the harness, tool permissions, and pass criteria stable, and include tool time, retries, review and reverts. Arena publishes several indices with their own measurements, and Zapier’s v1.5 reliability score requires all five runs of a task to pass. [Launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · [Arena](https://arena.ai/leaderboard/agent?highlight=gemini-4-helium-xhigh-u26j) · [Zapier methodology](https://zapier.com/blog/behind-the-scenes-automationbench-1-5/)
4. Budget with the actual billing tier. Standard global prices per million tokens are $1.50 for uncached input, $0.075 for cache reads, and $7.50 for output including thinking. The platform guide documents implicit caching from 4,096 shared-prefix tokens and no explicit cache creation. Regional and other service tiers have separate prices. [Platform pricing](https://cloud.google.com/model-garden/pricing) · [Platform guide](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)
5. Test video and long output as separate workloads. Helium’s default AUTO processing can use different modes for short and long clips. Google Cloud lists 65,536 output tokens per ordinary request and a separate long-decode path. The model card describes up to 128K default synchronous output tokens, so use the relevant API documentation and confirm behavior before relying on an output limit. [Platform guide](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium) · [Model card](https://deepmind.google/models/model-cards/gemini-helium/)
6. Keep controls around agent actions. Google publishes separate safety evaluations and internal monitor results. Treat those as specific to the configurations tested. Retain scoped tool access, confirmation for consequential actions, and logs of attempted and blocked actions on your deployment. [Launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · [Model card](https://deepmind.google/models/model-cards/gemini-helium/)

## Sources and verification scope

On December 19, 2026 JST, checked the announcement, model card, Google Cloud guide and price table, Artificial Analysis, Arena, and Zapier’s methodology. Internal coding and safety results were not independently reproduced. API behavior, availability in a particular account, and billed costs were not tested.

## Related notes

- [Gemini 4 Hydrogen’s release and settings](../articles/2026-google-gemini-4-hydrogen.md)
- [Gemini’s December platform updates](../articles/2026-google-cloud-gemini-december-platform-updates.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
