**日本語** | [English](2026-openai-responses-compaction.md)

# OpenAI Responses APIのCompaction──引き継がれる状態と引き継ぎ直す設定

## 概要

Compactionは、Responses APIの次の呼び出しに持ち越すコンテキストを短くする仕組み。暗号化された項目は会話継続に必要な状態や推論を引き継ぐためのもので、人が読める要約や完全な会話記録ではない。公式ガイドの3方式では、設定やツールがどこまで引き継がれるかが異なる。

## 実務向け6行

1. **しきい値による自動圧縮。** `/responses` の `context_management` に `compact_threshold` を指定する。レンダリング後のトークン数がしきい値を超えると圧縮され、別の圧縮リクエストは不要。
2. **出力の順序を保つ。** 入力配列でつなぐ場合は、圧縮項目の直後に返る `configuration_update` も含めて順番どおりに渡す。この自動・ステートレス方式では圧縮項目より前を省ける。`previous_response_id` でつなぐ場合は新しいユーザー発言を渡し、履歴を手作業で間引かない。
3. **自動圧縮で残るものを区別する。** 更新項目には、明示した最新の `reasoning.effort` と `text.format` が項目ごとに残る。開発者が `additional_tools` で追加した宣言は引き継がれるが、リクエストの `tools` だけで渡した定義は必要な呼び出しで再指定する。
4. **明示トリガー。** `/responses` の入力末尾に `compaction_trigger` を置くとその場で圧縮する。先行の設定は要約生成に適用されるが、新しい更新項目は返らない。再開時は最新の設定と必要なツールを渡し直す。
5. **専用エンドポイント。** `/responses/compact` が返すウィンドウ全体を次の入力の先頭に使い、暗号化項目だけに絞らない。`configuration_update` を含む履歴はレスポンスID経由でも拒否される。事前に更新項目を抜き出し、圧縮後に最新の設定と必要なツールを復元する。
6. **正本は別に残す。** 承認、未完了の処理、原文引用が必要な情報はアプリ側で別に管理する。圧縮を繰り返した後の再開を試し、同じ作業の圧縮なし条件と成功率・遅延・総トークンを比較する。

## 仕様から分かることと未確認点

専用エンドポイントの返却には、暗号化された状態に加えて、以前の入力・出力項目がそのまま含まれる場合がある。APIリファレンスの例では、ユーザー発言が原文のまま暗号化項目と並んで返る。ただし、3方式すべてで過去の細部が逐語的に残ることまでは保証していない。専用エンドポイントはステートレスでゼロデータ保持（ZDR）と併用でき、自動圧縮も `store=false` でZDRと併用できると説明されている。これは該当するAPI経路の説明であり、アカウントでのZDR適用やアプリ側ログの削除を示すものではない。

## 出典と確認範囲

- [OpenAI公式ガイド（日本語）](https://developers.openai.com/ja-JP/api/docs/guides/compaction)と[英語原文](https://developers.openai.com/api/docs/guides/compaction)。
- [圧縮エンドポイントのAPIリファレンス](https://developers.openai.com/api/reference/resources/responses/methods/compact)。
- 2026年12月11日JSTにガイド本文とリファレンスを確認。認証付きAPI呼び出し、SDK互換性、データ保持、費用削減効果の実測は行っていない。

関連：[Hatcheryのイベントログ検索](2026-hatchery-agent-memory-event-logs.ja.md)は原記録を呼び戻す別の設計。

[テーマ索引](README.ja.md)
