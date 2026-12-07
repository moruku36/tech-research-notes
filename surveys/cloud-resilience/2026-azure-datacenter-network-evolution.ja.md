**日本語** | [English](2026-azure-datacenter-network-evolution.md)

# Azureデータセンター網の進化と障害の境界

## 概要

- Junya Yamaguchiの個人解説は、Azureのネットワークを、利用者の接続口と広域網からラック、ホスト、ストレージ通信までたどる。
- 引用元が示す変化は層ごとに異なる。OneWANは広域網を統合し、Dual-ToRはラックの接続を冗長化し、ホストやスイッチのオフロードはそれぞれ異なる処理をハードウェアに移した。
- 公開された設計や導入報告であり、全リージョンの現行構成一覧でも、個別アプリの可用性保証でもない。

## 実務向け6行

- 性能や障害を調べるときは、利用者の接続、広域網、ゾーン、ラック、ホスト、ストレージの経路を分けて描く。
- 対象リージョン・サービス・SKUのゾーン対応を確認する。ゾーン障害時のトラフィック、複製、切り替えはアプリ側でも確かめる。
- 経路が複数あることと障害要因が独立していることを区別し、片系喪失後に残る容量と依存先を試す。
- ホストのオフロードを評価するときは、新規接続数や初回パケット遅延と、接続確立後のスループットを分けて測る。
- RoCEv2を使うときは、遅延・処理量だけでなく、輻輳とフロー制御の一時停止も監視する。
- 論文の構成や計測値は対象環境に限って読み、サービス仕様と自分の負荷での計測を別に確認する。

## 一次資料で確認したこと

| 層 | 確認した内容 |
| --- | --- |
| 接続口・広域網・ゾーン | ExpressRouteはプライベート接続の選択肢。OneWANの論文は、インターネット側のCOREとデータセンター間のSWANをソフトウェア制御の広域網に統合したと説明する。Microsoft Learnでは東日本・西日本とも各3ゾーンだが、リージョンのゾーン数と個別サービスや配備が使うゾーン数は別。 |
| ラック接続と負荷分散 | MicrosoftのDual-ToR解説は、サーバーのNICを増やさず、スマートケーブルでラック上部スイッチへの経路を冗長化する構成を示す。Anantaは別の設計で、分散データプレーンと直接応答（DSR）を持つスケールアウト型L4負荷分散。 |
| ホストネットワーク | VFPはVMのネットワークポリシーを評価し、AccelNetは評価結果をキャッシュして接続確立済みの通信を高速化する。ROEの論文では、新規接続を含む例外パケットの大半をFPGAで処理し、まれな例外は引き続きVFPが処理する。ROEは既存の高速経路を置き換えるのではなく補う。 |
| スイッチとストレージ通信 | SONiC DASH SmartSwitchは、状態を持つネットワーク機能のためにNPUとDPUを1台のT1スイッチにまとめる。RoCEv2向けのDCQCN論文は輻輳制御を扱い、別の運用報告は優先度別フロー制御で生じた障害とその対処を示す。 |

## 出典・確認範囲

- 2026-12-07 JSTにZenn本文、章立て、動画のメタデータを確認。記事の公開日は2026-12-05で、内容は著者個人の見解。字幕本文は取得できず、ナレーションと映像の内容は未確認。
- Microsoft Learnの該当箇所、論文の要旨と本文の一部を照合した。ROEは序論と図1の説明を確認。拠点ごとの最新導入状況、実際の経路、実環境での性能は検証していない。
- [Zennの記事](https://zenn.dev/openjny/articles/157831dd3e5733) · [解説動画](https://www.youtube.com/watch?v=tk2e0NxDriU)
- [グローバル網](https://learn.microsoft.com/ja-jp/azure/networking/microsoft-global-network) · [ExpressRoute](https://learn.microsoft.com/ja-jp/azure/expressroute/expressroute-introduction) · [可用性ゾーン](https://learn.microsoft.com/ja-jp/azure/reliability/availability-zones-overview) · [OneWAN（NSDI 2023）](https://www.usenix.org/conference/nsdi23/presentation/krishnaswamy)
- [Dual-ToR](https://azure.microsoft.com/en-us/blog/sonic-opens-more-opportunities-for-network-innovation/) · [Ananta（SIGCOMM 2013）](https://conferences.sigcomm.org/sigcomm/2013/papers/sigcomm/p207.pdf) · [VFP（NSDI 2017）](https://www.microsoft.com/en-us/research/publication/vfp-virtual-switch-platform-host-sdn-public-cloud/) · [AccelNet（NSDI 2018）](https://www.microsoft.com/en-us/research/publication/azure-accelerated-networking-smartnics-public-cloud/)
- [ROE（SIGCOMM 2026）](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/07/Rules_Offload_Engine_SIGCOMM_2026.pdf) · [SONiC DASH SmartSwitch（NSDI 2026）](https://www.usenix.org/conference/nsdi26/presentation/wu-shaofeng) · [DCQCN](https://www.microsoft.com/en-us/research/publication/congestion-control-for-large-scale-rdma-deployments/) · [RoCEv2の運用報告](https://www.microsoft.com/en-us/research/publication/rdma-commodity-ethernet-scale/)

## 関連ノート

[通常のデプロイでフェイルオーバーを使う](2026-cane-failover-in-regular-operations.ja.md)
