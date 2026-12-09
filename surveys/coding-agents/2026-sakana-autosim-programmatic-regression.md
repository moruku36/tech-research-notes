**English** | [日本語](2026-sakana-autosim-programmatic-regression.ja.md)

# Sakana AI’s AutoSim: fitting simulators versus discovering mechanisms

## Overview

- AutoSim searches over executable simulation programs. A coding agent selects and revises a candidate’s equations, boundary conditions, or numerical scheme. A separate evaluator runs the candidate against trajectory data, and an SQLite archive retains the versions, scores, and analyses. A candidate can optionally fit parameters on training observations.
- Across eight learned methods, the authors report that AutoSim had the lowest median error at the final rollout step on **9 of 20 datasets**, counting ties. It beat all four neural baselines on that metric on the 12 established simulations, where descriptions and, when available, reference solver code were supplied. The result is a descriptive comparison across setups with different inputs or compute budgets, not a universal ranking.
- With the equations withheld on three constructed systems, AutoSim led on final error on one and did not recover the hidden geometry of Non-Euclidean transport. On two observational RealPDEBench datasets, no learned method beat simply repeating the last observed frame on error. Prediction scores and recovery of the mechanism are separate results.

## Six practical points

- Decide upfront whether the task is reproducing a known simulator, forecasting new observations, or testing a proposed mechanism.
- Split by independent trajectories or recordings, not just time windows. Withhold final targets from search and selection.
- Compare against the last-frame baseline, a reference solver when available, and a suitable learned baseline under documented data and compute conditions.
- Report long-horizon error together with physical checks such as conservation, boundary behavior, or spectrum, plus the frequency of failed rollouts.
- Use version history to trace changes to equations and numerical choices. Ablate any proposed correction, then test it on independent conditions.
- Keep the evaluator separate from generated code, and record search cost, evaluator version, and the cost of running the selected program.

## Sources and verification scope

- Dennis G. Wilson, Robert Tjarko Lange, Aravinth Kulanthaivelu, and Stefania Druga. *Programmatic Discovery of Physical Dynamics*. arXiv v1 submitted 2026-12-07. [Record](https://arxiv.org/abs/2612.11280) and [versioned full text](https://arxiv.org/html/2612.11280v1).
- Reviewed on 2026-12-09 JST. Compared the [Sakana AI project page](https://pub.sakana.ai/autosim/) with the method, results, discussion, and selected evaluation appendices. Checked the [public implementation README](https://github.com/SakanaAI/AutoSim). Did not run the software or reproduce the benchmark.

## What the evidence supports

This is a way to generate and inspect candidate solvers, not an independent test of a physical law. The paper’s test scoring ran after search, but some windows shared trajectories or frames with search data, and strict isolation between runs was not guaranteed. Predictions were clipped before scoring, and nonfinite repetitions were excluded from stepwise medians. The authors manually inspected three solvers from separate searches. That demonstrates inspectability in those examples, not that all candidates are physically valid.

## Related note

[ShinkaEvolve program search](2025-sakana-shinkaevolve.md) describes one of the compared methods, not another release of AutoSim.
