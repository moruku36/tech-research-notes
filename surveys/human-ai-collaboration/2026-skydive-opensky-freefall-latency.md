**English** | [日本語](2026-skydive-opensky-freefall-latency.ja.md)

# Where Skydive, OpenSky, and Freefall reduce desktop action latency

## Overview

Gen Tamura compares OpenAI’s account of Skydive with the published code for OpenSky and Freefall. When opening a menu and selecting an item, an agent can start capturing the screen or planning the next step early while still waiting for confirmation before acting. The article contains no controlled timing comparison across the three products. [Zenn article](https://zenn.dev/satto_workspace/articles/99e355464ca33d)

## Six practical points

1. Identify what the 26× result measures. OpenAI tested how quickly the system clicked in response to new visual information. With GPT-6.1 Terra on both sides, Skydive Default was 17× and Fastest 26× as fast as the previous ChatGPT computer-use Fast setting. Entire OSWorld 2.1 tasks took about two minutes versus eleven at similar accuracy, including waits for applications. [Announcement](https://openai.com/index/meet-skydive/)
2. Avoid attributing the gain to streaming alone. Skydive receives screen video during actions, eliminating repeated requests for screenshots. OpenAI also updated inference and desktop integration and accelerated synchronous safeguards that can intervene before execution. Individual contributions remain unknown. [Technical overview](https://openai.com/index/meet-skydive/) · [System card](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)
3. Track image freshness and uploads separately. OpenSky’s OpenAI Realtime path sends the opening frame during speech. When speech is committed, it can send a distinct preview captured less than 500 ms earlier, measured from capture start. A three-frame test expects frames one and three. After click approval the agent checks the target area again. [Implementation](https://github.com/saadkamal/opensky/blob/8e02d71570c2984d508da64df018b8362bdc672f/app/realtime.js#L218-L249) · [Test](https://github.com/saadkamal/opensky/blob/8e02d71570c2984d508da64df018b8362bdc672f/test/core.test.js#L242-L257) · [Target check](https://github.com/saadkamal/opensky/blob/8e02d71570c2984d508da64df018b8362bdc672f/app/controls/guard.js#L149-L171)
4. Separate speculative planning from permission to act. When eligible for an early completion check, Freefall starts the next plan in parallel and holds commands pending the verdict. The default threshold is 0.8. Tests expect one click in total when a simulated 0.9 cancels the next plan and two when 0.6 releases it. [Planning and cancellation](https://github.com/walidboulanouar/freefall/blob/b015caacb838178b6cb7855e0b2e413e052725a5/src/freefall/brain/loop.py#L1784-L1824) · [Dispatch wait](https://github.com/walidboulanouar/freefall/blob/b015caacb838178b6cb7855e0b2e413e052725a5/src/freefall/brain/loop.py#L1319-L1327) · [Tests](https://github.com/walidboulanouar/freefall/blob/b015caacb838178b6cb7855e0b2e413e052725a5/tests/test_brain.py#L186-L209)
5. Align timing boundaries. OpenSky’s eight Gemini Live trials took 913–1,577 ms from the end of synthetic speech to handing the first action to a simulated desktop. Actual clicks and rendering were excluded. Freefall’s offline benchmark uses no live model or network. These figures cannot rank the systems against Skydive. [OpenSky timings](https://github.com/saadkamal/opensky/blob/8e02d71570c2984d508da64df018b8362bdc672f/docs/latency.md#raw-timings) · [Freefall methodology](https://github.com/walidboulanouar/freefall/blob/b015caacb838178b6cb7855e0b2e413e052725a5/BENCHMARKS.md#L1-L24)
6. Tamura proposes matching recordings to logs across four intervals covering app rendering, capture until upload begins, network plus inference, and checks through execution. Track human approval time separately. Skydive can slow actions independently of model speed. Moving the mouse may only pause control temporarily. Use Stop to end the task. [Measurement proposal](https://zenn.dev/satto_workspace/articles/99e355464ca33d) · [Help Center](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows)

## Sources and verification scope

- On December 20, 2026 JST, we checked the December 19 article, OpenAI’s announcement, help and system card, and the relevant source, tests and measurement notes at OpenSky `8e02d71` and Freefall `b015caa` cited by Tamura. We recomputed the first-action range from OpenSky’s table.
- The author’s own demo impressions are qualitative. We did not run the open-source tests or compare live systems. Whether Skydive uses the same internal mechanisms remains unknown.

See also [Skydive’s launch and Windows availability](2026-openai-skydive.md).

[Theme index](README.md)
