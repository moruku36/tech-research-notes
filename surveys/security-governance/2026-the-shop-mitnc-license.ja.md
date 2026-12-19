**日本語** | [English](2026-the-shop-mitnc-license.md)

# MITNC-1.0のAnthropic除外条項と第三者のツール利用

## 概要

The Shopの「MIT + NO CLAUDE License」は、Anthropicなどを許諾対象から外す独自のソース公開ライセンス。作者は、Anthropicが次期OpusでLLMの事前学習研究を制限する一方、社内研究モデルには同じ制限を適用しないと発表したことを作成の動機に挙げる。第2条(c)は独立した第三者によるツールの選択を認めており、Claudeを使う人すべてを一律に除外してはいない。[README](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/README.md)・[許諾本文](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE)・[Anthropicの発表](https://www.anthropic.com/news/expanding-safeguards-ai-research)

## 実務向け6行

1. 依存関係の台帳では標準MITと区別する。通常のMITは複製物を入手した人に広く許諾する。MITNCは特定の組織を除外するため、個人・集団への差別を禁じるOpen Source Definition第5項に合致しない。作者もソース公開型と明記する。[MIT原文](https://opensource.org/license/mit)・[OSIの定義](https://opensource.org/osd)
2. 誰のための利用かを確かめる。第2条(a)はAnthropicと所定の関連会社、代理で行動する従業員・委託先などを列挙する。同社側が所有・運営・管理するサービスやモデル等には、同社側の利益のために稼働する範囲という条件が付く。[第2条](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE)
3. ツール選択と提供者の権利を分ける。第2条(c)は独立した第三者が自分の目的で選んだサービスを使う余地を残す一方、その利用を理由にAnthropic側が保持・学習・評価などの権利を得ることはないとする。単なる一般公開は同項違反にならない。個別の送信については、相手が除外対象だと知りながら成果物を提供することを禁じる条件と、サービスの契約・データ処理を照合する。[第2条(c)](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE)
4. 配布先と派生物を追跡する。第1条は複製物や重要部分への表示の維持と、再配布・再許諾・派生物への第2条の継承を求め、派生した学習済み重み、データセット、ベンチマークにも言及する。第三者の既存コードの許諾変更には別途権限が必要。[第1条](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE)・[作者の注意事項](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/README.md)
5. 違反時の回復条件を確認する。第2条(d)は違反当事者の権利の自動終了を規定する。除外対象外の利用者が意図しない違反を書面通知後30日以内に是正した場合は回復する。条件を守る下流の受領者の権利は維持される。[第2条(d)](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE)
6. パッケージの識別子と権利留保の効力を別に扱う。`LicenseRef-MITNC-1.0` は独自ライセンスを参照する表記。EU指令2019/790第4条第3項は適切な方法による明示的な権利留保に言及し、同条第4項は第3条の科学研究に関する例外の適用を維持している。[Pythonパッケージ仕様](https://packaging.python.org/en/latest/specifications/license-expression/)・[EU指令第3・4条](https://eur-lex.europa.eu/eli/dir/2019/790/oj/eng)

## 出典と確認範囲

- 2026年12月20日JST、`the-shop/mitnc` のコミット `c60939f` の全2ファイル、OSIのMIT本文と定義、EU指令、Pythonのライセンス表記仕様、発端となったAnthropicの発表を確認した。
- 条文の整理であり、個別のClaude利用の適否、派生物の法的範囲、各国での執行可能性、リポジトリへの掲載だけでデータマイニングの権利留保が有効になるかは未確認。

関連ノートは[AnthropicのAI研究向け安全策](2026-anthropic-ai-research-safeguards.ja.md)。

[テーマ索引](README.ja.md)
