**English** | [日本語](2026-anthropic-economic-index-december-monthly.ja.md)

# Anthropic Economic Index: the new monthly baseline

## Overview

- The December 15 release starts monthly publication, planned for roughly 45 days after the observation month ends. The public data card identifies the first series as release-2026-10 v1.0. Chat history starts in April 2024, and first-party API and Claude Code history starts in April 2026. This release ends in October 2026.
- Anthropic now takes a fixed number of conversations per product and hour, uses Sonnet 4.6 across the series, and applies revised transcript coverage, occupational classifications, filters, and geography assignment. Earlier reports used shorter sampling windows and changing classifiers. The publisher recommends comparisons within the new series.
- In Chat and Cowork, by October 2026, 10.5% of occupations had at least a quarter of their tasks observed cumulatively since April 2024. The estimate using October alone was 7.7%. The April 2024 value was 4.6% with either method because it was the first month.

## Six practical points

- Record the release and version with every extract so later revisions can be traced.
- Use a single version of the backfilled series for month-to-month analysis.
- Keep product, geography, time window, and task taxonomy in the analysis keys.
- Use cumulative and monthly occupation coverage for their respective questions.
- Check the dataset’s documentation before combining metrics with different denominators.
- Measure labor outcomes separately when a decision depends on task completion, quality, or employment.

## What remains unverified

- The classifications describe sampled Claude activity. They do not quantify all workers using AI or the fraction of an occupation’s work already automated. The raw conversations and classification results were not independently audited here.
- The provider may revise earlier months. Compare underlying data versions before attributing a change to behavior.

## Sources and verification scope

- On December 16, 2026 JST, checked the release, data card and release listing. The June Cadences report remains a related, earlier publication. [December release](https://www.anthropic.com/research/economic-index-data-release-december-2026) · [Data card](https://huggingface.co/datasets/Anthropic/EconomicIndex) · [Public v1.0 files](https://huggingface.co/datasets/Anthropic/EconomicIndex/tree/main/v1.0)

## Related notes

- [June 2026 Cadences report](../articles/d2026-anthropic-economic-index-cadences.md)
- [OpenAI’s enterprise AI usage data](2026-openai-enterprise-ai-2027.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
