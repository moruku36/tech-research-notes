**English** | [日本語](2026-anthropic-rust-sdk-beta.ja.md)

# Anthropic’s Rust SDK public beta and deployment checks

## Overview

Anthropic published its first-party Claude API client for Rust as `anthropic` 0.1.0 on December 16, 2026. The public beta offers asynchronous, typed requests and responses, streaming, structured outputs, retries and pagination. It also exposes separate clients for supported cloud routes. Minor releases before 1.0 may change the API. [Launch announcement](https://claude.com/changelog/rust-sdk-for-claude-api) · [v0.1.0 release](https://github.com/anthropics/anthropic-sdk-rust/releases/tag/v0.1.0) · [Published crate](https://crates.io/crates/anthropic/0.1.0)

## Six practical points

1. Check the crate version and the build target. Anthropic took over the `anthropic` crate name at 0.1.0, with an API that differs from the archived community 0.0.x releases. Version 0.1.0 declares Rust 1.94.1 as its minimum. The default HTTP client uses Tokio and the default TLS setup requires a C compiler. Keep the application lockfile and test upgrades with its selected features. [Tagged README](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/README.md) · [Cargo manifest](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/Cargo.toml)
2. Test decoding and application rules separately. With the `schemars` feature, `messages().parse()` derives a JSON schema from a Rust type and makes the parsed result available through `parsed_output`. A successfully decoded value still needs any business-level validation the application requires. Exercise parse failures in addition to the happy path. [Structured-output example](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/examples/structured_outputs.rs)
3. Treat streaming output as partial until completion. `create_stream().accumulate()` exposes incremental events and builds a message that `final_message()` returns on success. The tagged tests cover truncated bodies, event errors and read timeouts. Check how the caller handles text already displayed when a stream fails. [Streaming example](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/examples/messages_stream.rs) · [Stream tests](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/tests/messages/stream.rs)
4. Account for retries in the application’s time budget. The docs specify up to two automatic retries by default for eligible failures, including rate limits and certain server errors. Batch creation has a narrower retry policy. Set an application-level deadline and use the SDK’s `test-util` mock to check retry counts and failure behavior without live traffic. [Retry documentation](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust#retries) · [Mock transport](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/src/transport/mock.rs)
5. Validate the exact cloud route you deploy. The `bedrock` feature exposes both `bedrock` for InvokeModel and `bedrock_mantle` for the Bedrock Messages API. Claude Platform on AWS uses a separate `aws` feature, and the Google-managed and Anthropic-managed Google Cloud routes use `vertex` and `google-cloud` respectively. With Bedrock InvokeModel, a guardrail can intervene with HTTP 200, so check the returned guardrail outcome before treating it as an ordinary model reply. [Platform integration docs](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust#platform-integrations) · [InvokeModel adapter](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/src/platforms/bedrock/mod.rs) · [AWS API reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html)
6. Review what tracing exports. `opentelemetry-0_33` emits spans through the application’s tracer provider. The default content mode records metadata, which can include identifiers, URLs and tool descriptions. Explicitly enabling content capture adds request and response content. Verify the attributes and retention in the intended collector. [Tagged telemetry options](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/src/telemetry/options.rs)

## Sources and verification scope

- On December 17, 2026 JST, checked the announcement, published crate metadata, documentation, and the GitHub release. Reviewed the v0.1.0 manifest, examples, selected adapters, transport code, telemetry settings and test source. [Repository](https://github.com/anthropics/anthropic-sdk-rust) · [Official SDK docs](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust)
- The SDK and its tests were not run locally. Live API calls, provider parity, feature availability by region and model, and deployment performance remain unverified here.

Related notes cover [Claude deployment routes on AWS](2026-anthropic-claude-aws-deployment-options.md) and [Anthropic workload authorization](../security-governance/2026-anthropic-workload-authorization-grant.md).

[Theme index](README.md)
