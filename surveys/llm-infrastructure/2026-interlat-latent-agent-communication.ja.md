**日本語** | [English](2026-interlat-latent-agent-communication.md)

# Interlat──潜在表現の通信で何が速くなったか

## 概要

- **方式。** Interlatでは、2つの言語モデルエージェントがモデル内部の数値表現を交換する。研究者が通信のインターフェースを設計し、主に対話的な計画課題ALFWorldと数理推論課題MATHで評価した。 [ACL会議録](https://aclanthology.org/2026.acl-long.1248/)
- **生成時間。** ALFWorldでQwen2.5-7Bを使った比較では、表3のメッセージ生成時間は全長で9.19秒、圧縮学習なしの8ステップで0.39秒で、比は約24倍だった。圧縮学習と軽量ブリッジを使った8ステップの構成では0.20秒だった。いずれもメッセージの生成区間を測っている。 [§5.2・表3](https://aclanthology.org/2026.acl-long.1248.pdf#page=7) · [筆頭著者の解説](https://xiaodu-flying.github.io/posts/interlat/)
- **タスク成功率。** 同じALFWorld比較の既見・未見タスクで、全長は70.48%・65.42%、圧縮学習なしの8ステップは64.00%・57.46%、圧縮学習ありの8ステップは66.43%・60.45%だった。8ステップで生じた成功率の低下は、圧縮学習により一部回復した。 [表3](https://aclanthology.org/2026.acl-long.1248.pdf#page=7)

## 実務向け6行

- 全長のメッセージを比較基準として定義し、時間の比較にもタスク成功率を添える。
- メッセージ生成時間とワークフロー全体の所要時間を個別に記録する。
- メッセージ短縮による費用削減を見積もる前に、転送量とメモリ使用量を測る。
- 性能の許容水準を決める際は、既見タスクと未見タスクの結果を分けて見る。
- 適用を検討する実行環境でモデル内部の表現を取得できるか確かめる。
- メッセージが直接読めないときに、運用担当者が障害を調べ、実行された操作を検証できるか評価する。

## 未確認点

主な結果はモデル内部を参照できる制御されたベンチマークから得られた。他のモデルの組み合わせや複数のエージェント配置についても限定的な実験がある。ネットワーク転送やツール実行を伴う本番、長時間の協調作業での効果は未確認である。論文が測ったのはタスクの性能と所要時間で、潜在メッセージの監視やデバッグは課題として残る。 [ACL論文 §7](https://aclanthology.org/2026.acl-long.1248.pdf#page=10)

## 出典と確認範囲

- Zhuoyun Duほか、[*Enabling Agents to Communicate Entirely in Latent Space*](https://aclanthology.org/2026.acl-long.1248/)、ACL 2026、27106–27129ページ。2026-12-14 JSTに会議録の書誌情報、本文§5.2・表3・§7を確認し、[arXiv本文](https://arxiv.org/html/2511.09149)と[筆頭著者の解説](https://xiaodu-flying.github.io/posts/interlat/)を照合した。ベンチマークの追試は行っていない。

## 関連ノート

- [Forbes JAPANが報じたニューラリーズとMicrosoftのAI監督提案](../agent-safety/2026-forbes-neuralese-agent-oversight.ja.md)
- [Google Cloudのエージェント配置3方式とAX v0.4の実証範囲](2026-google-cloud-agent-topologies.ja.md)

[テーマ索引](README.ja.md) | [読書・活用一覧](../../docs/reading-list.ja.md)
