**English** | [日本語](2026-lai-pstack.ja.md)

# How pstack changed test order and fault detection in Claude Code

## Overview

[laiso’s December 26 experiment](https://blog.lai.so/pstack/) complements the [earlier note on Lauren Tan’s design principles](2026-lauren-tan-agent-code-quality-verification.md) with Claude Code execution logs. The author ran the same tasks with Opus 5.5 with and without pstack.

### Two different counts of fifteen

- **Order of work** — Across five tasks run three times each, the regression test failed for the intended reason before the first production edit in 14/15 runs with pstack and 1/15 without. On the first Expensify task, some unaided runs wrote a test after fixing the code and reverted the fix to confirm failure. That check falls outside the test-first definition.
- **Detection** — On Expensify #46371 alone, the author tested each of three generated suites per condition against five seeded defects in the fixed code. One defect moved only one held expense. The suites detected 5/15 cases with pstack and 9/15 without. Reusing one task and the same suites limits any inference about whether pstack generally reduces detection.

### Delegation in practice

Subagents started in 1/15 runs with pstack and 0/15 without. On the first task the author’s Yakimo workflow launched all five stages in each of three runs. The fix stayed the same while median output grew from 23,166 tokens with pstack to 55,542 with Yakimo. The value of enforcing a stage depends on what it needs to guarantee.

## Six practical steps

1. Hold the model, skill version and initial task state constant.
2. Check logs for the intended cause of failure.
3. Timestamp the first production edit and failing test.
4. Record post-fix revert checks separately.
5. Score the fix independently of whether the new tests catch other faults.
6. Compare actual delegation, elapsed time and output tokens before requiring delegation.

## Sources and scope

Added 2026-12-30 JST. Checked the [replication protocol](https://github.com/laiso/blog-pstack/blob/main/SKILL.md) and [versioned bug-fix playbook](https://github.com/cursor/plugins/blob/0e62c9820c8b4a4b755e5fd3d7942635298fdd4d/pstack/skills/poteto-mode/playbooks/bug-fix.md). The test-first instruction applies when local testing is inexpensive. Results are author-reported and have not been independently reproduced here.

[Topic index](README.md)
