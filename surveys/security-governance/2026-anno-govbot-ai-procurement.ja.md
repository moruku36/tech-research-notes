**日本語** | [English](2026-anno-govbot-ai-procurement.md)

# Govbot──チャットボットの試作から見える行政調達の課題

## 概要

- **現行サービス。** Govbotは国・地方の行政サービスに関する質問を受け付ける。安野貴博氏は、用意済みのFAQから回答を選ぶ方式だと説明する。同氏の調査では、2026年12月7日時点で、古い制度案内など140問のFAQに誤りが見つかった。記事には、サービス全体の誤り率を推定できる母数や抽出方法は示されていない。 [安野氏の記事](https://note.com/takahiroanno/n/nd1bc71d772b9) · [Govbot公式サイト](https://www.govbot.go.jp/)
- **試作品。** 安野氏によると、配信中の約75分に3,760件の質問に応答し、AI利用料は約1万円だった。公開リポジトリのREADMEには、政府・自治体の公式ドメインを検索し、出典を付けて答える構成が記載されている。試作の稼働を示す当事者報告であり、質問件数やAI利用料からは、正答率、継続運用時の信頼性、行政サービス全体の運用費は分からない。 [安野氏の記事](https://note.com/takahiroanno/n/nd1bc71d772b9) · [試作リポジトリ](https://github.com/team-mirai/mirai-gbot)
- **調達の段階。** デジタル庁は2027〜2030年度の運用・保守の仕様書案について意見を募集した。12月8日の参議院総務委員会で、同庁は機能変更が必要になれば改修を別途調達し、運用・保守事業者に引き継ぐ想定だと答弁した。総務大臣はウェブ情報などから生成AIで直接回答する方式を検討すると述べた。確認できたのは意見招請の対象と検討の方向までである。 [デジタル庁の公示](https://www.digital.go.jp/news?category=151&page=4) · [参議院の審議中継ページ](https://www.webtv.sangiin.go.jp/webtv/detail.php?sid=9369) · [チームみらいの書き起こし](https://chosokuho.team-mir.ai/222/meetings/san-9369/)

## 実務向け6行

- FAQ方式と生成AI方式は、同じ代表質問と同時点の資料で評価する。
- 誤答・対象外・古い案内・適切な窓口への誘導を分けて計測する。
- 引用した公式資料が回答を裏付け、対象の自治体や適用時点と合っているか確認する。
- 根拠が不十分な質問や影響の大きい相談は、公式情報や有人窓口に案内する。
- FAQ更新、評価、アクセシビリティ、サポートを含め、運用全体の費用を比較する。
- 運用と改修を別に調達する際は、改修後の受入試験と引き継ぎの条件を定める。

## 未確認点

総務省は前年度の生成AI検証の正答率を約8割と答弁した。質疑では質問セット・件数・採点基準は示されなかった。総務省は、FAQの保守工数を数量で示したものはないとも答弁した。本番での正答率、解決できた相談1件あたりの費用、生成AIによる回答への移行時期は未確認である。 [チームみらいの書き起こし](https://chosokuho.team-mir.ai/222/meetings/san-9369/) · [デジタル庁の生成AI調達・利活用ガイドライン DS-920](https://www.digital.go.jp/resources/standard_guidelines#ds920)

## 出典と確認範囲

- 安野貴博、[Govbotとソフトウェア調達についての論考](https://note.com/takahiroanno/n/nd1bc71d772b9)、2026-12-12 JST公開。日本語本文を読み、[公開した試作品のREADME](https://github.com/team-mirai/mirai-gbot)と[Govbot公式サイト](https://www.govbot.go.jp/)を確認した。FAQの個別の指摘と利用料の実績は独立に検証していない。
- [デジタル庁の2026-11-12公示一覧](https://www.digital.go.jp/news?category=151&page=4)、[12月8日の参議院総務委員会の公式ページ](https://www.webtv.sangiin.go.jp/webtv/detail.php?sid=9369)、[該当質疑のチームみらいによる書き起こし](https://chosokuho.team-mir.ai/222/meetings/san-9369/)を確認した。2026-12-14 JST時点の国会会議録検索では同日の公式会議録を取得できず、発言内容はチームみらいの書き起こしに基づく。調達仕様書の全文と落札結果は未確認。

## 関連ノート

- [エージェント監督の3本柱](2026-three-pillar-agent-oversight.ja.md)

[テーマ索引](README.ja.md) | [読書・活用一覧](../../docs/reading-list.ja.md)
