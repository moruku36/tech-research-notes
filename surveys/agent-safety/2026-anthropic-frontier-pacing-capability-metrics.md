**English** | [日本語](2026-anthropic-frontier-pacing-capability-metrics.ja.md)

# Anthropic on measuring capabilities to pace frontier development

## Overview

- Jared Kaplan shares Anthropic’s pretraining loss curve and responds to OpenAI’s proposal for capability limits tied to safety milestones.
- He argues that loss is useful before post-training but cannot stand alone. It misses gains from reinforcement learning and can shift incentives toward progress that the measure does not capture.
- The article proposes combining metrics and independent evaluation. It does not establish a common numerical threshold or the relative safety of different training paths.

## Six practical points

- Track pretraining loss as an early signal on a fixed held-out dataset. Record its units and the checkpoint evaluated.
- Keep raw loss curves from different labs separate unless their measurement protocols have been calibrated for comparison.
- Evaluate the resulting model after post-training on a broad set of tasks. Track changes in benchmark coverage and saturation.
- Measure observability separately from task performance. Record what monitoring has and has not been validated to detect.
- For AI-assisted research, record what the model handles, what people still review and decide, and which stages lack evidence.
- Tie any decision to proceed to multiple measures and independent review. Treat a single score as evidence for the decision, not as the decision.

## What the published comparison shows

Anthropic reports nearly identical pretraining losses for Claude 3.5, 3.6, and 3.7 Sonnet, but scores of 130, 133, and 140 on its internal Anthropic ECI (AECI) scale. This is an example of the measures diverging, not a controlled estimate of the effect of reinforcement learning. Figure 1 uses different loss datasets and units for each lab. Figure 2 compares Anthropic models at their best internal settings with OpenAI models evaluated in public settings, so those scores are not a like-for-like ranking.

## Proposal and limits

OpenAI’s essay already proposes using perplexity alongside other measures and recognizes difficulties with cross-lab comparison. Kaplan adds a stronger emphasis on post-training capability, the ability to monitor behavior, AI’s contribution to AI research, and the role of human oversight. He also argues for independent evaluators with meaningful access to internal models. The discussion of how pretraining and reinforcement learning affect alignment is explicitly preliminary. AECI depends on the benchmarks it contains and is not the public Epoch ECI.

## Sources and review scope

- Jared Kaplan, Anthropic, 2026-12-04. Checked the article text, figure captions, and proposal on 2026-12-08 JST, alongside OpenAI’s earlier essay and Epoch’s ECI description.
- No raw loss data or benchmark runs were reproduced. This note does not verify adoption of a common standard or that the proposed metrics can establish safety.
- [Anthropic essay](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) · [OpenAI’s earlier proposal](https://openai.com/index/perplexity-and-intelligence/) · [Epoch Capabilities Index](https://epoch.ai/eci?tab=release-date&view=graph)

## Related note

[Perplexity and intelligence: pretraining measurement and safety proposals](../articles/2026-openai-perplexity-intelligence.md)
