**English** | [日本語](2026-microsoft-review-loops.ja.md)

# Does a coding agent’s agreement make a review correct?

## Overview

In [a Microsoft experiment by Kannan, Gandhi and Bruckner](https://commandline.microsoft.com/software-factory-experiment-learning-loop-vs-conversation-loop/), a reviewer asked a coding agent to omit explicit C# array types and then to restore them about an hour later. The agent complied twice, returning four declarations to their initial state. Rewarding both replies could encourage a reviewer to generate more such work.

### What counted as agreement

Across the same 67 merged pull requests, replies reported or promised edits for 78 of 132 ordinary comments (59.1%) and 27 of 73 plausible but unnecessary suggestions (37.0%). The authors report a 22.1 percentage point gap with a 95% interval of 7.8 to 35.0 points. Replies alone cannot establish what survived in the final diff.

When asked to reject whitespace-only IDs, Copilot explained that trimming already converted them to empty strings and the existing check prevented a lookup. A reusable lesson is to trace the value from input to use before recommending another check.

### Evaluating changes to review instructions

In a separate experiment a reviewer examined past objections and subsequent changes, then proposed edits to its written guidance through pull requests for human review. Model weights stayed fixed. A separate AI graded comments against the code for correctness, importance and depth on a 0–1 scale. Judgments below 70% confidence were excluded from the mean.

Across 11 codebases with matched revisions of the same pull requests, the evolving reviewer led the initial snapshot by 0.163 grade points (95% interval 0.069–0.251). This measures comment quality under that rubric. It cannot establish a reduction in production defects. The comparison could also inform the [shared Copilot checks](2026-makabe-copilot-harness.md).

## Six practical steps

1. Pair unnecessary suggestions with acceptable rebuttals.
2. Keep those evaluation cases out of guidance updates.
3. Record replies, edit commits and final diffs separately.
4. Check rebuttals by tracing input values through the code.
5. Run both versions of the instructions on the same commit.
6. Report the share of ungraded comments alongside mean grades.

## Sources and scope

Added 2026-12-29 JST. The article page returned 403. I read the full December 28 UTC entry and rubric in [Microsoft’s official RSS feed](https://commandline.microsoft.com/feed/). Results are author-reported. I did not inspect the original PRs or grading logs or independently rescore the comments.

[Topic index](README.md)
