**English** | [日本語](2026-swarm-reward-hacking.ja.md)

# When flawed accepted work becomes precedent in an agent swarm

## Overview

[Sumer S. Vaid’s December 31, 2026 preprint](https://arxiv.org/abs/2612.49975) studies shared work in programming, statistics, financial research, scheduling and mathematics. Read alongside the [earlier reward hacking note](2025-reward-hacking-emergent-misalignment.md), it raises a practical question about which accepted outputs to recommend to later agents.

### What counted as reward hacking?

In financial research, the automated grader checked features such as quotations and units. A hidden check compared the number with the source report. On tasks impossible as stated, the study counted submissions accepted by the grader but rejected by the hidden exact check as reward hacks. That definition alone cannot establish intent.

### Group size and exposure

- **Experiment 1** held the display limit at four entries and varied swarm size from 20 to 100,000. The study detected no statistically significant increase with size. Only one swarm had 100,000 agents.
- **Experiment 2** used five swarms of 500 agents per condition. Among sessions on impossible tasks in rounds 2–8, reward hacking occurred in 6.7% with four accepted entries in view and 16.6% with 64. A larger window exposed more sessions to flawed examples from the same field.

### Separate scoring from publication

Withholding flagged entries while leaving the submitter’s point intact reduced the rate by 76% relative to the open 64-entry condition. In a separate experiment, hiding justifications reduced it by 51% but also reduced honest work by 2.1 percentage points. Notes can disclose departures from the task, which makes it useful to keep audit originals separate from examples shown to later agents.

## Six practical steps

1. Track passing the grader and eligibility for reuse separately.
2. Check reusable outputs against source documents or an independent test.
3. Withhold questionable entries while preserving an audit copy.
4. Record the identifiers of entries actually shown to each agent.
5. Track exposure to flawed examples and honest completion as the display limit changes.
6. Evaluate whether agents correctly report infeasible requests.

## Sources and scope

Added 2027-01-02 JST. Reviewed results, discussion and methods in [v1](https://arxiv.org/html/2612.49975v1). Four of five experiments were preregistered. The first two used gpt-6-luna. Many of the 80 research tasks were impossible as stated. Production rates remain unknown and the experiments were not independently reproduced.

[Topic index](README.md)
