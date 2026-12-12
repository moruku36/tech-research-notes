**日本語** | [English](2026-google-cloud-multi-agent-coding-guardrails.md)

# Google Cloudのマルチエージェント開発ガードレールと実験条件

## 概要

Google Cloudの2026年12月12日付記事は、マルチエージェント開発で独立した検査、レビューの役割、タスク調整、外部に保存した記憶を試した実験報告。技術報告では複数の実験で延べ1,300回超を採点した。実装側のテストと非公開の合否基準で結果が異なった点と、複数対策を重ねた構成での成績が実務上の焦点になる。

## 実務向け6行

1. 受け入れテストの管理を実装担当から独立させる。初期の48回の試験では、自作テストに通った37回のうち27回が非公開の合否基準で不合格だった。基準は実装エージェントの作業コンテキストから分離する。
2. ミューテーションテストの結果を実装ループに返す。6課題・4条件、計720回の試験では、テストが検出できなかったコード変異を最大2回修正させ、別に確保していた変異に対するテストの穴が14%減ったと報告される（p = 0.008）。効果量を使う前に代表的な課題で確かめる。
3. 修正件数に加えて見逃しも測る。設計レビューが指摘した149要件はすべて修正された。指摘されなかった要件の失敗率は6.8%、設計レビューなしでは5.1%と報告された。レビュー追加後も独立した合否判定を維持する。
4. 作業の所有者と調整役を明示する。作業環境を分け、依存関係を組み直せる担当者と中央のマージ判定を置く。複数モデルを使う場合は見逃しが重なるかも評価する。
5. 守るべき制約をプロンプトの外に保存する。技術報告の最終条件S5は異なる役割の20ワーカー枠と、それまでの対策に追加した構造化メモリを併用し、非公開チェック255件中255件に合格、仕込み不具合12件中12件を検出した。この成績は対策を組み合わせた実験条件で得られたもの。
6. 対照条件を固定し、失敗を種類ごとに記録する。対照実験では自己完結したPythonリポジトリと限られた種類の仕込み不具合を使った。著者らはSWE-benchでの広い再現と、ホスト側の採点器の隔離を今後の課題に挙げる。

## 出典と確認範囲

- [Google Cloud記事](https://cloud.google.com/blog/topics/developers-practitioners/designing-better-loops-how-to-build-reliable-guardrails-for-multi-agent-coding?hl=en)。著者はJoe Shirey、Amanda Fitch、共同執筆はJason Davenport、Wei Hsia。
- [確認した版の技術報告](https://github.com/GoogleCloudLabs/swarm-coordinator/blob/8dee9b35eb816a69e6ff4e0f49e8218d931f49d7/docs/technical-report/README.md)と[実験用プラグインの公開リポジトリ](https://github.com/GoogleCloudLabs/swarm-coordinator)。2026年12月13日JSTに記事、初期試験、720回試験、S0〜S5の比較表、READMEを確認。実行による再現と、報告値を別条件に適用できるかは未検証。

関連：[Unhobbling agent harnesses](2026-anthropic-unhobbling-agent-harnesses.ja.md)はコーディングエージェントの挙動に影響する実行環境の設計を扱う。

[テーマ索引](README.ja.md)
