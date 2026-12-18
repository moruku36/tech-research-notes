**English** | [日本語](2026-openai-gpt-live-1-2.ja.md)

# GPT-Live-1.2 and the limits of full-duplex video

## Overview

OpenAI’s December 18 release adds live video input to GPT-Live-1.2. The model can process sampled camera or shared-screen frames and audio while speaking. OpenAI offers video in eligible ChatGPT mobile Voice sessions and through its Live API. The smaller GPT-Live-1.2 Quip serves Free and Go ChatGPT users with audio only. [OpenAI release](https://openai.com/index/introducing-gpt-live-1-2/) · [System card](https://deploymentsafety.openai.com/gpt-live-1-2)

## Six practical points

1. Check eligibility on the actual device and workspace. OpenAI lists Plus, Pro, Business, and Enterprise for mobile camera and screen sharing. Help Center says sharing controls are rolling out, Enterprise admins can disable them, and Enterprise workspaces with UAE inference residency stay on Live 1.1 audio at launch. [ChatGPT Voice help](https://help.openai.com/en/articles/20001274-chatgpt-voice)
2. The Live API uses `gpt-live-1.2` via `v1/live/sessions` with microphone and video on the same WebRTC connection. Video is input only. The voice frontend can send work to a backend model for reasoning or tool use. Test any delegated write action and confirm its outcome with the user. [API model reference](https://developers.openai.com/api/docs/models/gpt-live-1.2) · [System card](https://deploymentsafety.openai.com/gpt-live-1-2)
3. Estimate session costs by state. The API model page lists $0.05 per active audio minute, $0.07 per active minute with video, and $0.02 per standby minute, with separate charges for backend model and tool use. Measure the split of time across states on representative calls. [API model reference](https://developers.openai.com/api/docs/models/gpt-live-1.2)
4. Compare like-for-like benchmark settings. OpenAI reports a win or tie on four of five video benchmarks among the models it evaluated. Comparators were not reported for every task. For the ProactiveVideoQA WEB+EGO subset, the English and Japanese launch footnotes list 50.6% and 50.7% for GPT-Live-1.2, respectively. The reason for the discrepancy is unconfirmed. [English release](https://openai.com/index/introducing-gpt-live-1-2/) · [Japanese release](https://openai.com/ja-JP/index/introducing-gpt-live-1-2/)
5. Test fast motion, fine print, and skipped steps in any guided visual workflow. OpenAI cites these as failure cases and advises against relying on the system for continuous monitoring or emergency alerts. In product evaluation, log missed events and false confirmations separately. [Availability and limitations](https://openai.com/index/introducing-gpt-live-1-2/) · [System card](https://deploymentsafety.openai.com/gpt-live-1-2)
6. Check data controls before sharing a work screen. The Voice help page distinguishes clip retention from training choices for clips, transcripts, and other files. Check which rules cover the account and the data type before using this with internal documents. [ChatGPT Voice data controls](https://help.openai.com/en/articles/20001274-chatgpt-voice)

## Sources and verification scope

On December 19, 2026 JST, read the English and Japanese release pages, ChatGPT Voice help, the [Live API guide](https://developers.openai.com/api/docs/guides/live), the API model reference, and the system card’s description of the architecture and evaluation. Benchmark results are OpenAI’s report, with some comparator results sourced from other providers. The rollout, pricing on a live account, benchmark results, and performance on device were not independently tested.

## Related notes

- [OpenAI Skydive and control of desktop actions](2026-openai-skydive.md)
- [Claude Quick Write, voice tasks, and live translation](2026-claude-quick-write-voice.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
