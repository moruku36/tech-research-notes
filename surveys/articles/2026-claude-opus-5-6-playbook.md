**English** | [日本語](2026-claude-opus-5-6-playbook.ja.md)

# Scoring tasks and setting stopping rules for Claude Opus 5.6

## Overview

[Addy Osmani’s guide](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) recommends giving the model a goal, a way to score its work and a time budget while leaving the approach open. This companion to the [launch and migration notes](2026-anthropic-claude-opus-sonnet-5-6.md) looks at when to stop checking.

In [Figure E](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/#give-it-the-full-problem), Python-Markdown repeatedly scanned a whole paragraph after converting each link. At medium effort without web access, Opus 5.6 found this bottleneck in five of five runs and 5.5 in two. For 1,000 links in one paragraph, code representative of the majority of runs took 0.03 and 3.96 seconds respectively to convert the input. These are individual conversion timings. The article gives no five-run mean. Opus 5.6 spent 4–11 minutes per run working on the fix.

In [Figure I](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/#change-the-requirements-midway), the central board hole grew from 12 to 22 mm and a smaller hole moved. At max effort, 5.6 passed all 70 checks in three of five runs after the change and four after shared review feedback and individual test results. The team revised some checks after starting and repeated the final round for both models. Under the original checks, 5.6 passed only two of five final runs. Opus 5.5 passed zero under either final scoring scheme. The author acknowledges choosing an area where 5.5 was known to struggle.

## Six practical takeaways

1. Provide a reproducible input, a timing method and the tests that must keep passing.
2. Use identical inputs before and after the fix. Track runtime and engineering time separately.
3. Attach drawings or screenshots directly and request a list of discrepancies across sources.
4. Mark what changes and what stays fixed. Preserve earlier scores when revising checks.
5. For small edits, run focused tests once and the full suite once at the end. Avoid repeating passing tests.
6. Allow deeper checks for migrations or intermittent failures. Request a list of unfinished checks at timeout.

## Sources and scope

- Added December 22, 2026 JST. Checked the December 21 article, notes for Figures E and I and [review limits](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/#decide-how-much-it-should-check-its-work). The author reports that a suggested duration sometimes led to unfinished work.
- The figures come from vendor demos. The board was simulated. We did not rerun the benchmark or manufacture or test hardware.

[Topic index](README.md)
