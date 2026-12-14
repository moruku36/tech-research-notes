**日本語** | [English](2026-kaminashi-ai-productivity-dashboard.md)

# カミナシのAI時代の開発生産性ダッシュボードが測るもの

## 概要

- **集計対象。** 直近365日間のGitHub PRをマージ月ごとに集計し、変更量、PR作成からマージまでの時間、人によるレビューの記録、取り消し・修正らしいPR、テストファイルやAI関与の手掛かりを表示する。掲載図はダミーデータで、記事が示すのは指標の設計と試作までである。カミナシでの生産性への効果は示されていない。 [カミナシ エンジニアブログ](https://kaminashi-developer.hatenablog.jp/entry/ai-productivity-dashboard)
- **Effort Point（EP）。** プロンプトでは所定のファイルを除いた追加行数と削除行数の合計を段階別に点数化する。たとえば変更100行なら2点、101行なら3点となる。変更の分け方やPRの大きさでも点数は動くため、作業時間や届けた価値の増減はこの数値からは分からない。コメント件数が同じでも、分母のEPが増えるとEPあたりのコメント数は減る。 [カミナシ エンジニアブログの集計仕様](https://kaminashi-developer.hatenablog.jp/entry/ai-productivity-dashboard)
- **品質指標の背景。** Claude Codeチームの報告を参考に、前倒しの検証やリスクに応じた承認とあわせて品質を観測する。Anthropicが10月の報告で述べた、revertやインシデントが増えた際に承認条件を自動で厳しくする仕組みは当時の検討事項である。カミナシのサンプルは指標を可視化するもので、承認条件を変更する機能は仕様に含まれない。 [Claude Codeチームの10月の報告](https://claude.dev/blog/solving-code-review-at-anthropic/) · [カミナシ エンジニアブログ](https://kaminashi-developer.hatenablog.jp/entry/ai-productivity-dashboard)

## 実務向け6行

- EPやPRサイズは、対象ファイルの定義をそろえ、同じリポジトリ・作業種別の中で比較する。
- 初回レビューまでの時間に加え、未レビューのオープンPRの件数と経過時間を記録する。
- PRを抽出して、作者自身の確認、PR作成前の検証、GitHub外のレビューがどこまで記録されているか確かめる。
- revertや修正のPRを元の変更に結び付け、可能ならデプロイ履歴やインシデント記録と照合する。
- テストの実行結果を確認し、AI関与の判定ルールを実際に支援を使ったPRで点検する。
- 承認ルールを変える前に、チーム単位で指標を見て、プロダクトの成果とも突き合わせる。

## 指標を読む際の限界

- **レビューの範囲。** 待ち時間の集計は、マージ済みで集計対象の人間レビューが付いたPRに限る。未マージのPRやレビューを経ずにマージしたPRは含まず、作者自身のレビューも人間レビューの数から除く。さらに取得プロンプトはPRごとのファイル、レビュー、会話コメントの取得件数に上限を置く。集計に使うなら取得の打ち切りを明示するか、残りのページを取得する。 [カミナシ エンジニアブログ](https://kaminashi-developer.hatenablog.jp/entry/ai-productivity-dashboard) · [GitHub GraphQLのページング仕様](https://docs.github.com/en/graphql/guides/using-pagination-in-the-graphql-api)
- **マージ後の品質。** サンプルはrevertのPRをタイトルで、修正PRをタイトルやブランチ名で判定し、それらをマージした月に数える。別名の修正を取りこぼすことがあり、どの変更が失敗したかも特定できない。DORAの変更失敗率はデプロイを分母にし、デプロイ直後に介入が必要だったかを測る。テストファイルの変更からは、実行結果や変更箇所を検証できたかまでは分からない。 [カミナシ エンジニアブログ](https://kaminashi-developer.hatenablog.jp/entry/ai-productivity-dashboard) · [DORA指標の解説](https://dora.dev/guides/dora-metrics/)
- **AI関与。** マージコミット、PR本文、ブランチ名にClaude固有の痕跡があるかで判定する。他のツールや痕跡の残らない支援は集計から漏れうる。AIの効果まで判断するには、作業の内訳、人員、開発手順の変化を考慮した比較が必要になる。 [カミナシ エンジニアブログ](https://kaminashi-developer.hatenablog.jp/entry/ai-productivity-dashboard)

## 出典と確認範囲

- daipresents、[「AI時代の開発生産性ダッシュボードを作ってみた」](https://kaminashi-developer.hatenablog.jp/entry/ai-productivity-dashboard)、2026-12-14 JST公開。本文、ダミーデータの図注、取得・集計プロンプトを読み、2026-12-14 JSTに上記資料と定義を照合した。
- 一次資料として[Claude Codeチームのコードレビュー記事](https://claude.dev/blog/solving-code-review-at-anthropic/)、[DORAのソフトウェアデリバリー指標](https://dora.dev/guides/dora-metrics/)、[GitHubのページングガイド](https://docs.github.com/en/graphql/guides/using-pagination-in-the-graphql-api)を確認した。ダッシュボードの再実行とカミナシの社内データの検証は行っていない。

## 関連ノート

- [Claude Codeチームのコードレビュー](2026-claude-code-review.ja.md)
- [Claude ShipのPRレビュー・修正・承認](2026-anthropic-claude-ship-review-approval.ja.md)

[テーマ索引](README.ja.md) | [読書・活用一覧](../../docs/reading-list.ja.md)
