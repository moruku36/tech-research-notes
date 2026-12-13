**English** | [日本語](2026-chatgpt-long-running-work.ja.md)

# ChatGPT long-running work in Persistent and Goal modes

## Overview

- The desktop guide describes Persistent mode as a way for Codex to keep iterating within a turn and resume unfinished work after feedback. It is off by default. In the documented flow, enable it in **Settings → General**, then choose GPT‑6.3 Astra and select **∞** in the model picker. Reasoning effort is fixed while the mode is active. On supported models, `/persistent` and `/goal` both select Persistent mode. Where Persistent mode is unavailable, the guide describes Goal mode via `/goal`, with a desktop progress row to pause, resume, edit, or clear the goal. [Desktop guide](https://learn.chatgpt.com/docs/long-running-work?surface=app) · [Astra release update](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra)
- In Persistent mode, a task can stay open while waiting for new input. The guide says the **Resting** state uses no model tokens between checks. Resuming to check or act uses tokens, and work in this mode can consume usage limits faster. The guide asks users to specify what to check, how to respond to changes, and when to stop. The same permission and approval boundaries apply. [Long-running work, desktop](https://learn.chatgpt.com/docs/long-running-work?surface=app)
- The guide documents Goal mode in the interactive Codex CLI and IDE extension, and hosted tasks through ChatGPT Work on the web. For recurring checks, the scheduled-tasks documentation describes timed runs with their own cadence. Provider support is version-specific. The CLI 0.177.3 release and its associated change list Astra on Bedrock and Vertex AI while hiding the unsupported Persistent reasoning option on those providers. [Guide by surface](https://learn.chatgpt.com/docs/long-running-work.md) · [Scheduled tasks](https://learn.chatgpt.com/docs/automations) · [Codex CLI 0.177.3](https://github.com/openai/codex/releases/tag/rust-v0.177.3) · [Provider change](https://github.com/openai/codex/pull/67276)

## Six practical points

- State the desired outcome and the checks that will establish completion.
- Set limits on elapsed time, retries, or usage for tasks that can keep iterating.
- For a waiting task, name the source to check, the condition to act on, and the condition to stop.
- Use a timed schedule when a recurring cadence is part of the requirement.
- Keep related feedback in the same chat and give parallel coding chats separate worktrees.
- Verify the settings for the intended client, model, and provider before relying on unattended progress.

## Sources and verification scope

- On 2026-12-14 JST, checked the [submitted desktop guide](https://learn.chatgpt.com/docs/long-running-work?surface=app), its [Markdown source with app, web, CLI, and IDE sections](https://learn.chatgpt.com/docs/long-running-work.md), the [GPT‑6.3 Astra release update](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra), and [Codex CLI 0.177.3 release notes](https://github.com/openai/codex/releases/tag/rust-v0.177.3) and linked change. These are product documentation and release records. Account-specific availability, Windows desktop behavior during sleep or disconnection, and actual check cadence or token consumption were not tested. The guide’s visual example is a demonstration and gives no general estimate of time or quality improvements.

## Related note

[Goals as First-Class Abstractions in Human-AI Collaboration](2026-goals-first-class-abstractions.md) discusses why shared goals should be explicit and revisable.
