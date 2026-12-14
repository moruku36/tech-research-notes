**English** | [日本語](2026-openai-skydive.ja.md)

# OpenAI Skydive: action latency, task time, and user control

## Overview

- **Launch scope.** Skydive is a ChatGPT desktop feature that uses a live desktop feed and accepts typed or voice instructions while it operates apps. OpenAI announced a macOS rollout for Pro outside the EEA, UK and Switzerland, and for Business Premium globally. Windows was announced as future availability without a date. [OpenAI launch](https://openai.com/index/meet-skydive/)
- **Two speed measures.** OpenAI reports 17× faster visual response on Default and 26× on Fastest for the see-and-click test, relative to the same GPT-6.1 Terra model on the previous ChatGPT computer-use Fast tier. In its OSWorld 2.1 comparison, task time went from about 11 minutes to 2 with similar accuracy. App and page load times still constrain results. [OpenAI launch](https://openai.com/index/meet-skydive/)
- **Stopping and data.** The Help Center says that moving the mouse or typing can pause the agent, with some actions able to continue. Use Stop or the documented double-Esc shortcut to end the task. OpenAI says it does not retain raw screen images, video or audio, and may retain prompt transcripts, screen summaries and action records when a safety check flags a concern. [Help Center](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) · [OpenAI launch](https://openai.com/index/meet-skydive/)

## Six practical points

- Check the OS, plan and region before relying on rollout access.
- Measure whole-task time, success and manual correction on representative tasks.
- Start with reversible edits on a copy and inspect the resulting artifact.
- Use the explicit Stop control when a task must end and verify the resulting app state.
- Monitor shared ChatGPT Work and Codex usage, including time spent listening.
- Confirm that the visible screen and any text records permitted by the policy fit the data you are handling.

## Sources and verification scope

- OpenAI, [*Meet Skydive*](https://openai.com/index/meet-skydive/), 2026-12-14. Read the public announcement and checked the [Help Center](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) and the [Skydive system card appendix](https://deploymentsafety.openai.com/gpt-6-1-terra/introducing-skydive) on 2026-12-15 JST. The timing figures are OpenAI measurements for its tested configuration. Neither those measurements nor the safeguards were independently tested, and results for other apps and workflows remain unverified.

## Related notes

- [ChatGPT long-running work in Persistent and Goal modes](2026-chatgpt-long-running-work.md)
- [DeepSeek Flash’s December update and computer use](../llm-infrastructure/2026-deepseek-flash-1214.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
