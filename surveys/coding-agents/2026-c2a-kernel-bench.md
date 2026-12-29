**English** | [日本語](2026-c2a-kernel-bench.ja.md)

# Measuring optimization after a working CUDA port in C2A-Kernel-Bench

## Overview

[Zhou, Zhang and Wu](https://arxiv.org/abs/2612.44332) evaluated ten models on 115 tasks from 65 open-source projects. Agents port CUDA or Triton code to Ascend 910B3 and use hardware feedback to improve it within a time budget. The December 28 preprint covers 100 single-NPU and 15 four-NPU tasks.

### The speedup baseline

For the four leaders, the median time to a first correct development kernel ranged from 10% to 23% of the budget. On tasks each model ultimately passed, its geometric mean speedup from the first valid kernel to the best version ranged across models from 2.41× to 4.05×. Each agent’s own initial Ascend implementation supplies the baseline. The paper reports comparisons against upstream H100 kernels separately.

### Why preserve earlier versions?

Section 5.2 reports that a saved checkpoint was selected over the final workspace for 24 of Astra’s 108 passing submissions. Late rewrites can reduce speed or break the build. The selection count alone cannot tell us how many submissions would have failed without a checkpoint.

## Six practical steps

1. Record the source implementation, hardware and input shapes.
2. Save the time to first correctness and the latency of that kernel.
3. Recheck correctness before timing each revision.
4. Keep the fastest valid version recoverable.
5. Verify candidates on inputs held out from development.
6. Report the time allowance alongside pass rates by tier.

## Sources and scope

Added 2026-12-30 JST. Checked [Hugging Face](https://huggingface.co/papers/2612.44332) and [v1](https://arxiv.org/html/2612.44332v1), sections 3 and 5 and figures 2–3. The authors’ measurements have not been reproduced here or validated on other hardware.

[Topic index](README.md)
