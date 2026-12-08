**日本語** | [English](2026-aws-outposts-stateful-firewall-ecmp.md)

# AWS OutpostsのECMPとステートフルファイアウォールのセッション管理

## 概要

- AWSが示すのは、Outpostsラックのローカルゲートウェイが等コストのBGP経路を2本使う構成。ECMPで往路と復路が別のリンクを通り、セッション状態をインターフェースやゾーンにひも付けるファイアウォールが戻りパケットを破棄することがある。回線やBGPが正常でも起きる。
- 平常時は両リンクを等コストでアクティブにする。AWSのガイドでは、ネットワーク機器の保守時にトラフィックを退避するには、顧客側が同じプレフィックスを同じ属性で広告する必要がある。片側を常時待機にすると症状は消えても保守に支障が出る。
- AWSは検査を維持する方法として、2本のインターフェース間で状態を照合できる単体機、非対称フローに対応する状態同期型クラスタ、Outposts側だけでECMPを行いファイアウォール側には対称な経路を見せる冗長ルーティング層を挙げている。

## 実務向け6行

- 問題の通信がローカルゲートウェイを通ることを確認する。記事はDirect VPC routingと顧客所有IP（CoIP）の両方を対象とする。
- 正常なフローと失敗するフローで往路・復路のインターフェースを比べ、パケットキャプチャとファイアウォールのセッション・破棄ログを照合する。
- 普段はBGP広告を等価に保つ。片側への経路退避は保守時に限り、常時片系で運用しない。
- 同一ゾーンや状態同期クラスタを採用する場合は、機種・バージョンごとにNATや利用中の検査機能も含めて対応を確認する。
- ルーティング層を挟む場合は、ルーター切替後もファイアウォール側で経路の対称性が保たれ、単一障害点が増えないことを確かめる。
- 計画保守の範囲で回線・ファイアウォールの切替を試し、長時間セッションとステートフル検査がどうなるかを確認する。

## 書誌・確認範囲

- 2026-12-09 JSTにAWSの記事が説明する構成例をユーザーガイドと高可用性ホワイトペーパーに照合。実機でのパケット取得、セッション切断の再現、機種別の切替検証は未実施。
- [AWS Compute Blog英語版、2026-12-07](https://aws.amazon.com/blogs/compute/keeping-aws-outposts-and-your-stateful-firewall-on-the-same-page/)と[共有された日本向けURL](https://aws.amazon.com/jp/blogs/compute/keeping-aws-outposts-and-your-stateful-firewall-on-the-same-page/)。
- [Outpostsのローカルネットワーク接続ガイド](https://docs.aws.amazon.com/outposts/latest/userguide/local-rack.html)と[高可用性ホワイトペーパーの接続構成](https://docs.aws.amazon.com/whitepapers/latest/aws-outposts-high-availability-design/network-attachment.html)。

## 資料の読み方

症状は、フロー単位の経路選択とファイアウォールがセッション状態を照合する方法がかみ合わない場合に説明できる。2本目の回線自体の故障や全機種での再現を示す事例ではなく、提案構成で切替中も全セッションが無停止とは確認されていない。
