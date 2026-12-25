**English** | [日本語](2026-rsibench.ja.md)

# RSIBench tests whether agents can improve their own harnesses

## Overview

In [RSIBench by Zhang et al.](https://arxiv.org/abs/2612.41450), each agent can edit 18 modules of Pi, the software that runs it. Model weights stay fixed. The agent uses accepted edits both to solve tasks and to propose the next change.

The authors split 100 tasks evenly within Terminal, Environment Learning, Software Engineering and Science. They used 50 tasks to select changes and 50 others to compare the initial and final harnesses. Each of seven models ran one five-round search per domain.

### Where did a completion check help?

Table 2 reports higher averages across the 50 held-out tasks for all seven models. Claude Opus 5 gained 8.33 percentage points overall. In software engineering it added a reminder to reread the request and rerun relevant tests before finishing. Its score rose from 66.67 to 79.17.

GPT-5.5 gained 0.55 points overall, gaining 8.33 in software engineering and losing 8.33 in science. Its science training score had improved, so selection scores alone would have missed the regression.

## Six practical steps

1. Reserve tasks for final evaluation before selecting edits.
2. Keep each software repository on one side of the split.
3. Fix model weights and save the baseline and each accepted revision.
4. Log extra tests and costs triggered by completion checks.
5. Review each domain before adopting a shared configuration.
6. Repeat the search to see whether gains recur.

## Sources and scope

Added 2026-12-26 JST. Checked the [Hugging Face title](https://huggingface.co/papers/2612.41450), section 3, Tables 1 and 2 and revision examples in [v1](https://arxiv.org/html/2612.41450v1). The measurements are the authors’. I did not test variation across repeated searches or reproduce the results locally.

[Topic index](README.md)
