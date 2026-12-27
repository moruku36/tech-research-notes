**English** | [日本語](2026-anthropic-always-on-agents.ja.md)

# How an always-on agent can keep working while it waits for approval

## Overview

In [William Hu’s guide](https://claude.com/ja/resources/articles/building-always-on-agents), continuous availability comes from short runs separated by idle periods. An event triggers work, the agent saves the outcome and then it sleeps. A session holds the message and tool history across runs.

### While a decision is pending

Suppose sending a research summary outside the company requires approval. The agent defers the send, saves the session partway through the call and ends the run. The worker can handle another request. The user’s reply arrives as a new event and a later run resumes the saved session.

Five components support this cycle.

- An **event inbox** persists ready events and their status. Use source IDs to deduplicate events and keep one active worker per inbox.
- **Timers** hold one-off follow-ups and recurring schedules separately. In a custom implementation, the scheduler puts due events into the inbox.
- **Memory** separates standing instructions, preferences, prior reports and task progress. Store a pointer for information such as an issue’s current status that can be retrieved again.
- **Permissions** determine whether each tool call proceeds, stops or waits for input.
- An **outbox** helps pace notifications or recover from delivery failures. A run can also finish without sending anything.

### What Claude Managed Agents handles

In the article’s design, [scheduled deployments](https://platform.claude.com/docs/ja/managed-agents/scheduled-deployments) start sessions directly, bypassing the inbox. The application still handles one-off follow-ups, the inbox and any optional outbox. [Memory stores](https://platform.claude.com/docs/ja/managed-agents/memory) default to read-write access. One option is to mount standing instructions read-only and keep writable progress separate.

A practical connection to [MemoraX W1](2026-memorax-w1-memory-writers.md) is to remember what the user has already heard and fetch current status from the source on resume.

## Six practical steps

1. Replay a source event and check for duplicate work.
2. Interrupt a worker and recover unfinished requests.
3. Test a follow-up that coincides with a scheduled run.
4. Verify that other work proceeds during approval waits.
5. Match the reply to the pending action and recheck its recipient and content.
6. Simulate failure just after delivery and check for duplicate notifications on retry.

## Sources and scope

Added 2026-12-27 JST. Reviewed Anthropic’s November 13, 2026 article and the scheduling and memory guides. External delivery is an illustrative example. Recovery and duplicate delivery handling were not tested in a live deployment.

[Topic index](README.md)
