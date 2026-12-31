**English** | [日本語](2026-npaka-physical-ai-2027.ja.md)

# Physical AI in 2027 through task completion and recovery

## Overview

[npaka’s December 31 outlook](https://note.com/npaka/n/nfd593ac537aa) draws on 2026 research and products. In the red cup example a robot must find the cup, estimate its position, grasp it, move it and check where it ended up. Missing a failure also removes the opportunity to retry.

### Where the ten technologies fit

- **Decisions and execution** — Robot foundation models, agentic robotics, robot harnesses and world models. The harness exposes sensors and actions to the planning agent. [Cosmos Policy](https://research.nvidia.com/labs/cosmos-lab/cosmos-policy/) uses predicted future images and expected rewards to plan actions.
- **Motion and mobility** — Motion imitation and vision-language navigation address learning human movements and reaching a destination described in words.
- **Learning and transfer** — Cross-embodiment transfer, real-to-sim-to-real and physical recursive self-improvement (RSI).
- **Hardware** — Open-source humanoids. Wider participation by small teams is the author’s expectation.

### Completion, self-assessment and learning

If each step succeeds independently with probability 0.95 and there are no retries, ten steps succeed together with probability 0.95¹⁰ ≈ 59.9%. In practice an early perception error can affect later steps, while another grasp attempt may recover the task.

[Scale Labs](https://labs.scale.com/blog/agentic-robotics-can-frontier-models-drive-a-real-robot) had a human judge final states across 600 trials on ten tasks with a dual-arm robot. For newer models, humans confirmed 83–96% of claimed successes. That denominator includes only trials in which the model reported success.

[Physical2RSI](https://physical2rsi.github.io/) reviews evidence for better behavior and learning procedures. Among the physical studies reviewed, none isolated the contribution of recursion in a controlled comparison showing how improving the improvement process benefited subsequent revisions.

## Six practical steps

1. Define completion as an observable state.
2. Record trials with unfamiliar settings or objects separately.
3. Identify the first failed step and its downstream effects.
4. Compare the robot’s success claims with independent human judgments.
5. Count first-pass completions, autonomous recoveries and human interventions separately.
6. Compare adaptive learning procedures with fixed ones under the same trial budget.

## Sources and scope

Added 2026-12-31 JST. Checked the article and three linked sources above. Other products were not exhaustively reviewed. No hardware tests were reproduced. Long-term household performance and adoption in 2027 remain open.

[Topic index](README.md)
