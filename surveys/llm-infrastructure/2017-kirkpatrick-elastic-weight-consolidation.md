**English** | [日本語](2017-kirkpatrick-elastic-weight-consolidation.ja.md)

# Elastic weight consolidation and the limits of continual learning

## Overview

- Elastic weight consolidation (EWC) adds a quadratic penalty to the new task’s loss. The penalty anchors each parameter to its earlier value and weights the cost of moving it by a diagonal Fisher information estimate from the earlier task. The derivation uses a local, factorized Gaussian approximation to the earlier parameter posterior, so interactions between parameters do not appear in the penalty. [arXiv v2, §2 and Equation 3](https://arxiv.org/html/1612.00796v2)
- In the permuted MNIST experiment, each task applied a different fixed pixel permutation to all images and used the same ten digit labels. A fully connected network trained sequentially without revisiting earlier training sets retained more of its earlier performance with EWC than with plain SGD or uniform quadratic anchoring in the three-permutation comparison. A longer sequence compared EWC with SGD plus dropout and early stopping. That protocol still used earlier-task validation sets for early stopping. [Figure 2 and Appendix §4.1](https://arxiv.org/html/1612.00796v2)
- In Atari, each run used ten games sampled from 19 that standalone DQNs had already shown they could learn to human level within 50 million frames. Games could recur. The shared network used task-specific gains and biases, separate short-term replay buffers, and a context model to infer game identity. EWC was enabled for a game after 20 million frames on it. It outperformed the no-penalty comparison in total human-normalized score, capped at one per game, while remaining below ten separately trained DQNs. [Figure 3 and Appendix §4.2](https://arxiv.org/html/1612.00796v2)

## Six practical points

- Retest every earlier task after each training stage and report new-task performance alongside retention.
- Record whether task boundaries and identities are available during training and inference.
- Compare against plain sequential training, uniform anchoring, and replay under stated memory and compute budgets.
- Tune the strength of consolidation against both earlier-task regressions and new-task progress.
- Record which data were used to estimate weight importance and which earlier-task data were used for validation.
- Evaluate class-incremental settings separately if the model must choose among all previously seen classes.

## Sources and verification scope

- James Kirkpatrick et al., [*Overcoming catastrophic forgetting in neural networks*](https://arxiv.org/abs/1612.00796v2), arXiv v2 revised 2017-01-25. Published in [PNAS 114(13), 3521–3526 (2017)](https://doi.org/10.1073/pnas.1611835114).
- Checked on 2026-12-13 JST. Read the method, Figures 2–3, discussion, and appendices in arXiv v2, and compared the claims with the later study below. The experiments were not rerun. [arXiv v2 full text](https://arxiv.org/html/1612.00796v2)

## Limits and follow-up

In the original Breakout perturbation experiment, changes along directions the Fisher approximation treated as unimportant still reduced performance. The authors took this as evidence that the approximation can be overconfident. Huszár later argued that a recursive Laplace derivation yields one penalty centered at the latest optimum, with accumulated Fisher weights, and that separate anchors can double-count earlier evidence. Kirkpatrick et al. defended their empirical results and noted that the proposed alternative had not been validated on tasks of comparable complexity in that exchange. [Original Figure 3C](https://arxiv.org/html/1612.00796v2) · [Huszár’s note](https://doi.org/10.1073/pnas.1717042115) · [Authors’ reply](https://doi.org/10.1073/pnas.1800157115)

In 2022, van de Ven, Tuytelaars, and Tolias found that EWC approached joint training on their task-incremental Split MNIST and Split CIFAR-100 tests when context identity was supplied at inference. It was close to the plain sequential baseline in their class-incremental tests, which required discrimination across all seen classes without the context supplied. The original evidence concerns digit classification and Atari. Whether the same penalty meets retention requirements for a given LLM remains an empirical question. [*Three types of incremental learning*, Tables 2–3](https://www.nature.com/articles/s42256-022-00568-3)

## Related note

[Language Models Need Sleep](2026-google-sleep-continual-learning.md) describes a later LLM study using a different consolidation mechanism.
