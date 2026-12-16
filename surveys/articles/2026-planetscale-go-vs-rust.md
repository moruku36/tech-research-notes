**English** | [日本語](2026-planetscale-go-vs-rust.ja.md)

# PlanetScale’s Go and Rust comparison and what the benchmarks measure

## Overview

Ahmed Darwich’s December 16, 2026 PlanetScale article explains how Go’s garbage collector and goroutine scheduler differ from Rust’s ownership-based memory management and choice of async executor. It uses Laravel Cloud’s framework benchmark and migrations at Discord and Anthropic to illustrate the trade-offs. Those measurements cover particular implementations, workload shapes, and toolchain versions. [PlanetScale article](https://planetscale.com/blog/go-vs-rust)

## Six practical points

1. Match the offered load when comparing services. Laravel Cloud reports peak successful throughput of 1,294 RPS for Laravel Go and 1,774 for Laravel Rust. Each result comes from its own best 10-second window without recorded HTTP failures in a 20-minute, read-only MySQL ramp on a single 1-vCPU, 4-GiB app instance. The repository documents different connection pool limits. Compare steady-load p99, errors, and memory with matched query behavior and pool budgets. [Laravel benchmark](https://laravel.com/blog/laravel-rust-benchmark) · [Benchmark setup at the reviewed revision](https://github.com/laravel/laravel-framework-benchmarking-2026/blob/820bd6cde24f4b7cd7d0956874f724309ea0cb3e/README.md)
2. Measure cold builds and incremental builds separately. Laravel reports medians of 1 min 4 sec for Go and 3 min 1 sec for Rust over 100 cold builds per framework on Laravel Cloud in Canada Central. The timer covers the build phase. In Rust, cargo check can shorten the feedback loop by skipping final code generation. Keep a full build in deployment verification. [Laravel benchmark](https://laravel.com/blog/laravel-rust-benchmark) · [Cargo documentation](https://doc.rust-lang.org/cargo/commands/cargo-check.html)
3. Test memory and tail latency on the Go version you will deploy. The Discord graphs show its cache-heavy Read States service on Go 1.9.2. Green Tea became the default collector in Go 1.26. The GC guide describes GOGC as setting a heap target that includes GC roots, and GOMEMLIMIT as a soft limit on memory managed by the Go runtime. Measure process memory and p99 alongside GC CPU and allocation rate. [Discord case](https://discord.com/blog/why-discord-is-switching-from-go-to-rust) · [Go 1.26 notes](https://go.dev/doc/go1.26) · [Go GC guide](https://go.dev/doc/gc-guide)
4. Compare the concurrency models used in deployment. Go schedules goroutines onto OS threads. Rust async tasks can run on an executor such as Tokio. Safe Rust rules out data races, while deadlocks and higher-level ordering bugs remain possible. Go’s race detector covers executed paths, so exercise realistic concurrent workloads. [Go FAQ](https://go.dev/doc/faq) · [Tokio task guide](https://tokio.rs/tokio/tutorial/spawning) · [Rustonomicon](https://doc.rust-lang.org/nomicon/races.html) · [Go race detector](https://go.dev/doc/articles/race_detector)
5. Measure the whole request path when planning a migration. Anthropic reports about 70% less CPU per request and over 80% less memory per request after its Python-to-Rust Messages API migration. Its earlier parser-only change reduced API CPU by about 8–10% and introduced repeated language-boundary crossings for each token. Check behavior against the existing system and profile each boundary. [Anthropic migration report](https://www.anthropic.com/research/migrating-api-to-rust)
6. Evaluate in-process extensions on the intended host. pgrx provides a Rust framework for PostgreSQL extensions. PlanetScale’s public Lead extension is for checking TIN-compatible SQL in development and CI, and its repository explicitly limits its use to non-production environments. Measure the actual extension and host lifecycle separately from the web service. [pgrx](https://github.com/pgcentralfoundation/pgrx) · [Lead](https://github.com/planetscale/lead)

## Sources and verification scope

- On December 17, 2026 JST, read [PlanetScale’s article](https://planetscale.com/blog/go-vs-rust), checked [Laravel’s published measurements and methodology](https://laravel.com/blog/laravel-rust-benchmark) against the [benchmark repository](https://github.com/laravel/laravel-framework-benchmarking-2026/blob/820bd6cde24f4b7cd7d0956874f724309ea0cb3e/README.md), and checked the migration accounts and language documentation cited above.
- Benchmark runs, production migration measurements, and PostgreSQL extension performance were not independently reproduced. The published numbers do not isolate the effect of the programming language from the framework, settings, or changes to the request path.

Related reading covers [where Rust’s trait solver spends compile time](2026-rustc-next-trait-solver-optimization.md) and [Spinel’s use of CRuby as a reference implementation](../coding-agents/2026-spinel-extreme-vibe-coding.md).

[Theme index](README.md)
