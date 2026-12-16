**日本語** | [English](2026-planetscale-go-vs-rust.md)

# PlanetScaleのGoとRust比較で何が測られているか

## 概要

Ahmed Darwichの2026年12月16日付PlanetScale記事は、Goのガベージコレクタとgoroutineのスケジューリング、Rustの所有権によるメモリ管理と非同期実行器の選択を解説する。Laravel Cloudのフレームワーク計測と、Discord・Anthropicの移行事例を取り上げる。数値の適用範囲は、それぞれの実装、負荷、ツールチェーンに依存する。[PlanetScaleの記事](https://planetscale.com/blog/go-vs-rust)

## 実務向け6行

1. 同じ投入負荷でサービスを比べる。Laravel CloudではLaravel Goが1,294 RPS、Laravel Rustが1,774 RPS。どちらもアプリ1台（1 vCPU・4 GiB）でMySQLを読み取る負荷を20分間かけて上げ、HTTP失敗の記録がない各実装の最良10秒間を集計した値。DB接続プールの上限も異なる。実運用の候補は、同じクエリと接続枠で一定負荷をかけ、p99、エラー率、メモリを測る。[Laravelの計測](https://laravel.com/blog/laravel-rust-benchmark)・[確認した版の計測設定](https://github.com/laravel/laravel-framework-benchmarking-2026/blob/820bd6cde24f4b7cd7d0956874f724309ea0cb3e/README.md)
2. コールドビルドと差分ビルドを分けて測る。Laravel Cloudのカナダ中央リージョンで各フレームワークを100回コールドビルドし、中央値はGoが1分4秒、Rustが3分1秒だった。計測はビルド工程が対象。Rustのcargo checkは最終コード生成を省いて確認を速められる。デプロイ時は完全なビルドも検証する。[Laravelの計測](https://laravel.com/blog/laravel-rust-benchmark)・[Cargo公式資料](https://doc.rust-lang.org/cargo/commands/cargo-check.html)
3. 採用するGoのバージョンでメモリと裾のレイテンシを測る。Discordの図表はキャッシュの大きなRead StatesサービスをGo 1.9.2で測ったもの。Go 1.26ではGreen Tea GCが既定になった。GOGCはGCルートも含めてヒープの目標値を決め、GOMEMLIMITはGoランタイムが管理するメモリのソフト上限。プロセス全体のメモリ、p99、GCのCPU使用量、割り当て頻度を一緒に見る。[Discordの事例](https://discord.com/blog/why-discord-is-switching-from-go-to-rust)・[Go 1.26リリースノート](https://go.dev/doc/go1.26)・[GoのGCガイド](https://go.dev/doc/gc-guide)
4. 実際に使う並行処理方式で比べる。GoはgoroutineをOSスレッドに割り当て、Rustの非同期タスクはTokioなどの実行器で動く。安全なRustはデータ競合を防ぐが、デッドロックや処理順に依存する不具合は起こり得る。Goの競合検出は実行された経路が対象なので、実際に近い並行負荷をかける。[Go FAQ](https://go.dev/doc/faq)・[Tokio](https://tokio.rs/tokio/tutorial/spawning)・[Rustonomicon](https://doc.rust-lang.org/nomicon/races.html)・[Goの競合検出](https://go.dev/doc/articles/race_detector)
5. 移行ではリクエスト経路全体を測る。AnthropicはMessages APIのPythonからRustへの移行後、リクエストあたりのCPU使用量が約70%、メモリ使用量が80%超減ったと報告する。先行したパーサーだけの移行ではCPU使用量の低下は約8〜10%で、トークン処理中に言語境界を繰り返し越えていた。既存システムとの挙動一致と、境界を越える処理の負荷を確認する。[Anthropicの移行報告](https://www.anthropic.com/research/migrating-api-to-rust)
6. プロセス内拡張は対象のホスト上で評価する。pgrxはRustでPostgreSQL拡張を作るためのフレームワーク。PlanetScaleが公開したLeadは、開発・CIなどでTIN互換のSQLを確認するためのもので、リポジトリは用途を非本番に限定している。Webサービスとは別に、対象の拡張とホスト側の起動・終了を測る。[pgrx](https://github.com/pgcentralfoundation/pgrx)・[Lead](https://github.com/planetscale/lead)

## 出典と確認範囲

- 2026年12月17日JSTに[PlanetScaleの記事](https://planetscale.com/blog/go-vs-rust)全文を読み、[Laravelの計測と手法](https://laravel.com/blog/laravel-rust-benchmark)を[公開リポジトリ](https://github.com/laravel/laravel-framework-benchmarking-2026/blob/820bd6cde24f4b7cd7d0956874f724309ea0cb3e/README.md)と照合した。上記の移行報告と公式の言語資料も確認した。
- ベンチマーク、本番移行の計測、PostgreSQL拡張の性能は独立に再現していない。公表値にはフレームワーク、設定、リクエスト経路の変更も含まれ、言語単体の寄与は切り分けられない。

関連資料として、[Rustのトレイトソルバーでコンパイル時間がかかる箇所](2026-rustc-next-trait-solver-optimization.ja.md)と、[SpinelがCRubyを参照実装として使う運用](../coding-agents/2026-spinel-extreme-vibe-coding.ja.md)を参照。

[テーマ索引](README.ja.md)
