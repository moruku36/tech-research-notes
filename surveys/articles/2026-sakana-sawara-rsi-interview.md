**English** | [日本語](2026-sakana-sawara-rsi-interview.ja.md)

# Sakana Sawara and the 100-fold development cost claim

## Overview

TBS CROSS DIG with Bloomberg interviewed Sakana AI CEO David Ha about Sawara, a family of language models that Sakana AI plans to pretrain in-house. The interview was recorded on December 3 and published on December 17, 2026. In the timestamped transcript, Ha describes a ten- to hundredfold reduction in training costs as a hypothesis, depending on the phase of development. Sakana AI plans to release the weights of the first model, Sawara Small, in spring 2027 if development goes to plan. The checked sources provide no Sawara benchmark results or cost breakdown for an equivalent model developed without the proposed approach. [TBS program](https://newsdig.tbs.co.jp/articles/withbloomberg/3164795?display=1) · [Interview at 24:20](https://www.youtube.com/watch?v=oY-kX5nmAXg&t=1460s) · [Transcript](https://fasttube.cc/en/v/oY-kX5nmAXg) · [Roadmap](https://sakana.ai/symposium-2026/)

## Six practical points

1. Track the Small release as a milestone. The symposium roadmap describes a planned December start for Small’s pretraining, a conditional spring 2027 weight release, and a larger model later. The December Hitachi alliance announcement reiterates the spring plan. The actual training start, final release date, and weight license remain unverified. [Symposium roadmap](https://sakana.ai/symposium-2026/) · [Hitachi alliance](https://sakana.ai/hitachi-sakanaai/)
2. Keep product baselines straight. Sawara is being designed for tool use, coding, and long-running work. Namazu Small is already released and built on NVIDIA Nemotron 3 Nano, while Fugu Max v2 orchestrates other models. Product results from either are evidence for that product. Evaluate Sawara itself on equivalent tasks, with the same harness and limits, once it is available. [Sawara design](https://sakana.ai/symposium-2026/) · [Namazu Small](https://sakana.ai/namazu-small/) · [Fugu Max v2](https://sakana.ai/sakana-code-release/)
3. Ask for cost per comparable result. Break out data preparation, experiments and reruns, the final training run, post-training, evaluation, and agent inference. Distinguish compute spending from total R&D costs. The Epoch AI analysis cited at the symposium estimates that final runs were about 10% of OpenAI’s 2024 R&D compute spending. In that example, if the final-run cost stayed fixed, eliminating all other compute spending would still leave about a tenth of the original bill. A hundredfold cut to the total would also require reducing the cost of final runs. [Interview at 24:20](https://www.youtube.com/watch?v=oY-kX5nmAXg&t=1460s) · [Epoch AI method and estimates](https://epoch.ai/gradient-updates/r-and-d-vs-training-compute)
4. Read the public RSI experiments at their tested scale. In MASS, two rounds of workflow search and fine-tuning of Qwen3.6-27B produced 1.2–1.6× the base model’s score per output token on four research benchmarks. The authors report a ratio below the base model on two software engineering benchmarks. This metric excludes the cost of developing a new foundation model. [MASS results and Figure 3](https://pub.sakana.ai/mass/) · [Preprint v1](https://arxiv.org/abs/2610.12176v1)
5. Check what the system improved and who accepted it. The roadmap describes a progression from AI-assisted human research toward using Sawara to help develop later versions. For each reported improvement, look for the human contribution, which model or workflow changed, and evaluations that were held out from the improvement process. The RSI Lab also reports regressions outside benchmarks as a failure mode. [Symposium roadmap](https://sakana.ai/symposium-2026/) · [RSI Lab](https://sakana.ai/rsi-lab/)
6. Check which partnership milestones have been demonstrated. The Hitachi announcement identifies environments for future validation and says specialists will make the final decision before remediation is applied to operational systems. Look for deployment results, oversight, and the actual dependencies of the proposed sovereign platform before relying on the announcement for procurement. [Hitachi alliance](https://sakana.ai/hitachi-sakanaai/)

## Sources and verification scope

- On December 18, 2026 JST, checked the public YouTube metadata and chapter descriptions and the broadcaster’s program page. The official caption request returned no text. The interview details in this note draw on the relevant timestamped excerpts from the [third-party transcript](https://fasttube.cc/en/v/oY-kX5nmAXg), cross-checked where possible against the company roadmap and published research. The transcript was not checked against the audio.
- The actual training budget, release license, independent Sawara evaluations, and success of its self-improvement loop remain unverified. The discussion of a possible IPO is outside this technical note.

## Related notes

- [Sakana Code and Fugu Max v2](../coding-agents/2026-sakana-code-fugu-max-v2.md)
- [The Agentic Scientist and the scope of its experimental evidence](../coding-agents/2026-sakana-agentic-scientist.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
