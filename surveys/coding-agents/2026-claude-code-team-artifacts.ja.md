**日本語** | [English](2026-claude-code-team-artifacts.md)

# Claude Codeチームは共有アーティファクトをどう維持しているか

## 概要

Kevin Martinの2026年12月16日付記事は、AnthropicのClaude Codeチームが一度きりの作業と継続的な進捗管理でアーティファクトをどう使うかを紹介する。レビュー資料は対象の変更をまとめて説明するために使い、進捗表は週次報告から参照し、変更履歴も残す。ダッシュボードにはコネクター経由のデータを表示し、担当者のレビュー待ち一覧は定期タスクで更新しているという。いずれもAnthropic社内の事例。[記事](https://claude.com/ja/resources/articles/how-the-claude-code-team-uses-artifacts)

## 実務向け6行

1. 一度きりの成果物には役目が終わる時点を決める。レビュー資料なら対象のマージまで使い、判断はPRに残す。使いやすかったプロンプトやレイアウトは再利用できる形で保存する。
2. 継続利用する進捗表には保守担当者を置く。元データ、最後に更新できた時刻、マイルストーンや担当者の変更を記録する。KPIのダッシュボードでは指標ごとに更新時刻を示す。[アーティファクトの公式ガイド](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)
3. 現況は一つのURLから参照し、後で引用する判断は日付付きで記録する。Claude Codeでは別のセッションから既存のURLに再公開できる。[Claude Code公式資料](https://code.claude.com/docs/en/artifacts#update-an-artifact)
4. 同僚の権限で何が見えるかを確認する。コネクターは原則として閲覧者の接続を使うため、同じページでも表示データは異なり得る。Claude Dataのライブ共有ベータでは、共有した編集者の接続による結果を組織内に表示できる。[共有の公式ガイド](https://support.claude.com/en/articles/9547008-share-artifacts)
5. 保存レコードを誰が見るかに応じて個人用と共有用のストレージを選ぶ。既定のデータ保存上限は、アーティファクトごとに100 MBまたは2万5,000件のうち先に達する方。[保存の公式資料](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)
6. クラウド定期タスクには既存アーティファクトを指定し、実際に新しい版が公開されたかを見る。Claude Code側のクラウド定期タスクは研究プレビューで、権限モード、共有範囲、コネクター利用などに応じて再公開時に承認が要る。実行履歴が成功でも、ページが更新されているとは限らない。[定期タスクの公式資料](https://code.claude.com/docs/en/routines)

## 出典と確認範囲

- 2026年12月17日JSTに[英語版の記事](https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts)の全文を読んだ。[日本語ロケールのページ](https://claude.com/ja/resources/articles/how-the-claude-code-team-uses-artifacts)でも本文は英語表示だった。記事中の画像は説明用。
- [Claude Codeのアーティファクト](https://code.claude.com/docs/en/artifacts)、[共有](https://support.claude.com/en/articles/9547008-share-artifacts)、[保存](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)、[定期タスク](https://code.claude.com/docs/en/routines)の公式資料と照合した。社内の実行履歴、保守コスト、レビューや調整にかかる時間への効果は未確認。確認は公開資料までで、製品上でのアーティファクト作成や定期実行は試していない。

関連資料として、[Claude Codeの検証実務](2026-claude-code-verification-practices.ja.md)と[ChatGPTでの長時間作業の引き継ぎ](../human-ai-collaboration/2026-chatgpt-long-running-work.ja.md)を参照。

[テーマ索引](README.ja.md)
