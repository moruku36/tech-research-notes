**English** | [日本語](2026-upuractice-kaggle-llm.ja.md)

# Testing answer order and probability estimates in upura’s Kaggle LLM labs

## Overview

[Shotaro Ishihara’s article](https://upura.hatenablog.com/entry/2026/12/28/163302) explains the design of the two Kaggle labs on [upuractice](https://upura.github.io/upuractice/). Given a Chatbot Arena conversation, predict the probabilities of a human choosing A, B or a tie. The labs teach participants to check validation and submission assumptions when coding agents write the implementation.

### Training and submission

[Part 1](https://upura.github.io/upuractice/kaggle-llm-starter-part1/) stratifies 57,477 examples across five folds. It excludes model names unavailable at test time. Because prompts recur across matchups, grouping by prompt would help measure generalization to unseen questions. Separate notebooks train Gemma 3 1B with LoRA and load the saved adapter for offline submission.

### What changes when answers swap positions?

[Part 2](https://upura.github.io/upuractice/kaggle-llm-starter-part2/) repeats inference with answers reversed, swaps the two win probabilities back and averages both predictions. The tie column stays in place.

On 1,000 examples from Fold 0, the difference between mean predicted A and B win probabilities narrowed from +0.0484 to −0.0006. Accuracy rose from 37.0% to 40.1%. Log loss, which measures the probability assigned to the actual outcome, improved by just 0.00040, from 1.08763 to 1.08723. Balanced average probabilities alone cannot establish accurate predictions for individual examples.

The TF-IDF and LightGBM log loss of 1.01739 combines held-out predictions for all 57,477 rows across five folds. Use the same rows before comparing it with the 1,000-example result.

## Six practical steps

1. Restrict features to columns available at submission.
2. Check whether prompts cross fold boundaries.
3. Fit vocabulary and dimensionality reduction within each training split.
4. Check the probability mapping after swapping A and B.
5. Score calibration and blending on data withheld from tuning.
6. Build the submission offline from saved weights.

## Sources and scope

Added 2026-12-28 JST. Reviewed the December 28 article, lab catalog and published explanations and results in Parts 1 and 2. See the [repository snapshot](https://github.com/upura/upuractice/tree/7dca50a01dcd7747ba42f06f2950d691cd646b74). Figures are the author’s. I did not rerun the notebooks or submit to the hidden test set.

[Topic index](README.md)
