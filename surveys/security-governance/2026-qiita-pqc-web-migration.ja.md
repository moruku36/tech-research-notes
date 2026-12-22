**日本語** | [English](2026-qiita-pqc-web-migration.md)

# Web開発者の耐量子暗号移行と証明書の期限

## 概要

[ぽんぬ氏のQiita記事](https://qiita.com/MURAMASA2470/items/d4bf577cf20674fa222f)は、Web開発者が証明書、受信・送信のTLS、SSH、暗号資産の台帳を点検する順序を提案する。[Google Cloud CISOの年末総括](2026-google-cloud-ciso-security-lessons.ja.md)で扱った棚卸しを、個々の接続に落とし込む例として読める。証明書で相手を認証する仕組みと、接続時に鍵を合意する仕組みは別々に確認する。

### 証明書の期限と対象

- **2027年2月23日**　[Microsoftの告知](https://raw.githubusercontent.com/TrustedRootProgram/Program-Requirements/main/Announcements.md)では、Windowsで同社の信頼プログラムに含まれるECDSA P-256のルート証明書への信頼を解除する予定。
- **2027年3月15日**　[Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)と[Edge](https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/)は、ルートまたは中間認証局の鍵にECDSA P-256を使うチェーンの信頼を停止する予定。Edgeの対象にはWebView2も含まれる。ChromeはChrome Root Storeに至るチェーンを対象とし、ローカルで信頼した私設PKIを今回の対象から除く。サーバー証明書自身の鍵がP-256というだけではこの条件に該当しない。両社はサーバー鍵の移行も推奨している。
- **同じ3月15日**　[Firefox](https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/Hz2eddjL68c)は公開TLSチェーンを対象とし、[Apple](https://github.com/apple/apple-root-program/commit/cd39a393402bfaab4c14a982fffab7a03e223b62)はApple Root Programで対象となるCA証明書をすべての信頼用途でブロックする予定。

Mozillaの公開記録にある[Amazon](https://bugzilla.mozilla.org/show_bug.cgi?id=2104139)の通知によると、ACM管理の公開証明書は2027年1月6日からECDSA P-256の新規要求をP-384に切り替え、2月3日から既存のP-256証明書をP-384で再発行し始める予定。

### 鍵交換の確認

[AWSのALB仕様](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html)では、HTTPSリスナー作成時にポリシーを省略すると、コンソールでは `ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09`、CLI・CloudFormation・CDKなどでは `ELBSecurityPolicy-2016-08` が既定。前者でもTLS 1.2接続は従来方式になる。ハイブリッド鍵交換にはTLS 1.3と対応クライアントが必要で、接続ログの第5項目がTLSバージョン、第13項目が鍵交換方式を示す。

[OpenSSH](https://www.openssh.org/pq.html)は9.0から耐量子ハイブリッド鍵交換を既定で提供し、9.9で `mlkem768x25519-sha256` を追加、10.0で同方式を優先するようにした。記事の10.0推奨は、耐量子対応が始まった版とは区別できる。

## 実務向け6行

1. 証明書の台帳にサービス名、管理者、ルートと中間認証局の鍵種別を記録する。
2. 対象チェーンは発行元に代替を依頼し、配備後に利用者のOSとブラウザで確認する。
3. ALBの現行ポリシーを調べ、構成管理コードにも選択したポリシーを明記する。
4. 受信側の接続ログと、外部APIに接続するランタイムの通信結果を別々に確認する。
5. SSHではクライアントとサーバー双方の対応方式、設定、実際の合意結果を照合する。
6. 台帳に移行担当者、期限、確認日、未対応クライアントの扱いを残す。

## 出典と確認範囲

2026年12月22日JSTに追加。12月21日の記事本文を上記の公式文書と告知に照らして確認した。証明書の交換、ALBの設定変更、実通信の検証は未実施。

[テーマ索引](README.ja.md)
