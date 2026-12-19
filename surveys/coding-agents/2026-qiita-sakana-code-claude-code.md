**English** | [日本語](2026-qiita-sakana-code-claude-code.ja.md)

# Sakana Code and Claude Code on four household budget app tasks

## Overview

Qiita author ryunosukefujie ran each agent three times on four tasks in a fictional TypeScript budgeting app. The tasks were fixing payday boundaries, parsing amounts, importing bank CSV files, and forecasting recurring payments. Both agents passed every hidden test in all 12 runs each. Their reports still differed on whether a zero-week payment interval should raise an error or contribute to the forecast. [Qiita comparison](https://qiita.com/ryunosukefujie/items/51f4e798facae607d3b2)

## Six practical points

1. Record both the agent and the model. On December 16, 2026, the author paired Sakana Code 0.2.1 with Fugu Max v2 at `high` and Claude Code 2.1.332 with Opus 5.5 at unspecified default effort. Each run started from a fresh copy without personal settings. Changing both components prevents attributing differences to either alone.
2. Track cost and elapsed time separately. Across 12 runs each, Sakana Code averaged about $0.13 per run with a median of 88 seconds. Claude Code averaged about $0.29 with a median of 61 seconds. The author applied published rates to Sakana token counts and took Claude’s `total_cost_usd` from the CLI. Check invoices and review time separately. [Sakana AI pricing](https://sakana.ai/sakana-code-release/) · [Claude Code cost estimates](https://code.claude.com/docs/en/costs)
3. Check timings by task. For the payday fix, the three-run medians were 35 seconds for Sakana Code and 37 seconds for Claude Code, reversing the overall ordering. Repeat the tasks most common in your workflow.
4. Decide when an agent may fix a shared dependency. In all three forecasting runs, Claude Code computed the period separately and asked before changing the faulty helper. Sakana Code computed it separately, normalized the helper’s output, then changed the helper and its tests across successive runs. Review both duplicated logic and the effects of a shared fix on existing totals.
5. Add acceptance tests for unspecified inputs. For a zero-week interval, Claude Code reported raising an error in all three runs. Sakana Code reported an error, a weekly payment, and no payments respectively. The last two policies can produce different forecasts. [Run table and final reports](https://qiita.com/ryunosukefujie/items/51f4e798facae607d3b2)
6. Keep edit constraints in a project file for long sessions. When the model window is known, Sakana Code 0.2.1 defaults to a compaction threshold of 85% of that window. It retains the initial system messages, selects user text newest first within an approximate 20,000-token budget, and appends a summary. Early instructions can lose their original wording. [Threshold](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/model_catalog.rs#L155-L182) · [Constants](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/constants.rs#L88-L134) · [History selection](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/common_tasks.rs#L46-L92)

## Sources and verification scope

- On December 19, 2026 JST, we checked the [December 18 article](https://qiita.com/ryunosukefujie/items/51f4e798facae607d3b2), its 24 rows, the first diffs for task 1, and all six final reports for task 4. We recalculated mean costs and median times from the rounded entries. The table omits the cached input breakdown needed to reconstruct individual costs independently from rates.
- We inspected the [Sakana Code implementation](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/common_tasks.rs#L222-L232). The author reported no compaction in any run. We did not rerun the tasks, inspect the hidden tests or invoices, or exercise compaction. Four distinct tasks cannot establish equivalent performance on other development work.

See also [Sakana Code and Fugu Max v2 release and benchmark conditions](2026-sakana-code-fugu-max-v2.md).

[Theme index](README.md)
