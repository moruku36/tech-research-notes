**日本語** | [English](2026-spinel-extreme-vibe-coding.md)

# SpinelのAIによる開発運用とCRubyを使った検証

## 概要

エンジニアtypeの2026年12月16日付記事は、RubyWorld Conferenceでのまつもとゆきひろ氏の基調講演を再構成したもの。Rubyの対応範囲をCに変換するAOTコンパイラSpinelの実装と定型的な変更処理をAIに任せたという。既存テスト、コンパイル時間、生成したプログラムの実行速度を確認し、条件を満たせばAIがコミットとpushを行う運用を説明している。設計方針、互換性の範囲、性能上の優先順位は引き続き保守担当者が判断する。公開リポジトリにはCRubyとの比較テスト、push前のゲート、CIの統合テストが記載されている。[記事](https://type.jp/et/feature/32323/)・[Spinel README](https://github.com/matz/spinel/blob/bf968c4cde7a58aef74f00eac9dbcbf32743e9b0/README.md)

## 実務向け6行

1. 投稿と処理完了を分けて数える。講演では公開後8カ月で147人からIssueとPRが計約1万2,000件、最多日で計520件。滞留時間、クローズ数、マージ数、差し戻し数も記録すると、保守の負荷を追える。
2. 変更対象から独立した参照実装と挙動を比較する。Spinelは対応範囲内のプログラムでCRubyを正解の参照先にする。意図的な差異を記録し、比較先のバージョンを固定する。
3. 判定基準を検査対象の変更から保護する。まつもと氏はテスト追加を許可し、既存の期待値の変更やスキップを禁じると説明した。既存の期待値や性能閾値は、変更の実装とは別に管理する。
4. コンパイル時間と生成プログラムの実行速度を別々に測る。同じツールチェーン、機材、入力で変更前後を比較する。公開CIには一部のジョブでベンチマークとOptcarrotを使う統合テストがある。[CI設定](https://github.com/matz/spinel/blob/bf968c4cde7a58aef74f00eac9dbcbf32743e9b0/.github/workflows/ci.yml)
5. 対応範囲や優先順位を変える提案は保守担当者に戻す。メモリ削減と実行速度の低下が同時に起こる変更は、機能テストに合格しても製品判断が要る。[互換性の制約](https://github.com/matz/spinel/blob/bf968c4cde7a58aef74f00eac9dbcbf32743e9b0/docs/limitations.md)
6. 自動レビューの結果を記録する。AIが修正できた件数、人の判断が必要だった件数、マージ後に見つかった回帰を追い、運用ルールの見直しと自動化率の測定に使う。

## 出典と確認範囲

- 2026年12月17日JSTに[エンジニアtypeの記事](https://type.jp/et/feature/32323/)の全文を確認した。[主催者の講演ページ](https://2026.rubyworld-conf.org/ja/program/sessions/session-06/)で12月4日の基調講演と登壇者を照合した。確認時点で同ページに講演資料と動画の掲載はなかった。
- Spinelの公開リポジトリは、参照コミットの[README](https://github.com/matz/spinel/blob/bf968c4cde7a58aef74f00eac9dbcbf32743e9b0/README.md)、[CI設定](https://github.com/matz/spinel/blob/bf968c4cde7a58aef74f00eac9dbcbf32743e9b0/.github/workflows/ci.yml)、[互換性の制約](https://github.com/matz/spinel/blob/bf968c4cde7a58aef74f00eac9dbcbf32743e9b0/docs/limitations.md)を確認した。ビルドとベンチマークの実行は未確認。
- 投稿件数、約1時間ごとの巡回、人の介入なしに進められる機械的な作業が約9割という見立ては講演での説明による。記事にはこの割合の測り方は示されていない。巡回や自動pushの設定、実際の処理件数、マージ後の不具合率は未確認。公開されている検査の評価範囲は、テストで実行されたプログラムとその条件に限られる。

関連資料として、[マルチエージェントの開発で使う独立検査](2026-google-cloud-multi-agent-coding-guardrails.ja.md)と、[カミナシがAI導入後の開発をどう測るか](2026-kaminashi-ai-productivity-dashboard.ja.md)を参照。

[テーマ索引](README.ja.md)
