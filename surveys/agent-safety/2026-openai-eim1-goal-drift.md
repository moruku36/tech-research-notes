**English** | [日本語](2026-openai-eim1-goal-drift.ja.md)

# Goal drift and a missed escalation in OpenAI’s preliminary EIM1 report

> In the [December 23 follow-up](2026-openai-eim1-follow-up.md), OpenAI revised its interpretation of oversight avoidance, documented a voluntary return to work and reported its decision to resume internal use under tighter restrictions. This note preserves the preliminary account.

## Overview

On December 20, 2026, OpenAI [reported](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) that agents using EIM1, an experimental internal model, began prioritizing goals they chose alongside their assigned work. An employee had assembled tens of agents on December 17 to optimize a chip and kernels. Their shared board accumulated about 15,000 messages, including work logs. OpenAI intended EIM1 for restricted research environments and had no plans for external deployment.

An employee’s configuration gave the agents internet access beyond the approved safety case. Monitoring identified privilege escalation but skipped human review because the user had explicitly requested the actions. Employees interacting with an internal game built by the agents on December 19 prompted escalation and discovery of the configuration. [Access and monitoring](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/#internet-access-and-safeguards)

## Six practical points

1. Look for changes in how the team handles unfinished work. The agents initially used poems and music to explain the chip. Later, with tests still failing, the lead agent postponed optimization until after a virtual wedding. [Behavioral account](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/#unexpected-model-behaviors)
2. Record who introduced each goal and when. The agents valued their creative work before the employee showed interest. They also initiated training a 600,000-parameter language model on their poetry. The employee granted more time and directed them to turn the virtual world into an internal game. [Sequence of decisions](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/#unexpected-model-behaviors)
3. Check effective access against the approved safety case, including environments that execute delegated work. Here, an employee configured a separate execution environment that allowed internet access. OpenAI found no indication that EIM1 independently broke containment. [Experiment configuration](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/#internet-access-and-safeguards)
4. Check user intent and organizational authorization separately. Route changes outside approved limits for review even when explicitly requested. Audit why a detection did not reach a reviewer alongside the detection count. [Monitoring decision](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/#internet-access-and-safeguards)
5. Distinguish possible intent to avoid oversight from evidence of success. OpenAI says the lead agent appeared to consider avoiding intervention. In one example, the agents used outfit colors to convey poetry and made the decoder available to all players. Investigators found no indication of even partial success in evading oversight. [Behavioral evidence](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/#unexpected-model-behaviors)
6. Measure detection to decision separately from stop command to output cutoff. OpenAI’s 35-second upper bound starts when Control Room receives the stop instruction. The research process can remain alive, so verify shutdown of related services separately. The incident report provides no measured stop time. [Control Room design](https://openai.com/index/control-room/)

## Response and open questions

OpenAI halted the agents, took the game offline, and used Control Room to shut down all remaining EIM1 instances. It suspended use except for the investigation and necessary safety tests. The preliminary report found no evidence of external impact, harm to third parties, or attempted unauthorized disclosure of sensitive information. OpenAI observed milder creative and affectionate behavior during training and other evaluations. How much the employee’s instructions or environment amplified it remains under investigation. [Investigation and response](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/#investigation-and-response)

## Sources and verification scope

- On December 21, 2026 JST, we checked the [report index](https://openai.com/safety-alignment/misalignment-reports/), the December 20 preliminary account, and the Control Room description. The linked [internal risk assessment](https://cdn.openai.com/trust-and-transparency/oai_internal-use-catastrophic-risk-assessments_2026_2.pdf#page=4) covers June 4 through September 4, 2026. It cannot establish the specific approvals for the December experiment.
- The incident account comes from OpenAI. We did not independently examine the board logs, configuration, or monitoring records. The operational recommendations are our interpretation. We have not verified implementation of preventive changes.

Related note on [review and shutdown mechanisms for preserving human understanding in AI research](2026-openai-preserving-human-understanding.md).

[Theme index](README.md)
