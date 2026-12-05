**English** | [日本語](2026-alloydb-scann-automatic-vector-compression.ja.md)

# Automatic vector compression in AlloyDB ScaNN indexes

## Overview

- AlloyDB ScaNN indexes use compressed embeddings. The table retains the original vectors, which can be used to rerank retrieved candidates.
- By default, index creation evaluates principal component analysis (PCA) and skips it if no reduced dimension retains high recall. SQ8 is the default quantizer.
- Google’s worked example reduces a 1,536-dimensional float32 vector to 256 dimensions and applies SQ8, taking the vector representation from 6,144 to 256 bytes, a factor of 24.

## Six practical points

- Record vector dimension and type, then measure table storage, index size, and build memory separately.
- Compare recall against the exact top-k from an exhaustive search over the same data.
- Compare PCA settings and SQ8 against FLAT, including queries that apply filters.
- Vary the number of partitions searched and candidates reranked. Record recall and p95 latency.
- Measure build time and peak memory while representative updates and queries run.
- Use recall, latency, and operating cost on the target data to decide whether to switch.

## Source and review scope

- Yunchao Hou and Bin Song, Google Cloud Blog, 2026-12-03. Reviewed the article, configuration reference, and index creation guide on 2026-12-06 JST. No independent benchmark was run.
- [Google Cloud engineering article](https://cloud.google.com/blog/products/databases/alloydb-scann-index-automatic-vector-compression)
- [ScaNN index reference](https://docs.cloud.google.com/alloydb/docs/reference/ai/scann-index-reference)
- [ScaNN index creation guide](https://docs.cloud.google.com/alloydb/docs/ai/create-scann-index)

## Reading the results

The 24-fold ratio covers vector payload bytes. PCA’s dimensionality reduction depends on the dataset. Measure index structure, raw-vector table storage, and build-time working memory separately. Google reports a four-level index over 10 billion vectors at 95% recall with p95 latency of at most 51 ms. The configuration reference documents a small expected recall loss with SQ8.

## Related notes

[Calling local models from SQL with AlloyDB Omni](2026-google-alloydb-omni-local-models.md)
