**English** | [日本語](2026-claude-quick-write-voice.ja.md)

# Claude Quick Write, voice tasks, and live translation

## Overview

Anthropic’s December 17, 2026 release introduced two betas. Quick Write lets Claude Desktop insert dictated or drafted text at the cursor in supported apps. Live translation lets two speakers share a phone and hear each other’s speech translated. The release also reports support for 60 dictation languages and 50 voice-mode languages, including Japanese in both, with non-English support in beta. These figures describe language coverage. The announcement provides no measured accuracy or latency by language. [Release](https://claude.com/resources/articles/talk-instead-of-type) · [Mobile dictation](https://support.claude.com/en/articles/10065434-use-dictation-on-claude-mobile) · [Voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode)

## Six practical points

1. Check the device and plan for Quick Write. The beta covers Free, Pro, Max, and Ultra with Claude Desktop 19.28495.0 or later on Windows, macOS 14 or later, or Linux with X11. On Windows the default dictation key is Right Ctrl. Terminals and password fields are excluded, and a device with a Claude Desktop policy requires explicit permission via `quickWriteEnabled`. [Quick Write help](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop) · [Managed-device settings](https://support.claude.com/en/articles/12622667-enterprise-configuration-for-claude-desktop)
2. Review both the destination and the source text. Quick Write may insert short results directly, and can place dictated text on the clipboard if it has nowhere to type. Model-assisted requests can include selected or pasted text. With no selection Claude can ask to read window text. The Always choice extends to other windows of that app or pages on that site. Check the result before sending, especially names, numbers, and corrections spoken mid-sentence. [Quick Write help](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop)
3. Check storage by operation. Anthropic says Quick Write sends audio for processing and does not store it. A cleanup or drafting request can leave a text entry in the Quick Write list. The full request, including permitted window text or pasted content, can remain in a separate record for a limited period after list deletion. The help page gives no feature-specific duration for that record and says safety flags can extend retention. [Quick Write help](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop)
4. Use live translation for conversations where both speakers know how it works. The iPhone and Android beta is available on Pro, Max, and Ultra. It speaks and displays translations. Anthropic says it deletes the audio after transcription even when recording sharing is on, while the conversation remains in chat as text. Confirm important phrases with the other person. Regular voice and dictation on eligible mobile accounts have a separate opt-in for sharing recordings, which the help center says are kept for 30 days. [Live translation](https://support.claude.com/en/articles/19080023-use-live-translation) · [Recording-sharing policy](https://support.claude.com/en/articles/17644704-share-your-voice-recordings-with-anthropic)
5. Distinguish voice conversations from task execution. Regular voice mode is available on all plans on supported clients. Assigning documents, slides, or spreadsheets in voice mode is available on Pro, Max, Ultra, and Team. Review the finished artifact in the originating chat and account for the plan’s usage limits. [Voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode)
6. Review Claude Code actions through the session’s controls. The separate voice-call beta is documented for Pro, Max, Ultra, and Team in Claude Code on web and Desktop. The desktop guide directs users to answer permission prompts and plan approvals on screen. [Claude Code release](https://claude.com/changelog/voice-conversations-in-claude-code) · [Claude Code desktop guide](https://code.claude.com/docs/en/desktop#talk-to-claude-in-a-voice-call)

## Sources and verification scope

- On December 18, 2026 JST, read the full [submitted page](https://claude.com/ja/resources/articles/talk-instead-of-type) and [canonical release](https://claude.com/resources/articles/talk-instead-of-type). The submitted Japanese-site page served the same English article body. Checked the official product help, managed-device policy, and Claude Code release and desktop docs linked above.
- This is a documentation review. Windows input behavior, managed-device enforcement, recognition and translation accuracy, latency, and server-side retention were not tested.

## Related notes

- [OpenAI Skydive and user control over desktop interaction](2026-openai-skydive.md)
- [Anthropic EFS and the scope of API zero data retention](../security-governance/2026-anthropic-efs-customer-zdr.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
