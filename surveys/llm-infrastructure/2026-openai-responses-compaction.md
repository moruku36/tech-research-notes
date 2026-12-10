**English** | [日本語](2026-openai-responses-compaction.ja.md)

# OpenAI Responses API compaction: what carries forward

## Overview

Compaction shortens the context carried into later Responses API calls. It creates an encrypted item intended to preserve useful prior state and reasoning, not a human-readable summary or a complete transcript. The official guide describes three paths. Their rules for replaying settings and tools are not interchangeable.

## Six practical points

1. **Threshold-triggered.** Set `context_management` with `compact_threshold` on `/responses`. The trigger uses rendered token count. A separate compact request is not needed.
2. **Replay state in order.** When chaining input arrays, replay the returned items in order, including the new `configuration_update` after the compaction item if present. The guide permits pruning older items in this automatic, stateless flow. With `previous_response_id`, pass the new user message rather than manually pruning history.
3. **Know which automatic state survives.** The fresh settings item keeps the latest explicit `reasoning.effort` and `text.format` separately. Automatic compaction preserves developer `additional_tools` declarations. Tools supplied only in the request-level `tools` array still need to be provided when used.
4. **Explicit trigger.** A final `compaction_trigger` input on `/responses` compacts immediately. Earlier configuration updates can affect the summary, but no fresh settings item is emitted. Restore the latest settings and needed tools on continuation.
5. **Standalone endpoint.** Pass the entire returned window from `/responses/compact` into the next call before new input. Do not trim it to just the encrypted item. The endpoint rejects histories with `configuration_update` items, even when inherited through a response ID. Extract those updates first and reapply the latest values and required tools after compaction.
6. **Keep authoritative state separately.** Store approvals, pending actions, and exact text your application must quote outside the compressed context. Test continuity across repeated compaction. Measure task success, latency, and total token usage against the same workflow without compaction.

## What the guide does and does not establish

The standalone result can include retained input or output items as well as encrypted state. The API reference illustrates a user message returned unchanged next to the encrypted item. That example is not a general guarantee that every earlier detail will survive verbatim across all three paths. The guide describes standalone compaction as stateless and compatible with Zero Data Retention (ZDR), and qualifies ZDR compatibility for automatic compaction with `store=false`. These statements are about the documented API paths, not an assertion that an account has ZDR or that app-side logs are deleted.

## Sources and verification scope

- [OpenAI Compaction guide](https://developers.openai.com/api/docs/guides/compaction) and its [Japanese translation](https://developers.openai.com/ja-JP/api/docs/guides/compaction).
- [OpenAI API reference for the compact endpoint](https://developers.openai.com/api/reference/resources/responses/methods/compact).
- Read the guide and reference on December 11, 2026 JST. No authenticated calls, SDK compatibility tests, retention verification, or savings measurements were performed.

Related: [Hatchery’s event-log search baseline](2026-hatchery-agent-memory-event-logs.md) covers a separate approach to retrieving original records.

[Theme index](README.md)
