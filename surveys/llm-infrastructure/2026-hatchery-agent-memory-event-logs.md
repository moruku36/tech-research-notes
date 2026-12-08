**English** | [日本語](2026-hatchery-agent-memory-event-logs.ja.md)

# Hatchery’s event-log search baseline for agent memory

## Overview

- Hatchery tests whether an agent can recover useful past experience by querying its event log on demand, without first extracting facts or building a wiki.
- The setup uses full-text search and read-only SQL. Reported results make this a useful baseline, though another transcript-search system scored higher in the article’s LongMemEval V2 comparison.
- The proposed cache, index, and raw-log hierarchy is a design idea, not the architecture evaluated end to end in the article.

## Six practical points

- Start with retrieval from the original records as a baseline before adding background extraction or consolidation.
- Compare direct retrieval, retrieval with a wiki, and no memory on matched tasks and model settings.
- Test both recall of specific past facts and transfer of earlier experience to a new task.
- Count ingestion, indexing, consolidation, and answer-time work separately. Measure latency as well as score and model spend.
- Link summaries back to source events and verify they refresh when the source or its interpretation changes.
- Restrict which logs an agent can read. Set retention and deletion rules for both original events and derived views.

## What was tested

The article covers five benchmark families. Tardigrade uses SQLite FTS5 and read-only SQL over one event log or a cross-session index and its source logs, depending on the task. A separate Continual Learning Bench arm adds an after-task wiki pass using the event log and feedback. That changes external memory, not model weights.

| Evaluation | Reported result and scope |
| --- | --- |
| DolphinBench | On 600 tasks with GPT-5.6 Luna (high effort) and a GPT-5.6 Sol judge, raw-log search scored 85.7% at a reported $4.73, with no ingestion charge reported. The cited Graphon result (84.0%, $11.84) was self-reported, not a baseline rerun by Hatchery. |
| LongMemEval V2 Small Vision | On the article’s 451-question setting, raw logs scored 79.8% and AgentRunbook-C, another on-demand transcript-search approach, scored 81.2%. This is the article’s comparison, not the official leaderboard ranking. |
| Continual Learning Bench | In the 40-episode database exploration suite with a mid-run schema change and medium effort, the wiki arm helped some models, while its mean gains were absent for GPT-6.1 Terra and Opus 5.5. The plot shows run ranges, not confidence intervals establishing equivalence. |

The article proposes keeping frequent results in a cache and using searchable summaries as pointers to original events. That could reduce search work without discarding evidence before the next question arrives. Its end-to-end cost, latency, and quality were not measured in the article.

## Sources and review scope

- Arjun Kumar, Hatchery, 2026-12-02. On 2026-12-08 JST, checked the primary article’s setup, result captions and proposal, the Tardigrade tool documentation, the benchmark descriptions, and the linked README and artifact manifest.
- Results are reported by the article unless otherwise noted. No model runs or aggregate grades were independently reproduced. Storage, operational latency, and permission enforcement for a production system were not verified.
- [Hatchery article](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) · [Code README at a fixed revision](https://github.com/clavia-labs/agent-memory-benchmarks/blob/69d7a69018ba955dbdb06103ea4edf31445393f8/README.md) · [Evaluation artifact manifest](https://huggingface.co/datasets/clavia-labs/agent-memory-benchmarks/blob/560efcf30a39b87dbbcbe9a32c0e45468984f6f7/README.md)
- [Tardigrade log documentation](https://tardigrade.sh/docs/libraries/log) · [DolphinBench](https://github.com/mem0ai/dolphinbench) · [LongMemEval V2 paper](https://arxiv.org/abs/2605.12493)

## Related note

[Anthropic’s components of agent memory](2026-anthropic-agent-memory-components.md) illustrates workloads where a wiki complements source search.
