**English** | [日本語](2026-kubernetes-meetup-tokyo-75.ja.md)

# Kubernetes Meetup Tokyo #75 at 37:11 and related KubeCon NA sources

## Overview

The [requested position at 37:11](https://www.youtube.com/watch?v=KaDIpfAIeWE&t=2231s) corresponds to approximately 19:30:03 JST if counted from the recorded stream start at 18:52:52 JST on December 21, 2026. The [organizer’s listing](https://k8sjp.connpass.com/event/415137/) describes a KubeCon + CloudNativeCon North America 2026 recap. The schedule available for review left the 19:15–19:35 speaker and topic open. The remarks at that point remain unverified.

### Independent context

[CNCF’s schedule announcement](https://www.cncf.io/announcements/2026/08/10/cncf-reveals-kubecon-cloudnativecon-north-america-2026-schedule-adds-new-ai-inference-agentic-track/) introduced a track covering inference, agents, GPU scheduling, model serving and observability. The [conference announcement](https://www.cncf.io/announcements/2026/11/10/cncf-hits-major-milestones-with-global-community-growth-record-industry-investment-and-a-new-generation-of-projects-to-build-ai-systems-in-production/) covered in the [earlier OpenShell note](../security-governance/2026-nvidia-openshell-infrastructure.md) also mentions Agent Substrate.

A newly reviewed [technical article by Abdel Sghiouar](https://www.cncf.io/blog/2026/12/21/beyond-one-pod-per-agent-inside-agent-substrate-on-kubernetes/) explains how Agent Substrate manages worker pools in Kubernetes and stores frequently changing runtime state in PostgreSQL. Creating an actor registers a suspended record. An incoming request triggers snapshot restoration on an available worker.

## Six practical points

1. When revisiting the recording, match the slide at 37:11 with the preceding speaker introduction.
2. Separate registered sessions from concurrent runs and measure memory reserved by idle Pods.
3. Count worker pool changes and session transitions separately to measure writes to each store.
4. Measure actor registration time separately from first-request latency.
5. Compare restore latency with a node-local snapshot and one fetched from remote storage.
6. Measure queue time and timeouts when no worker is free to size spare capacity.

## Sources and verification scope

- Added on 2026-12-22 JST. Verified the YouTube title, channel, start time and organizer link. The time conversion is approximate. Video, audio and captions at the requested point were unavailable for review.
- Points 2–6 are operational questions derived from the linked background sources. Their presence in the talk is unconfirmed. No cluster measurements were performed.

[Theme index](README.md)
