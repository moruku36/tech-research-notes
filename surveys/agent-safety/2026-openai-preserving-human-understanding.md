**English** | [日本語](2026-openai-preserving-human-understanding.ja.md)

# OpenAI on preserving human understanding in AI research

## Overview

- Kai Chen and OpenAI argue that repeated delegation can erode the expertise needed to direct AI research. They propose making human understanding an explicit goal and adjusting the evidence required for a result to the consequences of using it.
- OpenAI reports requiring human authorship and review of workload safety cases. For AI-proposed methods moving into large-scale training, the authors propose that a research owner defend the experimental evidence before peers with relevant expertise.
- OpenAI says it is forgoing full recursive self-improvement, defined as a closed loop in which AI designs, trains, and uses successor models without human assessment and decisions about adoption or scaling. The essay allows for research automation under human direction and says the old RSI team is being renamed Research Intelligence.

## Six practical points

- Set the evidence requirement for each use, from reproducing a low-stakes result to scrutinizing the rationale for scaling a training method.
- Measure whether reviewers can find the underlying experiments, explain the limits of a conclusion, and identify evidence that would change the decision.
- Give the research owner time to review the work and have subject experts question the evidence before committing to large-scale training.
- Tie each workload safety case to the jobs it covers, the protections it requires, and the person responsible for investigating failures.
- Test stop controls separately from reviewer comprehension. OpenAI reports that Control Room stops further model output within 35 seconds of receiving a stop instruction for a research job, and that the job process may remain alive.
- Preserve hands-on research and mentoring, and define who can withhold approval or ask for further evidence.

## What remains unverified

- The essay describes comprehension metrics as under development. It provides no benchmark results, minimum reviewer performance, or decision threshold for slowing or pausing development.
- The public material leaves open how often reviewers catch material errors, how disagreements affect decisions, and whether the stated review and stopping procedures work consistently under routine and exceptional conditions. The Control Room timing is reported by OpenAI.
- Both the essay and the technical account are company publications. They leave open how authority would be shared beyond specialists and how other developers would verify and enforce common pacing rules.

## Sources and verification scope

- Read the public essay and footnotes, including the definition of full recursive self-improvement and the team name change. Kai Chen and OpenAI, published December 14, 2026. Checked December 16, 2026 JST. [Preserving human understanding in the age of superintelligence](https://openai.com/index/preserving-human-understanding/)
- Cross-checked the publication date, authors, description of human review, and footnotes in OpenAI’s Japanese edition of the same essay. [Official Japanese edition](https://openai.com/ja-JP/index/preserving-human-understanding/)
- Cross-checked the description of research inference authorization and the scope and timing of stop behavior against OpenAI’s technical account. Internal job logs, safety cases, and review outcomes were unavailable for independent verification. [Control Room](https://openai.com/index/control-room/)
- Read the related proposals on capability thresholds and on publishing pretraining measurements. Those measurements track model prediction performance on an evaluation corpus. The new essay calls for a separate measure of what humans can understand or verify. [People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future/), [Perplexity and intelligence](https://openai.com/index/perplexity-and-intelligence/)

## Related notes

- [OpenAI’s proposal for capability thresholds and human control](2026-openai-human-control-superintelligence-standards.md)
- [Perplexity and intelligence: pretraining measurement and safety proposals](../articles/2026-openai-perplexity-intelligence.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
