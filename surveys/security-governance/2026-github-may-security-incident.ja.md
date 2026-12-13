**日本語** | [English](2026-github-may-security-incident.md)

# GitHubの2026年5月インシデント──流出範囲と対策の進捗

## 概要

- GitHubによると、5月18日にVS Code拡張機能Nx Consoleの改ざん版（18.95.0）への自動更新により、従業員端末のGitHub CLI用OAuthトークンが流出した。12月10日の続報で、複製されたGitHub社内リポジトリの推計を約3,800件から約4,300件に改訂した。別の集計として、社内11リポジトリで不正なActions実行が確認された。GitHubは5月23日時点で封じ込めたと判断している。 [12月の続報](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#summary) · [5月の初報](https://blog.github.com/security/investigating-unauthorized-access-to-githubs-internal-repositories/) · [Nxの勧告](https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w)
- GitHubの調査では、顧客のEnterprise、組織、リポジトリや、そこに置かれたデータへのアクセスを示す証拠は見つからなかった。第三者が複製対象の社内リポジトリを調べた結果、アカウント設定、サポート、運用管理、構成情報などに顧客提供情報があり、一部に氏名や業務上の連絡先が含まれていた。GitHubは12月10日に該当するEnterprise顧客へ個別に通知した。対象顧客数やアカウントごとの調査結果は公表されていない。 [顧客への影響](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#impact-to-customers)
- 複製対象の1リポジトリには、GitHub Enterprise Server（GHES）の更新パッケージを署名する秘密鍵があった。GitHubは通常の更新サイクルを待たず署名鍵を交換し、同社が配布していたバイナリは正規のものだと説明した。GHES管理者には、新しい鍵で署名された更新を適用する前に、インスタンスの検証用公開鍵を更新するよう案内している。個別通知を受けた顧客は通知に従い、大半の顧客は対応不要とされた。Nx Console 18.95.0を導入した場合は、Nxの勧告に従い、端末から利用できた認証情報を交換する。 [顧客向け案内](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#what-you-should-do) · [GHESの鍵更新](https://blog.github.com/security/investigating-unauthorized-access-to-githubs-internal-repositories/) · [Nxの復旧手順](https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w)

## 実務向け6行

- 管理対象の開発端末で、拡張機能をIDと導入済みバージョンまで棚卸しする。
- 許可リストと自動更新を併せて設計し、端末上で有効なポリシーを確認する。
- 開発者と自動化アカウントのリポジトリ・シークレット権限を業務に必要な範囲に絞る。
- 削除され得るワークフロー出力とは別に監査証跡を保持し、露出した認証情報の特定に使う。
- 認証情報の失効・交換とリリース署名鍵の切り替えを訓練し、検証用公開鍵の配布も確認する。
- 社内リポジトリのサポート記録、設定、診断資料に顧客提供情報が残っていないか点検する。

## 出典と確認範囲

- 2026-12-13 JSTにAlexis Walesによる[12月10日の続報](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)の本文を読み、[5月20日の初報と5月26日の署名鍵更新案内](https://blog.github.com/security/investigating-unauthorized-access-to-githubs-internal-repositories/)、[Nxメンテナーの公式勧告](https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w)、Microsoftの[拡張機能の許可リスト](https://code.visualstudio.com/docs/enterprise/extensions#_configure-allowed-extensions)と[更新ポリシー](https://code.visualstudio.com/docs/enterprise/updates)を照合した。影響範囲、封じ込め日、顧客通知はGitHubの報告に基づく。調査に使われた監査ログと第三者調査の原資料は確認できていない。

## 対応と対策の進捗

GitHubによると、実行ログが削除された後も、監査記録から該当のActions実行に渡された認証情報を特定できた。該当実行に渡されたものと複製されたリポジトリにあったものは漏えい扱いとし、権限を基準に交換した。同社は従業員端末の拡張機能の許可リストと自動更新制御を適用し、約1,950件の社内リポジトリでサードパーティ製Actionsを完全なコミットSHAに固定したと報告している。異常時のトークン自動失効と、実行を削除しても調査記録を残す仕組みは、続報では対応中とされている。Microsoftの文書では、バージョンを指定した許可と自動更新をそれぞれ制御できる。許可リストだけでは、承認済み拡張機能の実行権限は制限されない。 [GitHubの対応と再発防止策](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/#how-we-responded) · [VS Codeの拡張機能管理](https://code.visualstudio.com/docs/enterprise/extensions#_configure-allowed-extensions) · [VS Codeの更新管理](https://code.visualstudio.com/docs/enterprise/updates)

## 関連ノート

[Google Cloudのアカウント乗っ取り対策](2026-google-cloud-account-takeover-hardening.ja.md)では、別の基盤で認証情報・権限・復旧をどう管理するかを扱う。
