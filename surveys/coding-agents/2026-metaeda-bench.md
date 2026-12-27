**English** | [日本語](2026-metaeda-bench.ja.md)

# How MetaEDA-Bench evaluates chip design tools written by agents

## Overview

[Ren et al.](https://arxiv.org/abs/2612.35130) ask agents to write circuit-specific design tools and grade their outputs. Fifteen open circuits support 90 standalone tasks across six stages and 15 tasks spanning specification to layout.

### Why success depends on what is fixed

GPT-6.3 Astra and DeepSeek-V4.1-Flash-1214 both failed to route RV32IM given fixed placement and clock trees. Both passed end to end, where they could move cells or change logic to make routing easier.

The authors report 79/90 and 55/90 standalone passes for GPT and DeepSeek respectively, and 15/15 and 7/15 end to end. Each circuit received one 12-hour end-to-end trial. Commercial tools could check submissions but could neither generate nor repair designs. Hidden tests followed submission. Passing these checks does not establish fabricated chip performance.

### Where to hand off

Starting commercial implementation from agent-selected gates reduced cell area relative to synthesizing the agent’s RTL in nine of 12 GPT comparisons and zero of five DeepSeek comparisons. Test the handoff point for each model.

## Six practical steps

1. List fixed inputs and editable choices at each stage.
2. Run standalone and complete flows on the same circuit.
3. Record time limits and trial counts.
4. Score function, timing and routing rules separately.
5. Change the handoff point while holding commercial tools fixed.
6. Compare area and wire length alongside pass counts.

## Sources and scope

Added 2026-12-28 JST. Checked the [Hugging Face title](https://huggingface.co/papers/2612.35130) and task definitions, grading and results in [v2](https://arxiv.org/html/2612.35130v2). I did not regenerate layouts or repeat commercial runs.

[Topic index](README.md)
