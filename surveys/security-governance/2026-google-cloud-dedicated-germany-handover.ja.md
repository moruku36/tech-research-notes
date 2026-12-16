**日本語** | [English](2026-google-cloud-dedicated-germany-handover.md)

# ドイツのGoogle Cloud DedicatedとThalesへの運用移管

## 概要

Google Cloudは2026年12月16日、ベルリン・ブランデンブルクの専用環境が早期アクセスと運用移管の段階に入ったと発表した。S3NSブランドで運営するThales Secure Cloud Deutschland GmbHへ管理を引き継ぎ、顧客は同社とドイツ法の下で契約する計画。5月発表では2026年末までの一般提供を目標としていたが、12月のGoogle発表では2027年になった。Reutersが引用したThalesの説明では、本格商用運用は2027年第1四半期の見込み。[12月の発表](https://cloud.google.com/blog/products/identity-security/advancing-sovereign-hyperscaler-innovation-in-germany)・[5月の発表](https://www.googlecloudpresscorner.com/2026-05-20-Thales-Announces-Strategic-Partnership-with-Google-Cloud-to-Launch-a-New-Sovereign-Cloud-in-Germany)・[Reuters報道](https://live.euronext.com/en/financial-news/french-defence-firm-thales-launches-german-cloud-platform)

## 実務向け6行

1. 早期アクセス、運用移管完了、一般提供を別々に追う。Thalesの説明では、2027年第1四半期に予定する技術・組織面の対策完了後に、Googleからの施設・システム・管理レベルのアクセスがなくなる。[Googleの発表](https://cloud.google.com/blog/products/identity-security/advancing-sovereign-hyperscaler-innovation-in-germany)・[Reuters報道](https://live.euronext.com/en/financial-news/french-defence-firm-thales-launches-german-cloud-platform)
2. 施設の管理者、システム管理権限、鍵の保有者、変更の承認者を証跡で確認する。GoogleはThalesが暗号学的な信頼の起点、境界制御、継続的なアクセス監査を検証すると説明している。契約主体に加え、障害時と復旧時の担当範囲も確認する。[Googleの発表](https://cloud.google.com/blog/products/identity-security/advancing-sovereign-hyperscaler-innovation-in-germany)
3. C3Aへの整合とC5の保証報告書を別々に確認する。ドイツ連邦情報セキュリティ庁（BSI）は、C3Aを利用目的ごとのリスクに応じたクラウド自律性の評価基準、C5をクラウドのセキュリティ基準と説明する。Google発表ではC3Aに整合し、C5の保証取得に向けて作業中。報告書が出たら対象期間とサービス範囲を照合する。[BSI報告書 p. 38](https://bsi-lagebericht.de/system/files/download/2026-11/Die%20Lage%20der%20IT-Sicherheit%20in%20Deutschland%202026_komplett_201126.pdf#page=38)・[Googleの発表](https://cloud.google.com/blog/products/identity-security/advancing-sovereign-hyperscaler-innovation-in-germany)
4. 移行する処理ごとに利用できるサービスとAPIを確認する。GKE Autopilot、BigQuery、Cloud Run、Cloud SQL、Dataproc、Cloud Composer、GPU、Gemmaなどは開始時の提供計画にあり、Geminiプラットフォームは今後の計画。APIの互換性は対応サービスが対象。[Googleの発表](https://cloud.google.com/blog/products/identity-security/advancing-sovereign-hyperscaler-innovation-in-germany)
5. 稼働時の通信と導入時の外部依存を分けて調べる。医療保険の構成例はBigQuery MLとローカルGemmaを組み合わせる。READMEではモデルの取得後に推論を環境内で行い、標準の導入手順ではHugging Faceからモデルを取得する。モデルやイメージの持ち込み経路と外部通信制御を確認する。[確認した版のデモREADME](https://github.com/GoogleCloudPlatform/google-cloud-dedicated-demos/blob/11e443266834bcd6a886e44b7438aa02125d4853/solutions/health-insurance/README.md)
6. 医療保険のデモは構成検証の参考にする。データは架空で、READMEは本番利用に向けた監査を受けていない概念実証と明記している。本番への適用は、実際のデータ経路、アクセス制御、復旧動作を検証して判断する。[確認した版のデモREADME](https://github.com/GoogleCloudPlatform/google-cloud-dedicated-demos/blob/11e443266834bcd6a886e44b7438aa02125d4853/solutions/health-insurance/README.md)

## 出典と確認範囲

- 2026年12月17日JSTに[Google Cloudの12月発表](https://cloud.google.com/blog/products/identity-security/advancing-sovereign-hyperscaler-innovation-in-germany)の本文を読み、[5月の発表](https://www.googlecloudpresscorner.com/2026-05-20-Thales-Announces-Strategic-Partnership-with-Google-Cloud-to-Launch-a-New-Sovereign-Cloud-in-Germany)と[Thalesの説明を引用したReuters報道](https://live.euronext.com/en/financial-news/french-defence-firm-thales-launches-german-cloud-platform)で時期を照合した。[BSI報告書](https://bsi-lagebericht.de/system/files/download/2026-11/Die%20Lage%20der%20IT-Sicherheit%20in%20Deutschland%202026_komplett_201126.pdf#page=38)と[デモREADME](https://github.com/GoogleCloudPlatform/google-cloud-dedicated-demos/blob/11e443266834bcd6a886e44b7438aa02125d4853/solutions/health-insurance/README.md)も確認した。
- 移管の完了、ドイツのサービスを対象とした保証報告書、実際のネットワーク経路とセキュリティ制御は未確認。デモはデプロイしていない。

関連資料として、[Google Cloudの欧州向けソブリンAIの選択肢とフランスのPREMI3NS](2026-google-cloud-sovereign-ai-europe.ja.md)を参照。

[テーマ索引](README.ja.md)
