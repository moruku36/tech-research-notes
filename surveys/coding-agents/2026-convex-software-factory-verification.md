**English** | [日本語](2026-convex-software-factory-verification.ja.md)

# Wayne Sutton’s software factory explainer using Convex

## Overview

- Wayne Sutton’s seven-slide explainer follows a ticket or recurring trigger through a queue, implementation, diff and test verification, and a merge report. Failed checks send work back to the worker.
- It proposes bounded parallelism, per-task agent threads, a shared record of briefs, diffs and checks, and human approval for high-impact decisions.
- The last slide maps the design to Convex tools. This is an illustrated proposal, not evidence of an operational factory or a turnkey deployment.

## Six practical points

- Start with one reversible task type. Put an owner, scope, and acceptance criteria in each work item.
- Give workers separate working contexts and explicit write scopes. Cap concurrency and decide what happens when diffs overlap.
- Link the diff and verification evidence to the task and exact commit. Enforce required checks at the merge boundary.
- Return actionable failures to the worker, limit attempts, and make external side effects safe to retry.
- Route higher-impact decisions to a human. Use mock-backed function tests for fast feedback and test real integrations separately.
- Budget by work item as well as by worker. Check cost per accepted change, failures, and reviewer time before expanding the queue.

## What the components cover

| Part of the loop | Documented building block and boundary |
| --- | --- |
| Trigger and execution | Cron Jobs schedules recurring functions. Workpool limits concurrent execution within a pool and supports configured action retries. Workflow persists multistep progress. These capabilities do not resolve conflicts between diffs or make external effects safe to repeat. |
| Worker and verification | Agent provides persistent threads and tools. A thread is not repository isolation. The `convex-test` library uses a mock backend to test Convex function logic, so passing those tests does not replace merge rules or application integration tests. |
| Model spend | AI Budget can admit metered calls against user, action, or custom-tag budgets. A per-agent limit requires calls to be metered and attributed. The README notes that actual costs may differ from reservation estimates, so the cap shown in the deck is not an unconditional spending guarantee. |

The transferable point is to prevent bad changes with code structure and enforceable checks where possible. Use instructions for judgments that checks cannot make. Compare a narrow pilot queue against the current process before treating more merged changes as better delivery.

## Sources and review scope

- On 2026-12-08 JST, fetched the public page and read the text and diagram labels for all seven slides in its delivered JavaScript. The deck credits Wayne Sutton. Its Combined, Anatomy, and Inkworks views share slide content and vary the artwork. The page did not establish a publication date.
- Checked the Convex documentation and component READMEs for the capabilities above. Did not run a factory, test the controls, or verify operational cost, throughput, or merge quality.
- [Original slide deck, Combined view](https://healthy-dog-714.convex.site/combined)
- [Cron Jobs](https://docs.convex.dev/scheduling/cron-jobs) · [Workpool](https://github.com/get-convex/workpool) · [Workflow](https://github.com/get-convex/workflow)
- [Convex Agent](https://docs.convex.dev/agents/overview) · [convex-test](https://docs.convex.dev/testing/convex-test) · [AI Budget](https://github.com/convex/ai-budget)

## Related note

[Anthropic’s playbook for taking agents into production](2026-anthropic-fde-agent-production-playbook.md) covers acceptance criteria and staged rollout for a single agent workflow.
