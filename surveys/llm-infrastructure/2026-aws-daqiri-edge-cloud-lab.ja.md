**日本語** | [English](2026-aws-daqiri-edge-cloud-lab.md)

# AWSとNVIDIA DAQIRI──実験データをエッジとクラウドで処理する実証

## 概要

- 試作ではNVIDIA DAQIRIがデータを受け取り、DGX Spark上の分類器が振り分ける。クラウドへ回したデータはAWSに保存し、Amazon Bedrockのモデルで判定する。EC2のGPUでエッジ分類器を再学習し、エッジ側は配布されたモデルのチェックサムを確認して適用する。実演に使った測定機器は模擬環境で、機器台帳は静的なスナップショット。機器への指令や複数機器の連携は将来構想。 [AWS記事](https://aws.amazon.com/blogs/physical-ai/edge-to-cloud-ai-for-the-autonomous-lab-with-nvidia-daqiri-and-aws/) · [サンプルREADME](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/blob/87acf9ea2fa0277bcd28cdfc07f24182d144bb67/README.md)
- 11月16日の実行では、DGX Sparkとオレゴンの `g5.xlarge` を使用した。合成スペクトル1,280件を1回につき40区間にまとめ、初回は10区間をクラウドへ回した。同じ入力列を更新後に再生すると0区間になった。公開ログではClaude Sonnet 5.5の逐次判定10件が18.825秒、A10Gでの再学習が2.391秒。約21秒はこの2工程の合計で、モデル取得時間は未計測。同じ生成器から新たに作った合成サンプルでの評価もあるが、学習に使っていない実機データでの精度は未検証。 [実行ログ](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/tree/87acf9ea2fa0277bcd28cdfc07f24182d144bb67/data/results/demo_1794883983) · [サンプルREADME](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/blob/87acf9ea2fa0277bcd28cdfc07f24182d144bb67/README.md)
- 約200 Gb/sはDGX Sparkを1台使い、2リンクをケーブルで折り返した別の受信試験の値。ペイロード8,000バイト、30秒の試験で、回線上201.7 Gb/s、アプリケーション到達199.2 Gb/s、約9,270万パケットの送受信カウンターは一致した。別のエッジ処理試験では、合成データを速度ごとに15秒流し、最適化したCNN経路で区間の欠落なく処理できたのは1.5 Gb/sまで。どちらの速度試験にもクラウド処理は含まれない。 [AWSの折り返し試験ログ](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/blob/87acf9ea2fa0277bcd28cdfc07f24182d144bb67/data/results/spark/wire_loopback/20261106T194324Z-dual-link/SUMMARY.txt) · [エッジ処理試験](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/blob/87acf9ea2fa0277bcd28cdfc07f24182d144bb67/README.md#our-edge-pipeline-over-the-same-cable) · [NVIDIAの計測](https://nvidia.github.io/daqiri/benchmarks/performance-dgx-spark/)

## 実務向け6行

- データ受信、エッジ判定、クラウド処理の所要時間と処理量をそれぞれ計測する。
- 受信速度と併せて、検出率、見逃し、クラウドへの転送件数を追う。
- 更新は学習に使っていないデータで評価し、エッジで処理した観測も一部保管する。
- 不確かなラベルを学習データに入れる前に確認へ回す。
- 切り替え前に対象業務のデータでモデルの品質を確認し、正常な旧版を保持する。
- 無人運用の前に、滞留や通信断が起きたときの全体遅延と復旧を測る。

## 出典と確認範囲

- Todd Fortierほか、[*Edge-to-cloud AI for the autonomous lab with NVIDIA DAQIRI and AWS*](https://aws.amazon.com/blogs/physical-ai/edge-to-cloud-ai-for-the-autonomous-lab-with-nvidia-daqiri-and-aws/)、AWS Physical AI Blog、2026-12-11。2026-12-14 JSTに本文を確認。[指定の日本向けURL](https://aws.amazon.com/jp/blogs/physical-ai/edge-to-cloud-ai-for-the-autonomous-lab-with-nvidia-daqiri-and-aws/)でも本文は英語で表示された。
- 版を固定した[サンプルREADME](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/blob/87acf9ea2fa0277bcd28cdfc07f24182d144bb67/README.md)、[11月16日の実行概要](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/tree/87acf9ea2fa0277bcd28cdfc07f24182d144bb67/data/results/demo_1794883983)、[NVIDIAのDGX Spark性能報告](https://nvidia.github.io/daqiri/benchmarks/performance-dgx-spark/)を照合した。数値は提供元の報告と公開ログに基づく。再実行は行っておらず、本番精度、長時間運転、クラウドを含む一連の処理の最大速度は独立して確認していない。チェックサムは公開された値と受信したファイルの一致を確認するもので、科学的な妥当性やモデルの採否は別途検証が必要。 [AWS記事](https://aws.amazon.com/blogs/physical-ai/edge-to-cloud-ai-for-the-autonomous-lab-with-nvidia-daqiri-and-aws/)

## 関連ノート

[Google Cloudのエージェント配置3方式](2026-google-cloud-agent-topologies.ja.md)では、実行と独立した検証をどの信頼境界に置くかを扱う。
