**English** | [日本語](2026-marlin-observability.ja.md)

# How Sakana Marlin distinguishes zero stuck jobs from a stopped detector

## Overview

[Seiya Kokushi’s talk](https://speakerdeck.com/ronnnnn/datadog-summit-tokyo-2026) describes [Sakana Marlin](https://sakana.ai/marlin/) research jobs lasting roughly 1.6–9.6 hours and making hundreds of LLM calls. Production uses one root span for the job and a separate short trace for each call. Metrics and logs identify phases such as research and chart creation.

### Monitor both the worker and the detector

A healthy search once went 59 minutes without advancing its cursor. A separate job distinguishes a 30-minute gap in heartbeats normally emitted every five minutes, three hours without cursor progress and a 12-hour total runtime limit. These thresholds reflect Marlin’s workload.

For about six weeks the detector failed on every scan while the display suggested no problems. The fix was to have the detector report a count after a completed scan, including zero. A missing count warrants checking the detector and delivery path. Filling gaps with zero on a dashboard cannot establish that a scan finished.

### Detect failure and cost changes without storing content

Production telemetry allows selected fields such as identifiers, token counts, costs, durations and finish reasons. In one case a stream broke after HTTP 200 and the SDK supplied a normal finish reason despite zero output tokens. The team began recording the provider’s actual finish reason and retrying when it was missing.

Across two development runs, a routing change reduced the cached share of chart-generation input from 88% to zero. Cost per input token rose about 3.7 times without an error. This comparison covers one development phase, not the overall production migration.

### Alerts and rollback

The team distinguishes recovered calls from jobs that exhaust all routes. Gateway routing normally stays fixed for the job. An automated switch can restore the direct path on the next call even for a running job.

## Six practical steps

1. Record heartbeat, last progress and total runtime separately.
2. Test a completed scan with zero matches and a failed scan.
3. Track missing phase tags across thread boundaries.
4. Inspect outgoing payloads for content and tool arguments even on exceptions.
5. Cross-check provider finish reasons, output counts and cost per token by phase.
6. Distinguish automatic recovery from incidents requiring immediate action.

## Sources and scope

Added 2027-01-02 JST. Reviewed slides 5, 8–19 and 23–32 from [Datadog Summit Tokyo](https://events.datadoghq.com/ja/summits/datadog-summit-tokyo/) on December 16, 2026. Measurements come from the speaker. Operational logs and monitor configurations were not independently verified.

[Topic index](README.md)
