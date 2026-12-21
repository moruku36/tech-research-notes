**English** | [日本語](2026-frames-agent-prompt-cache.ja.md)

# Managing prompt cache reuse and write costs with Frames

## Overview

Bing Dai and Junlin Liu propose managing reusable prompt prefixes alongside an agent’s knowledge (Memory) and procedures (Skills). A Frame specifies the shared content and its order, sharing scope, and lifetime in `FRAME.md`. A ledger ties costs and cache resets to each version. [arXiv v2](https://arxiv.org/abs/2612.25352v2) · [Example configuration](https://arxiv.org/html/2612.25352v2#S3.SS2)

In one developer’s workspace, cache reads accounted for 89.9% of prompt tokens. Writes represented 9.3% of tokens and an estimated 54.0–68.4% of input spend. Pricing reads lower increases the share of spend attributable to writes for the same traffic. [Measurement setup](https://arxiv.org/html/2612.25352v2#S4.SS1)

## Six practical points

1. Track uncached input, reads, and writes separately for each call. Relative to ordinary input, the paper prices reads at 0.10 or 0.05, five-minute writes at 1.25, and one-hour writes at 2.0. Recalculate with rates for the model in use. [Pricing assumptions](https://arxiv.org/html/2612.25352v2#S2.SS1) · [Claude API rates and exceptions](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
2. Investigate missed reuse before expiry. Across the full period, calls that read less than half their input from cache while a previous entry was still live accounted for an estimated 59% of write spend. Expiry while waiting for people or tools accounted for 15% combined. Automated cause labels covered only 27,533 calls from November 9 onward. [Write attribution](https://arxiv.org/html/2612.25352v2#S4.SS2)
3. Keep common tool definitions and rules at the front and place changing information at the end. In one trace, a 1,513-byte change to MCP server information prevented reuse of roughly 262,000 tokens of subsequent history. Changing reasoning settings can also disrupt reuse with identical text. [Parameters and edit position](https://arxiv.org/html/2612.25352v2#S4.SS3)
4. Measure first-call costs separately from the whole task. Over 10.4 minutes, the authors alternated between six new threads per condition, each with one question requiring no tools. The first enabled thread wrote a 56,604-token Frame and the other five reused it. The share of first-call input read from cache rose from 16.3% to 72.9%. [Experiment and Table 1](https://arxiv.org/html/2612.25352v2#S7.T1)
5. Choose lifetimes based on arrival intervals. At gaps of 7.1–15 minutes, a fixed five-minute Frame expired between threads and raised first-call costs by about 8.8% over no Frame. Switching to one hour after recent use within the hour cost about 27% less than a fixed five minutes. The fixed, unframed, and automatic groups had three, three, and four threads respectively. [Lifetime experiment](https://arxiv.org/html/2612.25352v2#S7.SS3)
6. Replay recorded calls to estimate cost, then check answer quality and sharing permissions. Five changes including stable tool definitions and reuse across scheduled jobs together saved an estimated 23% of weekly cache-write spend in replay. The quality check for reordered content or pinned files is a proposed design. Cross-user reuse requires an access review. [Interventions](https://arxiv.org/html/2612.25352v2#S5.SS1) · [Evaluation design](https://arxiv.org/html/2612.25352v2#S6) · [Limits](https://arxiv.org/html/2612.25352v2#S9)

## Sources and verification scope

- On December 21, 2026 JST, we checked the [record](https://arxiv.org/abs/2612.25352) and [v2 revised on December 17](https://arxiv.org/html/2612.25352v2). The July 26–November 23, 2026 observation period covered 206,753 calls in 14,022 sessions. Three live experiments totaled 34 threads on one project and model.
- We summed reads and writes in the 12 rows of Table 1 and added the uncached counts from [§7.2](https://arxiv.org/html/2612.25352v2#S7.SS2). With five-minute writes at 1.25 times base, first-call input savings were 61.4% at a read multiplier of 0.05 and 57.9% at 0.10. The comparison cannot establish actual invoice savings or the cost reduction for an entire multi-turn development task.
- Historical logs lacked per-call model identifiers, so the authors assumed relative prices. We did not audit raw traces, rerun the experiments, or test other billing models.

Related note on [agent token budgets and routing with Envoy](2026-google-cloud-envoy-agentic-stack.md).

[Theme index](README.md)
