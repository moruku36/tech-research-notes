**日本語** | [English](2026-azure-sre-agent-finops-plugin.md)

# Azure SRE AgentのFinOpsプラグインで見る費用の範囲と権限

## 概要

Microsoftが2026年12月18日に紹介した `azure-finops` は、Azure SRE Agentでクラウド費用を調べるアルファ版プラグイン。18セクションを持つ日次レポートの冒頭に、節約見込み額、根拠、担当者候補を添えて今週の判断事項を並べる。例えばサブスクリプション全体の支出増が画面に出ても、その原因がエージェントの管理外なら、チャットや日次アラートの対象から外れる。[Microsoft公式記事](https://techcommunity.microsoft.com/blog/appsonazureblog/ask-your-azure-sre-agent-where-the-money-goes-the-new-finops-plugin/4583731)・[公開版1.3.0](https://github.com/Azure/sre-agent-plugins/blob/647dc2f4af5b36d5cd25717ac6a251871a456102/plugins/azure-finops/plugin.json)

## 実務向け6行

1. 画面と通知の対象を別々に確認する。ダッシュボードは管理対象のみ、選択したサブスクリプション全体、テナント全体から選ぶ。チャットの費用分析と日次の異常検知は管理対象に限られる。管理対象が空でも後二者の範囲でレポートは作れるが、異常検知タスクは作られない。[対象範囲と例外](https://github.com/Azure/sre-agent-plugins/blob/647dc2f4af5b36d5cd25717ac6a251871a456102/plugins/azure-finops/README.md#L13-L39)
2. レポートの閲覧者を先に決める。テナント全体を選ぶとルート管理グループで付与した費用閲覧権限が将来のサブスクリプションにも及ぶ。閲覧者は保存された全データを調べられるため、画面のタブや検索で部門間のアクセスを制限することはできない。[閲覧時の注意](https://github.com/Azure/sre-agent-plugins/blob/647dc2f4af5b36d5cd25717ac6a251871a456102/plugins/azure-finops/README.md#L104-L108)
3. 初期設定と日々の読み取りを分ける。インストール後にARM MCPコネクタへマネージドIDを設定し、読み取りツールだけを選ぶ。Reviewモードで `Set up FinOps for me` を実行し、不足するロールは付与権限を持つ人が対象と範囲を確認して承認する。エージェント自身のReaderと集計先のCost Management Readerが確認対象。[接続設定](https://github.com/Azure/sre-agent-plugins/blob/647dc2f4af5b36d5cd25717ac6a251871a456102/plugins/azure-finops/README.md#L41-L58)・[権限確認コード](https://github.com/Azure/sre-agent-plugins/blob/647dc2f4af5b36d5cd25717ac6a251871a456102/plugins/azure-finops/skills/finops-setup/setup.py#L311-L341)
4. プラグインが提案する操作とAzureのロール定義を両方見る。予算変更は人が確認・実行するスクリプトを作るまで。費用の閲覧に使う組み込みロールにはサポート依頼の作成・更新に関わる `Microsoft.Support/*` も含まれる。実際の付与範囲と利用可能なツールを点検する。[予算変更の仕様](https://github.com/Azure/sre-agent-plugins/blob/647dc2f4af5b36d5cd25717ac6a251871a456102/plugins/azure-finops/skills/finops-budget-editor/SKILL.md#L1-L12)・[Microsoftのロール定義](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/management-and-governance#cost-management-reader)
5. 支出の減少を判断する前に、集計時刻と欠損を調べる。初回は90日分を読み、記事の所要時間の目安は15〜30分。画面を開いても再集計されず、費用の到着が1日以上遅れることもある。Partialなら欠けたデータや権限を確認し、未取得をゼロ扱いしない。[公式記事](https://techcommunity.microsoft.com/blog/appsonazureblog/ask-your-azure-sre-agent-where-the-money-goes-the-new-finops-plugin/4583731)・[データの状態](https://github.com/Azure/sre-agent-plugins/blob/647dc2f4af5b36d5cd25717ac6a251871a456102/plugins/azure-finops/skills/finops-report-renderer/DASHBOARD.md#L197-L203)
6. 更新と撤去を運用手順に入れる。プラグインの更新後は `Update the FinOps setup` で定期タスクの指示と既存レポートも更新する。削除後もタスク、レポート、付与済みロール、コネクタ、エージェントの記憶が残る。ほかで使っていないか確認し、不要なものを個別に撤去する。[更新処理](https://github.com/Azure/sre-agent-plugins/blob/647dc2f4af5b36d5cd25717ac6a251871a456102/plugins/azure-finops/skills/finops-update/SKILL.md#L7-L23)・[残る設定](https://github.com/Azure/sre-agent-plugins/blob/647dc2f4af5b36d5cd25717ac6a251871a456102/plugins/azure-finops/README.md#L61-L62)・[記事の制約事項](https://techcommunity.microsoft.com/blog/appsonazureblog/ask-your-azure-sre-agent-where-the-money-goes-the-new-finops-plugin/4583731)

## 出典と確認範囲

- 2026年12月21日JSTに[Microsoftの記事](https://techcommunity.microsoft.com/blog/appsonazureblog/ask-your-azure-sre-agent-where-the-money-goes-the-new-finops-plugin/4583731)、[Azureのプラグインリポジトリ](https://github.com/Azure/sre-agent-plugins/blob/647dc2f4af5b36d5cd25717ac6a251871a456102/plugins/azure-finops/README.md)のコミット `647dc2f`、Microsoft Learnのロール定義を照合した。記事では日次タスクを2つと紹介しているが、上記の管理対象が空の場合は公開版の条件を併記した。
- 実テナントでの導入、実効権限、課金明細との一致、異常検知の精度、節約効果は未検証。表示される節約額と担当者は提案であり、実績や担当の確定には別途確認が必要。

関連ノートは[メルカリのSRE Agentによるアラートの一次対応](2026-mercari-sre-agent-alert-incident.ja.md)。

[テーマ索引](README.ja.md)
