**English** | [日本語](2026-multivac-rsi.ja.md)

# Comparing harness edits and weight updates in Multivac-RSI

## Overview

[Chen et al.](https://arxiv.org/abs/2612.39353) organize improvement into observing candidates and evidence, proposing changes and running experiments. An outer loop can revise the search procedure of an inner loop. The Agent Gate checks permissions and resource budgets fixed at launch on each call to the environment.

In a desktop task, the evaluated model sees screenshots at each step. The agent developing improvements sees only approved practice recordings and feedback.

### Which changes helped?

Table 6 uses Qwen3.8-27B and DeepSeek Harness with a fixed scoring protocol per task. One configuration edits instructions and solution code with frozen weights. The other trains an adapter with a fixed harness.

- For acidity estimation, harness edits increased feasible predictions from one to four of four development cases. Weight updates left one feasible prediction. Feasibility alone says nothing about the size of the error.
- On OSWorld development tasks, harness edits left success at zero of 30. Weight updates raised it from zero to three of 30.

The chemistry runs used 30 rounds for harness edits and one for weight updates. OSWorld used 28 and five respectively. Token use also differed. These development scores answer a different question from the held-out gains measured in [RSIBench](2026-rsibench.md).

## Six practical steps

1. Identify whether instructions, solution code or weights may change.
2. Specify which experiment records the editing agent may inspect.
3. Keep evaluator and budget controls outside the editable set.
4. Track feasibility and prediction error separately.
5. Add comparisons with matched rounds and token use.
6. Test the final candidate on tasks withheld from search.

## Sources and scope

Added 2026-12-27 JST. Checked [Hugging Face](https://huggingface.co/papers/2612.39353) and sections 2.2–2.3 and 3.3 including Table 6 in [v1](https://arxiv.org/html/2612.39353v1). Results are author-reported. I did not reproduce them, compare matched budgets or test generalization to unseen tasks.

[Topic index](README.md)
