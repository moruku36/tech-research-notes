**日本語** | [English](2026-google-cloud-december-ai-infrastructure.md)

# Google Cloudの12月のAI基盤更新とGKEの100万環境起動試験

## 概要

[Google Cloudの12月22日付月報](https://cloud.google.com/blog/topics/ai-infrastructure/whats-new-in-ai-infrastructure-this-month?hl=en)は、サポート依頼なしでのGKEの5,000ノードへの拡張、Rayの画面でのPod退避やメモリ不足の確認、LiteRTのPC向け高速化を紹介した。Agent Gatewayによるクラスタへの入口と外部向け通信の制御はプレビュー、クラスタ内部のサイドカー不要の制御は参加制限付きだった。

### 28秒に含まれるもの

[Googleの計測記事](https://cloud.google.com/blog/topics/ai-infrastructure/scaling-agent-substrate-on-gke-1m-rl-sandboxes-in-28s)によると、Agent SubstrateはPodの上で個々の環境のライフサイクルを管理する。単一GKEクラスタで100万サンドボックスを28秒未満で一斉起動した試験ではDBに一時設定を使った。

別の試験では628台のVMで状態を永続化し、複数ターンの強化学習を模擬した。36,840種類のイメージから計55 TBを必要に応じて読み込み、初回命令までの時間はコールド起動でP95が0.68秒、P99が1.47秒。同一ノードでの再開はP99が0.59秒だった。Googleは657万タスクで失敗ゼロと報告した。これは学習完了までの時間やモデルの正答率を測った値ではない。

## 実務向け6行

1. 一斉起動と継続負荷の試験を分ける。
2. DBの永続化条件を記録する。
3. イメージの事前配置の有無をそろえる。
4. 最初の命令までのP95とP99を測る。
5. 同一ノードでの再開と別ノードへの復旧を分ける。
6. 実際の学習でアクセラレータの待ち時間を測る。

## 出典と確認範囲

2026-12-23 JST追加。更新型の月報の12月分と個別の計測記事を確認。追試、リージョンごとの提供状況、運用費は未確認。

[テーマ索引](README.ja.md)
