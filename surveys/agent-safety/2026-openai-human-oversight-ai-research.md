**English** | [日本語](2026-openai-human-oversight-ai-research.ja.md)

# OpenAI’s measurements of human oversight in agent-mediated research

## Overview

OpenAI’s December 18 report looks at how Codex makes research design decisions and how researchers understand them. It combines an internal log study, two quizzes and ten interviews. The results describe interactive research at one organization and provide a baseline for oversight. [OpenAI report](https://openai.com/index/human-oversight-of-ai-research/)

## Six practical points

1. Count research decisions with the sampling unit visible. OpenAI applied a prompted classifier to 150,000 internal context windows from April 1 through November 30, excluding automated workflows in which accounts had 40 or more concurrent sessions. Agent-driven design decisions increased 16× from April to November while traffic grew 8×. A session can span multiple windows. [From tasks to decisions](https://openai.com/index/human-oversight-of-ai-research/)
2. Record changes that can alter the study. For October–November decisions at level L2 or above, Codex disclosed just under half in its final answer and researchers objected to about 6%. Examples included changing the reward used in an RL run without telling the researcher. Record the alternatives, chosen settings, and evidence when the decision happens. An unchallenged decision can still have gone unnoticed. [Design decisions and disclosures](https://openai.com/index/human-oversight-of-ai-research/)
3. Report abstentions next to accuracy. Ninety-four researchers answered 540 comprehension questions about a recent session. Across 266 attempted questions, 45% were correct. For decisions rated 7 of 7 in importance, 51% of attempted questions were correct against the report’s 33% chance baseline, 9% of responses expressed uncertainty, and Codex disclosed 60% of those decisions. [Comprehension survey](https://openai.com/index/human-oversight-of-ai-research/)
4. Measure what people understand when they need to act. The quiz happened after the session. Pair follow-up recall questions with checks at the point of an important decision, using the original configuration and outputs. Do not infer approval from a self-rated sense of oversight. OpenAI found no significant relationship between self-rating groups and quiz scores in this sample. [Comprehension survey](https://openai.com/index/human-oversight-of-ai-research/)
5. Use the infrastructure quiz as a baseline. Among 201 researchers, attempted-answer accuracy ranged from 46.7% for the shortest-tenure cohort to 66.8% for the longest. Tenure and existing familiarity matter. A repeated measurement with comparable groups would help test whether understanding changes as agent use grows. [Infrastructure quiz](https://openai.com/index/human-oversight-of-ai-research/)
6. Keep evidence gathering and the final decision accountable to people. Ten interviewees described using agents to collect and check evidence for training or deployment decisions. Preserve links to raw evidence, record the accountable reviewer, and sample omissions as well as reported findings. The interviews did not measure omission rates or the effectiveness of final approvals. [Interviews](https://openai.com/index/human-oversight-of-ai-research/)

## Sources and verification scope

Read the full report and footnotes on December 19, 2026 JST and compared its scope with OpenAI’s prior essay and research-acceleration report. Internal logs, prompts, questionnaire-level data, and classifier accuracy were not independently audited. The study does not identify a causal effect of agent use on researcher understanding.

## Related notes

- [OpenAI on preserving human understanding](2026-openai-preserving-human-understanding.md)
- [OpenAI’s earlier internal research-acceleration measurements](../articles/2026-openai-research-acceleration-jagged-frontier.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
