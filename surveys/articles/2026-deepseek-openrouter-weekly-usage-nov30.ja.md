**日本語** | [English](2026-deepseek-openrouter-weekly-usage-nov30.md)

# OpenRouterの週次集計で見るDeepSeekのトークン量とリクエスト数

## 概要

- City News Serviceは、2026年11月30日〜12月6日のOpenRouter利用を、トークン量とテキストリクエスト数に分けて報じた。
- OpenRouterの週次表では、モデル版別のトークン量でDeepSeek V4.1 Flash 1017、モデル開発元別のテキストリクエストでDeepSeekがそれぞれ首位だった。
- いずれも特定プラットフォームを経由した通信の指標であり、市場全体の利用シェア、利用者数、モデル品質を示さない。

## 実務向け6行

- 順位を引用するときは、取得日、集計期間、プラットフォーム、指標を一緒に保存する。
- モデル版ごとのトークン表と、開発元別のテキストリクエスト表は別に扱う。
- 表示名の類似だけでモデルを合算せず、版を特定できる名前を記録する。
- 期間やプロバイダーをまたいで比べる前に、集計の除外条件とBYOK集計の調整を確認する。
- 同じ一次データの分母まで確かめられない合計値には、報道値であることを残す。
- 利用順位は検証候補を選ぶ手がかりにとどめ、自分の負荷で品質・遅延・完了タスク当たりの費用を比較する。

## 照合できた範囲

| 指標 | 対象と結果 | 確認状況 |
| --- | --- | --- |
| モデル版別トークン量 | 12月6日までの週次表でV4.1 Flash 1017が85.9兆、V4.1 Flashが13.3兆トークンで1位・2位。 | 両行をOpenRouterで確認。 |
| 開発元別テキストリクエスト | 11月30日開始の完了週でDeepSeekが30.6%を占め、首位。 | 順位と割合をOpenRouterで確認。 |
| プラットフォームの週次総量 | City News Serviceは235兆トークン、81.6億テキストリクエストと報じた。 | 報道値。一次集計の合計としては未照合。 |

表示値を足すと上位2モデルは99.2兆トークン。記事の235兆を分母にすると約42.2%で、記事の値と整合する。ただし分母を独立確認したものではなく、他のDeepSeekモデルは含まない。OpenRouterによると、モデル別トークン順位は入力と出力の合計で、非公開リクエストを除外し、対象となるBYOK（持ち込みAPIキー）利用には上限を適用する場合がある。データ仕様にはプロバイダーごとのトークナイザーの違いも明記されている。

## 出典・確認範囲

- Zhou Weiran、City News Service、2026-12-07公開。出版社の別ホストで記事本文を読み、2026-12-08 JSTにOpenRouterの該当週の順位と照合した。既存ノートは別の集計週を扱う。
- 元の集計データのエクスポート、連続首位の週数、需要変化の原因は未確認。リンク先のランキングはこの観測後も更新される。
- [出版社の記事](https://www1.citynewsservice.cn/articles/china-biz-buzz/tech/deepseek-tops-global-api-platform-in-both-token-volume-and-text-requests-zmab7l5n) · [OpenRouterの週次順位と集計方法](https://openrouter.ai/rankings?view=week) · [OpenRouterの日次データ仕様](https://openrouter.ai/docs/api/api-reference/datasets/get-rankings-daily)

## 関連ノート

[OpenRouter利用動向：週次トークン量の読み方](2026-openrouter-weekly-token-volume.ja.md)
