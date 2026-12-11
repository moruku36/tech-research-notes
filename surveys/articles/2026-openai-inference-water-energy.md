**English** | [日本語](2026-openai-inference-water-energy.ja.md)

# OpenAI’s inference water and electricity estimates: typical query versus total load

## Overview

The December 9, 2026 OpenAI article summarizes a vendor study of ChatGPT and Codex inference in July 2026. It samples 0.1% of queries and combines hourly GPU data with facility records from three cloud providers covering more than a quarter of OpenAI's inference capacity. The per-query values are allocations based on measurements and models, not direct meter readings for each request.

## Six practical points

1. Match the unit of comparison. One query is a user interaction plus the inference calls needed to answer it, sometimes including multiple models and modalities, not necessarily one text API call.
2. Use the median for a typical query and a representative workload mean for totals. Costly jobs at the far end of the distribution can lift the mean above p90.
3. Keep onsite water consumption distinct from the water used to generate electricity. Separate medians can come from different requests and populations, so do not add the two headline medians.
4. Keep the US-only boundary for grid water and emissions. Region, hour, and assumptions such as the allocation of reservoir evaporation affect the grid-water estimate.
5. For a facility decision, get site-level usage, grid demand, cooling design, and watershed conditions. The sample does not quantify local impacts or company- or industry-wide totals.
6. Compare trends at the same workload mix and accounting boundary. Higher efficiency per query can coexist with higher aggregate use.

## Reported results

| Per query, July 2026 | Median | Mean | p90 |
| --- | ---: | ---: | ---: |
| Electricity, including allocated overhead (Wh) | 0.33 | 2.9 | 2.7 |
| Onsite water consumed (mL) | 0.002 | 0.97 | 1.0 |
| Water consumed to generate power, US sites (mL) | 0.91 | 11 | 11 |
| Location-based grid emissions, US sites (g CO₂e) | 0.15 | 1.5 | 1.5 |

Attributing no reservoir evaporation to hydropower lowers the US indirect-water median to 0.55 mL. The headline figures exclude API traffic, training, and embodied impacts from construction and hardware. An illustrative pretraining allocation is separate from the table.

## Sources and verification

[OpenAI article](https://openai.com/index/how-much-water-and-electricity-does-ai-use/), [Japanese edition](https://openai.com/ja-JP/index/how-much-water-and-electricity-does-ai-use/), and [18-page technical report](https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf). Checked methods, Table 1, and limitations on December 11, 2026 JST. The report describes external review of the method without access to the underlying data or code. No independent reproduction was performed.

Related: [OpenAI's infrastructure commitments](2026-openai-responsible-ai-infrastructure.md) address a different question from measured per-query use.

[Theme index](README.md)
