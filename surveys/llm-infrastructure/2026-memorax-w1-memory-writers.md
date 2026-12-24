**English** | [日本語](2026-memorax-w1-memory-writers.ja.md)

# Balancing long-term memory size and answer quality with MemoraX W1

## Overview

[You et al.](https://arxiv.org/abs/2612.37536) train a dedicated model to select information from interactions for future questions. After supervised fine-tuning of Qwen3.5-9B, reinforcement learning prioritizes downstream answer quality to produce Quality Writer. Continued training with a stronger penalty for long outputs produces Efficient Writer.

### How corrections enter memory

[Section 3.2](https://arxiv.org/pdf/2612.37536v1#page=9) specifies five fields for category, subject, relation, a fact with conditions and timing, and source IDs. History helps resolve references. Only the current turn supplies evidence for new records.

For example, a change from a Tuesday meeting to Thursday adds a record. The writer does not read stored memories and overwrite the Tuesday entry. Test the retrieval and answering stages by asking for both the current date and the original plan.

### What shorter records cost

[Table 2](https://arxiv.org/pdf/2612.37536v1#page=16) covers three internal sets of 200 questions each. Switching from Quality Writer to Efficient Writer cut total serialized memory tokens across valid outputs from 298 chunks by 52.1%. The equally weighted mean of the three QA scores fell from 92.49 to 89.36 out of 100. End-to-end cost and latency require separate measurements.

[Private and public evaluations](https://arxiv.org/pdf/2612.37536v1#page=20) held the answer model and judge fixed. On the private MemoraX-MemBench, Efficient Writer beat Quality Writer on personalization but scored 6.85 points lower on temporal sequence. On Shop, one of eight public benchmarks, Efficient Writer scored 2.11 points above the base model under the same harness while Quality Writer scored 0.55 points below it.

## Six practical steps

1. Define the questions future users will ask.
2. Link records to source turns.
3. Pair questions about current and superseded facts.
4. Score preferences, chronology and multi-hop reasoning separately.
5. Measure write volume separately from full retrieval and answering costs.
6. Keep answering and judging fixed across writers.

## Sources and scope

Added 2026-12-25 JST. Checked the [Hugging Face listing](https://huggingface.co/papers/2612.37536) and [v1](https://arxiv.org/pdf/2612.37536v1), section 3.2, Table 2 and section 6.2. Results are author-reported. No access to private examples, independent replication or production cost data.

[Topic index](README.md)
