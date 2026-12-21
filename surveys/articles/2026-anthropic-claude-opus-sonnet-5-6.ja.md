**日本語** | [English](2026-anthropic-claude-opus-sonnet-5-6.md)

# Claude Opus 5.6とSonnet 5.6の移行条件と実行費用

## 概要

[Anthropicの2026年12月21日発表](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)は、Opus 5.6では複雑な図表の読解や空間把握、Sonnet 5.6では大量の処理での安定性を改善したと報告している。Claudeアプリでは有料プランで両方を提供し、無料プランの既定はSonnet 5.6。Claude PlatformのモデルIDは `claude-opus-5-6` と `claude-sonnet-5-6`。

[標準料金](https://platform.claude.com/docs/en/about-claude/pricing)は100万トークン当たり入力・出力の順にOpusが4・20米ドル、Sonnetが2・10米ドルで、それぞれ5.5から据え置き。一方、Anthropicによると、Claude Codeの既定設定ではSonnet 5.6がより多くのツールをコンテキストに取り込むため、費用は約10%増える。両モデルとも思考を無効にする指定はエラーになる。

## 実務向け6行

1. 図表からの数値抽出と大量の定型処理を分け、同じ入力と採点基準で両モデルを試す。
2. 送信前のリクエストを確認し、SDKや共通設定が付ける `thinking.type: disabled` を取り除く。
3. 思考を切っていたSonnet 5.5の処理は、まず `effort` を `low` にして `max_tokens` を増やし、遅延と出力の途中終了を測る。
4. Sonnet 5.5からの移行では既定の `effort` が `high` から `medium` に変わる。既定同士と設定を揃えた場合の両方で比較する。
5. Sonnet 5.6で思考ブロックを再送する場合、先行する指示、ツール定義、メッセージを保持する。変更すると既定ではHTTP 400になる。
6. 再試行とツール利用も集計し、合格した作業1件当たりの総費用で移行を判断する。

## 出典と確認範囲

- 2026年12月22日JSTに追加。[発表本文](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)の提供条件と費用例を確認し、[料金表](https://platform.claude.com/docs/en/about-claude/pricing)と[Sonnet 5.6移行ガイド](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide)で単価、思考設定、履歴の検査条件を照合した。
- 約10%は同社がClaude Codeの既定設定について示した値。APIの実行、ベンチマークの再現、個別環境での請求額の検証は行っていない。

[テーマ索引](README.ja.md)
