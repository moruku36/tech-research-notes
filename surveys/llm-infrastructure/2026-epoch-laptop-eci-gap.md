**English** | [日本語](2026-epoch-laptop-eci-gap.ja.md)

# Laptop-sized open models trail by 11.2 months on average and 16.2 months at the end of 2026

## Overview

[Avery Yen at Epoch AI](https://epoch.ai/data-insights/laptop-open-models-eci-gap) compares record setters across all models with record-setting open-weight models below 40 billion parameters, using the December 21, 2026 refit of the Epoch Capabilities Index (ECI). The size cutoff approximates what fits on a 48 GB MacBook Pro. Actual memory requirements depend on the setup.

### How the gap changed

For each day since January 2024, Epoch estimates how much later the smaller models’ trend reaches the overall trend’s score for that day. The mean lag was 11.2 months (90% confidence interval 9.8–12.2). The overall trend rose by 17.2 points per year and the smaller models gained 13.5. This widened the estimated lag from 6.3 months in January 2024 to 16.2 in December 2026. Recent estimates extrapolate beyond the observation period.

I fitted separate least-squares lines to release dates and ECI scores from the 24 overall and 12 smaller record setters in the published tables. The slopes were 17.24 and 13.50 points per year. Averaging daily horizontal distances from January 1, 2024 through December 21, 2026 gives about 11.2 months.

### Individual benchmarks and the laptop trial

The December 21 benchmark snapshot counts time since the last day a historical leader matched or beaten by the best small model held the lead. Terminal-Bench 4.1 lagged by 6.4 months and SimpleQA Verified by 28.5 months for offline factual recall. Missing scores make the FrontierCode 2.0 and CritPt v2 estimates lower bounds of 5.0 and 6.7 months respectively.

Epoch used OhMyPi on a 48 GB M5 Pro MacBook Pro. Muse Glimmer 1.5, Inkling 2 Mini and Qwen4 35B-A3B each supported at least a 256,000-token context window and finished the coding portion of one task within an hour. The Qwen4 speed test used a third-party QAT build distinct from [Cale’s 3B prototype](2026-cale-3b-core.md). This task alone cannot establish performance across the ECI.

## Six practical steps

1. Record the evaluation date and ECI refit date.
2. Separate the historical average from the latest estimated lag.
3. Score code changes and offline factual recall separately.
4. Repeat the same factual questions with search enabled.
5. Hold the weight revision, inference engine and context length fixed.
6. Record generation speed and time until tests pass.

## Sources and scope

Added 2026-12-28 JST. Reviewed the December 22, 2026 article, model tables, methodology and laptop measurements. I recalculated the trends and mean lag from published values. I did not re-estimate confidence intervals or repeat the hardware trial.

[Topic index](README.md)
