**English** | [日本語](2026-anthropic-ai-research-safeguards.ja.md)

# Anthropic’s AI research safeguards and planned pretraining restrictions for the next Opus

## Overview

On December 18, 2026, Anthropic’s Sam McCandlish announced plans to block large language model (LLM) pretraining research starting with the next Claude Opus. Separately, Anthropic has changed how it trains public models since the launch of Fable 5.2. The stated aim of both measures is to keep assistance with LLM research and development from advancing substantially beyond Opus 5.5. [Announcement](https://www.anthropic.com/news/expanding-safeguards-ai-research)

Anthropic argues that techniques that reduce the compute needed for a given capability can spread through papers or code and are difficult to recall. It cites the risks of building models without safeguards, recursive self-improvement outpacing human oversight, and competition between countries.

## Six practical points

1. Assess the intended use. The planned blocks cover research on LLM pretraining data, tokenizers, architectures, optimizers, and scaling across model sizes. They will apply to all users by default. The announcement gives no release date for the next Opus.
2. Track false positives in adjacent work. General coding and non-LLM applications such as recommendation and fraud detection are outside the target. Anthropic expects most reinforcement learning and kernel work to remain unblocked on the next Opus, though later restrictions could extend to reinforcement learning. [Scope and caveats](https://www.anthropic.com/news/expanding-safeguards-ai-research)
3. Record the requested and responding models in evaluations. Anthropic plans visible blocks with automatic fallback to an earlier model in Claude apps. API developers can opt in. The current API can return refusals in normal responses, so check `stop_reason` and `stop_details.category` alongside HTTP status. [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)
4. Reassess tasks that never trigger a block. Training changes limit what public models learn about pretraining methods, AI architectures, and kernel development. This operates independently of request screening. Kernel work illustrates how the two measures can differ. [Training changes](https://www.anthropic.com/news/expanding-safeguards-ai-research)
5. Check what the internal tests measured. At maximum effort, Fable 5.2 and a version without the training changes scored 75.9 and 77.3 on DeepSWE and 82.9 and 85.0 on internal pull requests. The 95% confidence intervals for paired differences included zero on both coding and both ML evaluations. These results cannot establish equivalence for a specific workflow or estimate false blocks on the next Opus. [Figure 2](https://assets.claude.com/c7e5de93cc95a781d34ff51c027c46618527426e.png)
6. Track internal controls separately. Anthropic exempts its internal research models from these two limits. It is testing a 14-day wait after training a model that advances the frontier before using it to improve future frontier capabilities. Safety work can continue. Separately, Anthropic postponed its next major pretraining run by at least six weeks, from November 2026 to January 2027. This schedule does not set a product release date. [December risk update, pp. 20–21](https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf#page=20)

## Sources and verification scope

- On December 19, 2026 JST, we reviewed the [full announcement](https://www.anthropic.com/news/expanding-safeguards-ai-research), [honesty and hallucination results](https://assets.claude.com/58c4f529037701c4a6c51983dc9474d506e9df69.png), [paired comparisons](https://assets.claude.com/c7e5de93cc95a781d34ff51c027c46618527426e.png), the current API documentation, and the relevant sections of the December risk update. The API docs list `frontier_llm` as a refusal category. The precise response and fallback destination for the next Opus remain unverified.
- We did not reproduce the internal evaluations, exercise the planned blocks or fallback, or independently measure the effect on AI research progress.

Related notes cover [Claude Fable 5.2 and Mythos 5.2](../articles/2026-anthropic-fable-mythos-5-2.md) and [evidence for recursive self-improvement](../articles/2026-rsi-evidence-review.md).

[Theme index](README.md)
