**日本語** | [English](2026-artex-defensive-observations.md)

# ARTEXの悪用報告で確認できたことと防御側の検証

## 概要

ARTEXは外部の言語モデルを使ってペネトレーションテストの一部を自動化する基盤。CERT-EUとMandiantは、実際の侵害での利用を観測したと報告している。確認できるのは個々の事案での利用。共有されたマニュアルの表紙には2026年12月とあるが、この日付から事案で使われたソフトウェアの版は特定できない。[CERT-EUの注意喚起](https://www.cert.europa.eu/blog/from-penetration-testing-to-cyber-threat-beware-of-artex)・[GTIGとMandiantの報告](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks?hl=en)

## 実務向け6行

1. 取引先ポータル、従業員向けアプリのバックエンド、旧システムを含めて、インターネット公開資産を棚卸しする。資産ごとに担当と修正期限を決め、管理画面へのアクセスは信頼できる経路に限定する。[CERT-EUの注意喚起](https://www.cert.europa.eu/blog/from-penetration-testing-to-cyber-threat-beware-of-artex)
2. 外部アプリへの権限付与とサービスプリンシパルの活動を確認し、資格情報の追加や権限の変更も追う。ConnectWiseの事案でMicrosoftが報告した2,250超はサインイン試行が及んだテナント数。インシデント記録では、試行と侵害確認を別項目にする。[Microsoftの10月の調査](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/)・[FBIの12月の注意喚起](https://www.ic3.gov/PSA/2026/PSA261205)
3. サインイン、API、データアクセス、通信のログを突き合わせる。IDとワークロードごとに平常時の基準を作り、アクセス量の変化と見慣れない外向き通信先を一緒に調べる。[Mandiantの防御ガイド](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks?hl=en)
4. 過去の侵害指標を使って遮断する前に、自組織の直近のログと照合する。FBIはクラウド上のIPアドレスが再割り当てされ得ると指摘している。対応の根拠となった時刻、活動、裏付けを記録する。[FBIの12月の注意喚起](https://www.ic3.gov/PSA/2026/PSA261205)
5. 資格情報の失効とワークロードの隔離を訓練する。可能な箇所では有効期間が短く、用途を絞った資格情報を使う。緊急の封じ込めと並行し、IDやアプリの証跡を保全する。[FBIの12月の注意喚起](https://www.ic3.gov/PSA/2026/PSA261205)
6. エージェントの操作範囲を実行環境とネットワークが強制できるか確かめる。CERT-EUが調べたARTEXの範囲制御はルールとモデルの挙動に依存していた。自組織のエージェントでは、接続やアクセスが制限された宛先・資産への拒否を無害なテストで確かめる。[CERT-EUの注意喚起](https://www.cert.europa.eu/blog/from-penetration-testing-to-cyber-threat-beware-of-artex)

## 出典と確認範囲

- 2026年12月17日JSTに、共有された77ページのARTEXマニュアルの表紙を確認した。表紙の記載はVersion 2.2、2026年12月。事案と防御策は公開資料で確認した。
- [FBIの11月13日の警報](https://www.ic3.gov/CSA/2026/261113.pdf)と[12月5日の更新](https://www.ic3.gov/PSA/2026/PSA261205)を、上記のCERT-EU、Microsoft、Mandiantの公開報告と照合した。11月の警報には同じ調査への参照があり、同一事案について独立した観測が増えたとは数えられない。
- マニュアルがどのフォークに対応するか、通常の成功率、人の介入量は公開資料から確認できなかった。ARTEXの実行や事案の再現は行っていない。

関連ノートとして、[クラウドのアカウント乗っ取り対策](2026-google-cloud-account-takeover-hardening.ja.md)と[AIエージェントのセキュリティ参照アーキテクチャ](2026-microsoft-mcra-december.ja.md)を参照。

[テーマ索引](README.ja.md)
