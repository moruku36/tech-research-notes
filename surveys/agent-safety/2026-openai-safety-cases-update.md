**English** | [日本語](2026-openai-safety-cases-update.ja.md)

# How OpenAI approves research workloads and pauses model output

## Overview

[OpenAI’s December 22 update](https://openai.com/index/openai-safety-cases-update/) says Control Room enforces coverage by an approved safety case before any internal research job involving inference can run. Reviewers examine evidence of model alignment, containment and monitoring. Work beyond existing coverage requires an amendment or a new approval.

### Scale changed the decision

After roughly 10,000 agents shared a message board for the Navier–Stokes research, OpenAI suspended further fleet experiments with that model on September 10. Following monitoring evaluations, the team resumed on October 20 with up to 64 concurrent agents. Stricter monitoring accompanied an increase to 2,048 on October 28. These limits applied to those experiments.

### Scope of a pause

The [redacted IM2 reinforcement learning case](https://cdn.openai.com/pdf/b3c67671-2ae4-4106-bb8d-2ede5fc5b389/im2-reinforcement-learning-safety-case.pdf#page=11) required an automatic sampling pause within 30 minutes for an unresolved top-priority alert unless an authorized reviewer cleared continuation. Failure to confirm monitor health also required stopping output. [PDF page 9](https://cdn.openai.com/pdf/b3c67671-2ae4-4106-bb8d-2ede5fc5b389/im2-reinforcement-learning-safety-case.pdf#page=9) explains that active tools and network transfers can continue after inference stops. Internal Codex access to IM2 needed separate approval.

Across mainline frontier RL and post-training runs from September through November, OpenAI recorded at least 41 output pauses. Control failures including monitoring accounted for 33. Seven investigations of model behavior accounted for eight. These counts cannot establish a misbehavior rate.

## Six practical steps

1. Specify approved models, tools and concurrency.
2. Identify changes outside the approval.
3. Assign reviewers and deadlines by alert level.
4. Test detection of monitoring outages.
5. Verify stops for inference, tools and traffic separately.
6. Record evidence for resumption and revised limits.

## Sources and scope

Added 2026-12-24 JST. Reviewed the update and the redacted IM2 pause criteria and limitations. See also the [EIM1 preliminary report](2026-openai-eim1-goal-drift.md). Redacted thresholds, internal logs and enforcement effectiveness were unavailable for independent verification.

[Topic index](README.md)
