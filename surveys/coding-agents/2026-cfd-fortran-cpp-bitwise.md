**English** | [日本語](2026-cfd-fortran-cpp-bitwise.ja.md)

# Bitwise validation of a Fortran-to-C++ CFD port

## Overview

[Suzuki et al.](https://arxiv.org/html/2612.30539v1) used OpenCode and a self-hosted DeepSeek-V4-Flash-0731 on four 80 GB A100 GPUs at Kyoto University to port a gas–liquid flow solver. The roughly 110,000 input lines included unfinished and unused Fortran code. The agent selected and translated the routines reachable under one simulation configuration.

During the port, humans set acceptance criteria, restarted stalled work and expanded test coverage without directly editing or reviewing code, including test scripts. The authors recorded 18 active days, 865 human instructions and about 7.2 billion tokens, including 7.0 billion cached tokens, across setup, translation, refactoring, tests and debugging.

### What a longer run missed

[Section 4.2](https://arxiv.org/html/2612.30539v1#S4.SS2) reports bitwise comparisons against the original solver using physical quantities written through MPI-IO for simulation restarts.

- On the agent’s chosen 16³ grid with eight MPI processes, outputs matched for 20 steps and continued to match through 1,000 steps.
- When humans requested broader tests, a 32³ grid with 12 processes exposed a mismatch after 25 steps. The agent corrected issues including array indexing, reversed subtraction operands and missing exchanges between neighboring subdomains.
- After the fixes, a human independently tested several AArch64 configurations for over 10,000 steps each. Every quantity examined matched bit for bit.

Even with broader tests, the subtraction error produced a difference of only about one unit in the last place after several dozen steps. A tolerance check could have accepted it. Bitwise comparison flagged it, but cannot expose internal differences that never reach the selected outputs.

## Six practical steps

1. Record the input tree size and the execution paths covered by the port separately.
2. Pin the reference implementation, compiler, libraries and runtime environment.
3. Select the quantities and output times to compare.
4. Vary grid size and parallel decomposition as well as run length.
5. Reserve independent acceptance cases beyond the agent’s tests.
6. Evaluate performance separately after confirming numerical reproduction.

## Sources and scope

Added 2026-12-22 JST. Checked the [public AIDB summary](https://ai-data-base.com/timeline/read/168529) against sections 3–5 of the [December 18 preprint](https://arxiv.org/abs/2612.30539). This single case does not establish equivalence on untested paths or other platforms, or a speedup. We did not reproduce the port or simulations.

[Topic index](README.md)
