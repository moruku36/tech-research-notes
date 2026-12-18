**日本語** | [English](2026-pek2026-kaspar-keynote-recap.md)

# PEK2026のキーノート振り返りとエージェント型開発基盤

## 概要

Platform Engineering Meetupは2026年12月18日（JST）、PEK2026のKaspar von Grünberg氏のセッションを振り返る配信を行った。約1時間35分の配信は、9月26日に東京で行われたキーノート本編とは別の動画。キーノートでは、既存の社内開発者プラットフォーム（IDP）でコーディングエージェントを運用する構成を、ツール群、開発パス、エージェント基盤の3層に分けて提案している。公式スライドには導入初期のワークフロー例と、自己申告調査の引用がある。[12月の振り返り配信](https://www.youtube.com/live/NytC9DAu5-c) · [9月のキーノート本編](https://www.cnia.io/pek2026/archive/keynote/)

## 実務向け6行

1. エージェント基盤を追加する前に、既存のCI、デプロイ、可観測性のツールを棚卸しする。各ツールを使うワークフローの入口、完了条件、担当を明確にする。[キーノート本編 20:19–33:51](https://www.youtube.com/watch?v=BppW2scoJkg&t=1219s)
2. PRレビューは、コードの読み取りとコメント投稿の権限から始める。レビュー担当者が受け入れた指摘と、レビューにかかった時間を測る。講演資料では、文脈の組み立て、評価、追跡を試す入口として紹介している。[公式スライド16枚目](https://docs.google.com/presentation/d/1mi5b58f3lLvSdLQvmM__FX-_TSD9yMBhpK8xWKtGIqY/htmlpresent)
3. 変更検証では、CIの失敗理由をエージェントが次の試行に使える形で返す。再試行に上限を設け、人が証跡を確認して次の段階への移行を判断する。講演資料では再試行上限3回を例示している。[公式スライド16〜17枚目](https://docs.google.com/presentation/d/1mi5b58f3lLvSdLQvmM__FX-_TSD9yMBhpK8xWKtGIqY/htmlpresent)
4. エージェントごとに権限を絞ったIDと隔離作業環境を用意する。作業の割り当て、検証失敗、再試行、承認を記録し、変更がなぜ通ったかを後からたどれるようにする。[公式スライド18枚目](https://docs.google.com/presentation/d/1mi5b58f3lLvSdLQvmM__FX-_TSD9yMBhpK8xWKtGIqY/htmlpresent)
5. 成熟度モデルを採用する前に、自チームの処理量と費用の基準値を取る。スライドが引用するWeave Intelligenceの調査は全体で350人。開発処理量が2倍以上と回答した割合はレベル2で36%、レベル3で60%だった。異なる回答者群の自己申告を比較した結果で、確認した公開資料では各群の分母や、レベル移行による因果効果は確かめられない。[Weave Intelligenceの調査結果を用いた報告](https://weaveintelligence.io/research/navigating-ai-transformation-from-agent-sprawl-to-agentic-enterprise)
6. 主催者のPlatform City実験は、エージェントに返すフィードバックの設計例として読む。主催者は会場用基盤に114人が181アプリをデプロイしたと報告し、ヘルスチェックの統一や失敗理由の返し方も公開した。長期運用や本番での信頼性は別途検証が必要。[設計解説](https://www.cnia.io/pek2026/blog/platform-city-agentic-idp.md/) · [主催者の報告](https://platformengineering.org/blog/platform-engineering-kaigi-2026-recap-from-concept-to-practice-finding-ai-native-answers-together)

## 出典と確認範囲

2026年12月19日（JST）に、振り返り配信のタイトル、公開チャンネル、配信情報をYouTubeで確認した。公開プレーヤーに字幕トラックは見つからず、この環境からのメディア取得はHTTP 403だった。振り返り配信での発言は未確認。技術解説は9月のキーノートの[公式セッション概要](https://www.cnia.io/pek2026/sessions/keynote/)、[章立て](https://www.cnia.io/pek2026/archive/keynote/)、[スライドと発表者ノート](https://docs.google.com/presentation/d/1mi5b58f3lLvSdLQvmM__FX-_TSD9yMBhpK8xWKtGIqY/htmlpresent)を参照した。引用元調査の公開要約と主催者のPlatform City資料も読み、調査の原回答や実験ログは独立に検証していない。

## 関連ノート

- [エージェントハーネスの設計と評価](../coding-agents/2026-anthropic-unhobbling-agent-harnesses.ja.md)
- [Google Cloudのエージェント構成の選択肢](../llm-infrastructure/2026-google-cloud-agent-topologies.ja.md)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
