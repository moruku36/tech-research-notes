**日本語** | [English](2026-sakana-code-fugu-max-v2.md)

# Sakana CodeとFugu Max v2──公開範囲とベンチマークの条件

## 概要

- **公開されたもの。** Sakana AIはSakana CodeのRustコア、CLI、プラグインSDKを公開した。リポジトリの自社コードはApache 2.0で、READMEはコアとCLIを実験的ソフトウェアと位置付ける。発表時点のデスクトップ版はmacOS、CLIはmacOSとLinuxに対応する。デスクトップ版はホスト型のオーケストレーションモデルFugu Max v2を既定で使う。 [発表](https://sakana.ai/sakana-code-release/#Japanese) · [公開リポジトリ](https://github.com/SakanaAI/SakanaCode)
- **APIモデルと料金。** 公式料金表では `fugu-max` が `fugu-max-v2.0` を指し、旧版を継続する場合は `fugu-max-v1.0` を指定できる。v2の従量単価は、それぞれ100万トークンあたり入力1.00ドル、出力4.50ドル、キャッシュ入力0.10ドル。ウェブ検索と取得は別途、呼び出し単位で課金される。 [公式料金表](https://console.sakana.ai/pricing)
- **同一モデルでのハーネス比較。** Sakana AIが同じタスク群で計測した5ベンチマークの単純平均では、Fugu Max v2の `xhigh` でSakana Codeが75.4%、Piが73.4%、Codexが72.5%だった。`high` ではSakana Codeが72.1%、Codexが72.2%だった。この5本は1,120タスクで、ハーネスとエフォート設定の組ごとに3,112試行を行ったと記載されている。 [発表と比較表](https://sakana.ai/sakana-code-release/#Japanese)

## 実務向け6行

- モデルの版を固定し、ハーネス、推論設定、利用ツールを記録する。
- タスク、ネットワークアクセス、テスト用の入力と環境をそろえて比べる。
- 平均とあわせてタスクの種類ごとの成績を確認する。
- 費用は同じ試行の範囲で比べ、評価の呼び出しや有料ツールも必要に応じて含める。
- 実際のリポジトリを代表する課題で、受入テスト、手直し、所要時間を確認する。
- 実行方法を変える前に、プラグインの権限と本番反映の制御を確かめる。

## 評価で確認できる範囲

モデル単体の比較表は、Sakana AIが計測したFuguの値と、各出典の条件で測られた他社モデルの公開値を並べている。ハーネス比較では、ネットワーク隔離の条件がそろわず、一部の実行が正解パッチを取得したため、SWE-PolyBench Verifiedを5本の平均から外した。一方、Sakana CodeとFugu Max v2の `xhigh` で示された1タスク0.57ドルなどの費用は、6本すべての試行で集計し、SWE-Atlasの判定呼び出しを除いている。解決率と費用で集計対象が異なる。モデルとハーネスの共進化は発表が示す開発方針であり、製品で自己改善の循環が継続稼働していることは、この比較からは確認できない。 [発表と評価の注記](https://sakana.ai/sakana-code-release/#Japanese) · [MASSの研究](https://sakana.ai/mass/)

## 出典と確認範囲

- Sakana AI、[「Sakana CodeとFugu Max v2：モデルとハーネスの共進化へ」](https://sakana.ai/sakana-code-release/#Japanese)、2026-12-15。両言語の本文と比較表・注記を読み、2026-12-15 JSTに[公開リポジトリとライセンス](https://github.com/SakanaAI/SakanaCode)、[ユーザーガイド](https://github.com/SakanaAI/SakanaCode/blob/main/docs/USER_GUIDE_JA.md)、[料金表](https://console.sakana.ai/pricing)を照合した。ソフトウェアやAPIの実行とベンチマークの追試は行っていない。Windows対応は予告されているが、時期は未公表。

## 関連ノート

- [Sakana Fuguのオーケストレーション報告](../llm-infrastructure/2026-fugu-orchestration-report-review.ja.md)

[テーマ索引](README.ja.md) | [読書・活用一覧](../../docs/reading-list.ja.md)
