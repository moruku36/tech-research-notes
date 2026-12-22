**English** | [日本語](2026-smat-agent-teams.ja.md)

# How SMAT agents revise team assignments and shared context

## Overview

In [Zhang et al.’s preprint](https://arxiv.org/html/2612.34628v1), every member can recruit peers and coordinate pauses, restarts and departures. Members can search, edit and delete shared notes. Correcting an interface description changes what subsequent searches return. Earlier readers may still be working from the old version.

### Comparing three-hour runs

Table 1 averages hidden test pass rates across five ProgramBench programs using GPT-6.2-sol. Fixed 32-member Agensh teams averaged 64.14% and SMAT averaged 73.05%, a gain of 8.91 percentage points. The authors report total costs of $3,051 and $1,731 respectively. FFmpeg alone went from 25.55% to 52.32%, so the mean masks substantial variation.

Union@16 counts any test passed by at least one of 16 independent runs. At checkpoints within each task’s Union@16 budget, a single SMAT submission per task averaged 71.40% against the pooled 63.04%. SMAT trailed on GROMACS.

## Six practical steps

1. Establish a fixed-team baseline.
2. Match time and cost limits per task.
3. Log why and when assignments change.
4. Version shared specifications.
5. Refresh assumptions on resume.
6. Run hidden tests against one integrated deliverable.

## Sources and scope

Added 2026-12-23 JST. Checked the [Hugging Face listing](https://huggingface.co/papers/2612.34628) and [v1](https://arxiv.org/abs/2612.34628v1), sections 2–3 and Table 1. No replication or production cost study.

[Topic index](README.md)
