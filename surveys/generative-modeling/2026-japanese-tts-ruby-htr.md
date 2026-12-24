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

### LongTail-TTS release and revised evaluation

[Sakana AI’s release](https://pub.sakana.ai/j-tts/) links [model weights](https://huggingface.co/SakanaAI/longtail-tts) under a non-commercial license, [inference and evaluation code](https://github.com/SakanaAI/longtail-tts) and the [SpeechFreq-Yomi test set](https://huggingface.co/datasets/SakanaAI/speechfreq-yomi-bench). The test set contains text for evaluation only. It does not include the 139,000 hours of training audio.

The dataset card reports 1,344 revised sentences with unchanged IDs relative to v1. Match the text, generated audio and transcripts by release as well as ID. In the release results, adding HTR to real speech raised accuracy from 88.3% to 96.6% overall (15,150 sentences), from 55.3% to 91.6% on targeted items (2,052 sentences) and from 50.0% to 92.0% on words absent from the transcript sample (150 sentences). The absent group is defined by frequency and can overlap with targeted items. Differences from v1 cannot establish a model improvement or regression by themselves.

## Six practical steps

1. Extract domain terms from scripts.
2. Count occurrences by word and reading.
3. Check actual errors across contexts.
4. Reserve separate sentences for evaluation.
5. Record training settings and score targeted and other items separately.
6. Listen for transcription errors and assess naturalness.

## Sources and scope

Checked the release page, model and dataset cards and code README. Added 2026-12-24 JST. Checked [v1](https://arxiv.org/html/2611.37197v1), sections 3–6, Table 2 and Appendix H. Recognition errors can affect scores. No replication, listening test or evaluation on production scripts.

[Topic index](README.md)
