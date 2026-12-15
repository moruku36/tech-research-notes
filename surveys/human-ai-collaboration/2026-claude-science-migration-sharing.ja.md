**日本語** | [English](2026-claude-science-migration-sharing.md)

# Claude ScienceのClaude本体への移行と共有

## 概要

- Anthropicの12月15日付発表によると、Claude Scienceのベータ版はClaudeのWeb・デスクトップへ移行する。単体アプリの利用期限はPro・Max・Ultra・Teamが2026年12月16日、Enterpriseが2027年1月8日。対象のTeam・Enterpriseでは組織のOwnerが有効化し、作業を同僚と共有できる。
- 移行FAQによると、選んだプロジェクト、チャット、保存済みファイル、プロジェクトのメモリをClaudeアカウントへコピーする。元データは従来の端末やサーバーに残る。計算環境やコネクターは再設定が必要で、ファイルの旧版や手入力したNotebookコードの多くはプロジェクトに引き継がれない。
- 発表が挙げる紫外線全天地図では、観測のない約3分の1を予測で補い、エージェントによる2回のレビューで残った校正上のむらを研究者が指摘した。分析化学の事例は標準的な品質管理試料1件で、並行処理した2種類の分析が23分と19分、純度はClaudeの96.4%に対し検査機関は96.33%だったと報告している。9ループの散乱振幅の事例では、専門家が結果を確認したとされる。

## 実務向け6行

- 組織が対象か、Ownerが機能を有効にしたか、研究データをClaudeアカウントへコピーできるかを確認する。
- 移行前に端末・サーバーごとのプロジェクト、チャット、入力、ファイルを棚卸しし、元データを保全する。
- 移行レポートで対象外ファイルを照合し、必要なNotebookコードやファイルの旧版を別途保存する。
- 実行中のジョブの完了を待ってから移行する。計算クラスタを再接続し、小さなジョブで権限を確認する。
- 共有相手が成果物を開けるか、元データと計算環境にもアクセスできるかを確かめる。
- コード、入力、依存関係を記録し、既知の結果を再実行して照合してから用途を広げる。

## 未確認点

- 提供範囲と移行条件はAnthropicの公開資料で確認した。実アカウントでの移行、共有相手の権限、リモートジョブの動作は未検証。
- 事例は個別の作業と検証を示す。研究室やタスクをまたいだ再現性、レビュー工数への効果、報告値の再現は独立検証していない。

## 出典と確認範囲

- 2026年12月16日JSTに、12月15日付の発表と変更履歴の追記を確認した。投稿された日本語ロケールのURLでは、確認時に英語本文が表示された。[公式発表](https://claude.com/resources/articles/claude-science-easier-to-use-and-share) · [投稿URL](https://claude.com/ja/resources/articles/claude-science-easier-to-use-and-share) · [変更履歴](https://claude.com/changelog/claude-science-moving-into-claude)
- 移行FAQで、元の保存場所、コピー対象、再設定が必要な項目を照合した。[移行FAQ](https://claude.com/docs/claude-science/migration-faq)
- 発表からリンクされた各事例を確認した。化学についてはAnthropicの研究記事の分析化学の節を参照した。[紫外線全天地図](https://www.anthropic.com/research/the-missing-map-of-the-sky) · [分析化学の事例](https://www.anthropic.com/research/Claude-accelerates-protein-design) · [9ループの計算事例](https://www.anthropic.com/research/yes-claude-can-do-nine-loops)

## 関連ノート

- [Googleの科学研究におけるAI利用調査が示す範囲](2026-google-ai-in-science-early-insights.ja.md)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
