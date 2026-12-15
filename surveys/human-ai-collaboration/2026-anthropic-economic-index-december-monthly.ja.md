**日本語** | [English](2026-anthropic-economic-index-december-monthly.md)

# Anthropic Economic Indexの月次公開と新しい基準系列

## 概要

- 12月15日付の発表で月次公開が始まった。対象月の終了から約45日後の公開を予定する。公開データカード上の初回系列はrelease-2026-10 v1.0。チャットは2024年4月から、ファーストパーティAPIとClaude Codeは2026年4月からで、この版は2026年10月まで収録する。
- 新系列は製品ごとに毎時一定数の会話を抽出し、全期間をSonnet 4.6で分類する。参照する会話の範囲、職業分類、除外条件、地域判定も改めた。旧報告は短い期間の標本を用い、分類モデルも時期によって異なるため、提供元は新系列内での比較を勧めている。
- Chat・Coworkの2026年10月の値では、職種内のタスクの4分の1以上が2024年4月以降に一度でも観測された職種は10.5%。10月単月の観測で同じ基準を満たす職種は7.7%だった。最初の月の2024年4月はいずれも4.6%。

## 実務向け6行

- 抽出時に公開回とデータの版を記録し、過去値の改訂を追えるようにする。
- 月ごとの比較には、再集計済みの同じ版を通して使う。
- 製品、地域、観測期間、タスク分類を集計条件に残す。
- 職種内のカバー率は、累積の観測と単月の観測を用途に応じて使う。
- 分母が異なる指標を合わせる前に、データの定義を確認する。
- タスクの完了、品質、雇用に関わる判断には、それぞれの結果を別途測る。

## 未確認点

- 分類は抽出したClaudeの利用を対象とし、働く人全体のAI利用率や職種内の業務の自動化率は求められない。元の会話と分類結果は独立監査していない。
- 提供元が過去月を改訂する場合がある。値の変化を利用行動の変化と読む前にデータの版を確認する。

## 出典と確認範囲

- 2026年12月16日JSTに、発表、公開データカード、リリースの一覧を確認した。6月の『Cadences』は関連する前の報告。[12月の発表](https://www.anthropic.com/research/economic-index-data-release-december-2026) · [データカード](https://huggingface.co/datasets/Anthropic/EconomicIndex) · [公開v1.0ファイル](https://huggingface.co/datasets/Anthropic/EconomicIndex/tree/main/v1.0)

## 関連ノート

- [2026年6月のCadences報告](../articles/d2026-anthropic-economic-index-cadences.ja.md)
- [OpenAIの企業AI利用データ](2026-openai-enterprise-ai-2027.ja.md)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
