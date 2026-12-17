**日本語** | [English](2026-anthropic-rust-sdk-beta.md)

# Anthropic公式Rust SDKの公開ベータと導入時の確認点

## 概要

Anthropicは2026年12月16日に、Claude API向けの公式Rustクライアントを `anthropic` 0.1.0として公開した。非同期で型付きのリクエスト・レスポンス、ストリーミング、構造化出力、再試行、ページネーションに対応し、クラウドの接続先ごとにクライアントが用意されている。公開ベータで、1.0より前はマイナー更新でAPIに破壊的変更が入る場合がある。[公開告知](https://claude.com/changelog/rust-sdk-for-claude-api)・[v0.1.0リリース](https://github.com/anthropics/anthropic-sdk-rust/releases/tag/v0.1.0)・[公開crate](https://crates.io/crates/anthropic/0.1.0)

## 実務向け6行

1. crateの版とビルド環境を確認する。0.1.0から `anthropic` の名前をAnthropicが引き継ぎ、アーカイブされたコミュニティ版の0.0.xとはAPIが異なる。0.1.0が宣言する最低バージョンはRust 1.94.1。既定のHTTPクライアントはTokioを使い、既定のTLS構成ではCコンパイラが必要。アプリのロックファイルを維持し、使用する機能で更新を検証する。[タグ固定のREADME](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/README.md)・[Cargoマニフェスト](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/Cargo.toml)
2. 型への変換と業務ルールをそれぞれ検証する。`schemars` を有効にすると、`messages().parse()` はRustの型からJSONスキーマを作り、変換結果を `parsed_output` で返す。型に変換できた値にも業務上の検証を行い、パースに失敗した場合もテストする。[構造化出力の例](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/examples/structured_outputs.rs)
3. ストリーミング中は部分出力として扱う。`create_stream().accumulate()` で途中のイベントを受け取れ、完了時は `final_message()` でメッセージを取得できる。タグ時点のテストには応答の途中切断、エラーイベント、読み取りタイムアウトが含まれる。失敗時に表示済みの文をどう扱うか確認する。[ストリーミング例](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/examples/messages_stream.rs)・[テスト](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/tests/messages/stream.rs)
4. 再試行を含めてアプリ全体の期限を設定する。公式資料では、レート制限や一部のサーバーエラーなどに対し、既定で最大2回再試行する。バッチ作成は再試行の対象が絞られている。`test-util` のモックで実通信を使わず、再試行回数と失敗時の挙動を確かめる。[再試行の公式資料](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust#retries)・[モック実装](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/src/transport/mock.rs)
5. 実際に使うクラウドの接続経路で検証する。`bedrock` 機能は、InvokeModel向けの `bedrock` と、Bedrock Messages API向けの `bedrock_mantle` を提供する。Claude Platform on AWSは `aws`、Google CloudのGoogle管理とAnthropic管理はそれぞれ `vertex` と `google-cloud` を使う。BedrockのInvokeModelではガードレールの介入時にもHTTP 200が返り得るため、応答中の介入結果を確認する。[接続先の公式資料](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust#platform-integrations)・[InvokeModelアダプター](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/src/platforms/bedrock/mod.rs)・[AWS APIリファレンス](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html)
6. トレースの送信項目を確認する。`opentelemetry-0_33` はアプリが登録したトレーサーにスパンを出す。既定ではメタデータを記録し、識別子、URL、ツールの説明が含まれ得る。内容の収集を明示的に有効にすると、リクエストやレスポンスの内容も対象になる。運用する収集先で項目と保持条件を確かめる。[タグ固定のテレメトリー設定](https://github.com/anthropics/anthropic-sdk-rust/blob/v0.1.0/src/telemetry/options.rs)

## 出典と確認範囲

- 2026年12月17日JSTに、公表資料、crateの公開メタデータ、公式ドキュメント、GitHubリリースを照合した。v0.1.0のマニフェスト、サンプル、一部の接続アダプター、通信処理、テレメトリー設定、テストのソースを確認した。[リポジトリ](https://github.com/anthropics/anthropic-sdk-rust)・[SDK公式資料](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust)
- SDKのビルドやテストは実行していない。実APIへの接続、各クラウドでの機能差、リージョンやモデル別の提供条件、実環境での性能は未確認。

関連ノートとして、[AWSでのClaude接続経路](2026-anthropic-claude-aws-deployment-options.ja.md)と[AnthropicのWorkload Authorization Grant](../security-governance/2026-anthropic-workload-authorization-grant.ja.md)を参照。

[テーマ索引](README.ja.md)
