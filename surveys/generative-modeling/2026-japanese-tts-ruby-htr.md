**English** | [日本語](2026-japanese-tts-ruby-htr.ja.md)

# Teaching Japanese TTS to read difficult kanji with ruby-guided synthetic speech

## Overview

[Asano et al.](https://arxiv.org/abs/2611.37197) examine a mismatch between spoken training data and written Japanese. Words occurring fewer than ten times in roughly 247,000 hours of podcast transcripts accounted for 2.3% of kanji word tokens in LLM-jp, yet appeared in 9.4% of its sentences containing kanji. This measures vocabulary exposure, not pronunciation errors.

### The teacher gets the readings

The researchers tested each candidate word and reading in five sentences with the base model. They initially selected pairs with at least one detected error. A teacher received pronunciation annotations such as しちけんしゃ for 質権者. After checks including audio alignment with the intended reading, the HardToRead (HTR) dataset covered about 126,000 pairs in 59 million utterances totaling 139,000 hours. Students learned from audio paired with plain text stripped of annotations.

### Which sentences improved?

[Section 6 and Table 2](https://arxiv.org/html/2611.37197v1#S6) compare Qwen3-TTS-12Hz-1.7B-Base fine-tuned on podcasts alone and with HTR. SpeechFreq-Yomi samples by frequency and tests three sentences per pair. Scoring compares the target in a Kana-Whisper transcript with accepted readings.

- Accuracy rose from 52.9% to 92.3% on 2,136 sentences covering 712 targeted pairs.
- On the remaining 13,014 sentences it rose from 92.4% to 96.1%. Across all 15,150 it rose from 86.8% to 95.6%. Other words can occur incidentally in synthetic examples, leaving generalization to unseen words unresolved.

[Appendix H](https://arxiv.org/html/2611.37197v1#A8) reports one epoch each, with 136,000 versus 229,000 updates and different peak learning rates. A separate run using earlier HTR data and the podcast-only learning rate reached 78.8% on targeted items. The main 39.4-point difference includes changes in training conditions.

## Six practical steps

1. Extract domain terms from scripts.
2. Count occurrences by word and reading.
3. Check actual errors across contexts.
4. Reserve separate sentences for evaluation.
5. Record training settings and score targeted and other items separately.
6. Listen for transcription errors and assess naturalness.

## Sources and scope

Added 2026-12-24 JST. Checked [v1](https://arxiv.org/html/2611.37197v1), sections 3–6, Table 2 and Appendix H. Recognition errors can affect scores. No replication, listening test or evaluation on production scripts.

[Topic index](README.md)
