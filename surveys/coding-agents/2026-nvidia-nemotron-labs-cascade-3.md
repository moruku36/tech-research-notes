**English** | [日本語](2026-nvidia-nemotron-labs-cascade-3.ja.md)

# Coding benchmarks and inference memory planning for Nemotron-Labs Cascade-3

## Overview

NVIDIA released Nemotron-Labs Cascade-3 on December 18, 2026 for agents that edit code and operate terminals. It shares the Nemotron 3 Nano 30B-A3B base model with Cascade-2. NVIDIA used staged reinforcement learning across domains (Cascade RL) and multi-domain on-policy distillation (MOPD). The team reports building nearly a million environments and tasks across five areas including software engineering, terminal use, and front-end development. [Announcement](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/) · [Model card and weights](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) · [OpenMDW 1.1](https://openmdw.ai/license/1-1/)

## Six practical points

1. Record the agent harness alongside coding scores. NVIDIA reports 75.7 on SWE-bench Verified and 73.1 on Multilingual. Its SWE runs used mini-swe-agent 2.1.0, temperature 1.0, and top_p 0.95. Results with Claude Code or OpenHands on these tasks remain unverified. [Evaluation setup](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B/blob/69f8b672dd1512d2c3025183798d2276ef400c52/README.md)
2. Check task revisions even within a single row. Cascade-3 scored 59.4 on SWE-bench Pro v1. The figure notes that Meta used the original 731 tasks and Qwen a corrected set. It leaves the revision used by Cascade-3 unspecified. [Figure and footnotes](https://research.nvidia.com/labs/nemotron/images/nemotron-cascade-3/cascade3-first-fig.png)
3. Track verifier versions for terminal tasks. NVIDIA reports 85.3 on Terminal-Bench 2.1, 19.1 on 4.0, and 18.5 on 4.1. Differences across versions do not establish a change in model quality. The organizers regraded saved 4.0 artifacts with updated 4.1 verifiers. NVIDIA lists mini-swe-agent 2.4.6 and Claude Code 2.1.332 for terminal evaluations. It does not specify the harness per row, trial counts, or whether the 4.1 score came from regrading. [Organizer’s release notes](https://www.tbench.ai/news/terminal-bench-4-1) · [NVIDIA results](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)
4. Budget for all weights if keeping them resident. The mixture of experts selects six of 128 routed experts per token, with about three billion parameters active across the model. The 13 weight shards together contain about 31.6 billion parameters. The index lists 63,155,886,464 bytes, or about 58.82 GiB. [Configuration](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B/blob/69f8b672dd1512d2c3025183798d2276ef400c52/config.json) · [Weight index](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B/blob/69f8b672dd1512d2c3025183798d2276ef400c52/model.safetensors.index.json)
5. Measure memory and latency at the intended concurrency for long inputs. The configured limit is 1,048,576 tokens. Allow space for attention KV caches, Mamba state, and working memory alongside the weights. The single-GPU serving example provides no measurements at maximum length. [Serving example](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)
6. Set thinking mode and history retention independently in multi-turn tests. Both default to enabled. Setting `truncate_history_thinking=True` strips reasoning from assistant messages before the latest user message while preserving final answers. Log the settings and input token counts to track the cost of conversation history. [Chat template](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B/blob/69f8b672dd1512d2c3025183798d2276ef400c52/chat_template.jinja)

## Sources and verification scope

- On December 20, 2026 JST, we checked NVIDIA’s announcement and figure against the model card, configuration, weight index, and template at Hugging Face revision `69f8b67`. The 52 layers comprise 23 Mamba, 23 MoE, and six attention layers. The storage figure is a conversion from the index. We did not measure runtime GPU memory.
- NVIDIA lists a technical report on data preparation and training as forthcoming. The split between environments and tasks, the contribution of each training method, and results under matched conditions across all models remain unverified. We did not run inference or reproduce benchmarks.

Related note on [domain-specific reinforcement learning in the original Nemotron-Cascade](2026-nvidia-nemotron-cascade-domain-rl.md).

[Theme index](README.md)
