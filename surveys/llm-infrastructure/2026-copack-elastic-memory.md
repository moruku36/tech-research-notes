**English** | [日本語](2026-copack-elastic-memory.ja.md)

# How CoPack shares unified memory between local agent sandboxes and KV cache

## Overview

[Patnala et al.](https://arxiv.org/abs/2612.47674) present CoPack v0.0.2 for a single Linux unified-memory host. [Cast](2026-cast-serving.md) decides which roles share an inference replica. CoPack decides how much memory goes to inference KV and how much goes to agent workspaces on one machine.

### Shrink before growing

CoPack lends spare sandbox capacity to KV in fixed-size slabs and shrinks the KV pool to return memory when workspace demand rises. It also reclaims KV from exited agents. The authors report no memory budget violations or out-of-memory failures across 16 elastic traces on DGX Spark.

### Copies still cost time

In Table 4, E4a ran 64 agents with a 32B model. Logical KV reads fell from 262.9 GiB with stock vLLM to 43.8 GiB with CoPack, while time to finish all work rose from 1,585.8 to 1,765.4 seconds. The authors point to memory copies between a pinned staging buffer and elastic storage. OS page caching separates logical reads from physical device traffic. E4a also used inconsistent timeout conditions.

A separate experiment, E6, aligned deadlines at 60 seconds. With native vLLM priorities, external concurrency caps added queueing time. Evaluate memory allocation and request admission independently.

## Six practical steps

1. Track inference and sandbox memory on the same timeline.
2. Check how much capacity is reclaimed after agents exit.
3. Distinguish logical reads from measured device traffic.
4. Measure memory copy and admission wait times.
5. Compare latency by priority and overall makespan under identical deadlines.
6. Vary seeds and load while counting memory failures and unfinished work.

## Sources and scope

Added 2027-01-01 JST. [December 30, 2026 preprint](https://arxiv.org/html/2612.47674v1). Reviewed Table 4, E6 and limitations. All experiments used one seed. Transfer to other hardware remains unverified. Results were not independently reproduced.

[Topic index](README.md)
