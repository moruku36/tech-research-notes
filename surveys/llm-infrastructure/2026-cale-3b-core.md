**English** | [日本語](2026-cale-3b-core.ja.md)

# Inspecting Cale’s early 3B reasoning checkpoint

## Overview

The [requested commit](https://huggingface.co/parkingsoman/Qwen4-35B-A3B-3B-Reasoning-Core-BF16/commit/3a3acaf3dd60e557e9f19d7326421622e7117e54) archives U17D_1_Raw32K, an early [Cale prototype](2026-cale-specialists.md). The author reports extracting it from Qwen4-35B-A3B without additional gradient training or quantization. It has 36 layers, omits the per-layer embedding table (PLE) and uses a 32,768-token subset.

### What the file establishes

I compared the [manifest](https://huggingface.co/parkingsoman/Qwen4-35B-A3B-3B-Reasoning-Core-BF16/blob/3a3acaf3dd60e557e9f19d7326421622e7117e54/u17d_1_36l_raw32k_milestone1_sub3b_bf16.manifest.json) with the safetensors header. The 2,961,233,792 BF16 elements and 1,728 FP32 elements sum to the reported 2,961,235,520, excluding integer mapping tensors. The author’s “Pure BF16” label thus includes a small FP32 component. The file contains 5,923,195,400 bytes (about 5.52 GiB).

### Throughput and task performance

The [author’s tests](https://github.com/ParkingSoman/Cale_Experimentation/tree/a2c0a5f1e4fbc1ad5eaf836d8ae57fe6aa14ee4d/prototypes/qwen4-3b-reasoning-core) report 26.2 tokens per second for a single stream on Apple M5 and 6.04 GB peak RSS. The model surfaced none of 13 targeted trivia answers and also passed none of 69 strict coding and logic tasks. The small trivia probe cannot establish that reasoning survived independently of factual recall.

## Six practical steps

1. Pin the revision alongside the model name.
2. Match the weights, manifest and vocabulary mapping.
3. Count floating-point values separately from integer maps.
4. Distinguish storage from resident memory.
5. Separate single-stream throughput from parallel totals.
6. Check termination and correctness on representative coding tasks.

## Sources and scope

Added 2026-12-28 JST. Inspected the pinned model card, manifest, weight header and GitHub reproduction script. I did not verify the full checksum, extract the model or run inference.

[Topic index](README.md)
