**日本語** | [English](2026-google-gemini-helium.md)

# Gemini Heliumの提供条件と費用対効果

## 概要

Googleは2026年12月18日、Gemini 4 Hydrogenを基にしたGemini Heliumを発表した。コーディング、文書処理、並列の子エージェントなど、多数のタスクを処理するためのテキスト出力モデル。Gemini APIと業務・個人向け製品では提供条件が異なる。プラットフォーム資料での約100万トークンは、入力・思考・出力を合わせたコンテキスト枠。[公式発表](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)・[モデルカード](https://deepmind.google/models/model-cards/gemini-helium/)・[開発者ガイド](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)

## 実務向け6行

1. 移行前に接続先と思考レベルを確認する。モデルIDは gemini-helium。Google Cloudのガイドではglobalとusが対象で、euは対象外。既定はHIGHで、LOW・MEDIUM・HIGH・XHIGHに加えてAPIでMINIMALを選べる。AntigravityではMINIMALを使えない。まず分類やルーティングで必要な精度を試す。[開発者ガイド](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)
2. 同じ思考レベルと、同じスコアを得た設定の比較を区別する。Artificial Analysis v5.1ではHeliumの既定HIGHとHydrogenのXHIGHが共に50点で、1課題の評価費用はそれぞれ2.28ドルと3.61ドル。同じXHIGHでの出力トークンはそれぞれ約16.6万と16.9万。Googleの「40%超減」は、Heliumの既定とHydrogenの最高スコアの設定を比べた値。[Artificial Analysisの結果と図](https://artificialanalysis.ai/articles/gemini-helium)・[公式発表](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
3. 自社のコーディング課題では成功1件当たりの総費用を測る。Googleの社内計測ではHydrogen比でMEDIUMの推定費用が20〜30%減り、XHIGHのターンが最大2倍の速さだった。実行環境、権限、合格条件をそろえ、ツール実行や再試行、レビュー、差し戻しも含める。Arenaの指標は複数あり、Zapier v1.5の信頼性は同じ課題を5回とも成功した場合に数える。[公式発表](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)・[Arena](https://arena.ai/leaderboard/agent?highlight=gemini-4-helium-xhigh-u26j)・[Zapierの方法](https://zapier.com/blog/behind-the-scenes-automationbench-1-5/)
4. 請求に使われる料金区分を確認する。標準globalの100万トークン当たりは、非キャッシュ入力1.50ドル、キャッシュ読み出し0.075ドル、思考を含む出力7.50ドル。ガイドは共通の先頭部分が4,096トークン以上で暗黙キャッシュを利用でき、明示的な作成は非対応としている。地域別料金や他の提供区分は別に確認する。[料金表](https://cloud.google.com/model-garden/pricing)・[開発者ガイド](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)
5. 動画と長い出力は別々に試す。既定の動画処理AUTOは長さに応じて処理方式を変え得る。Google Cloudのガイドでは通常リクエストの出力上限は65,536トークンで、長文出力は別の経路。モデルカードでは既定の同期出力が最大128Kトークンとされているため、実際に使うAPIの文書と挙動を確認する。[開発者ガイド](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)・[モデルカード](https://deepmind.google/models/model-cards/gemini-helium/)
6. エージェントの操作権限と承認を管理する。Googleの安全性評価と社内モニターの結果は各評価条件の値。導入先ではツール権限を絞り、影響の大きい操作は承認対象とし、試行とブロックの両方を記録する。[公式発表](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)・[モデルカード](https://deepmind.google/models/model-cards/gemini-helium/)

## 出典と確認範囲

2026年12月19日JSTに発表、モデルカード、Google Cloudの仕様と価格表、Artificial AnalysisとArenaの公開結果、Zapierの評価方法を確認した。社内のコーディング・安全性評価は再現しておらず、実アカウントでの提供状況、API挙動、実請求も未確認。

## 関連ノート

- [Gemini 4 Hydrogenの発表と設定](../articles/2026-google-gemini-4-hydrogen.ja.md)
- [Geminiの12月プラットフォーム更新](../articles/2026-google-cloud-gemini-december-platform-updates.ja.md)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
