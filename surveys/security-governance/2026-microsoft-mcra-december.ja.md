**日本語** | [English](2026-microsoft-mcra-december.md)

# MicrosoftのMCRA 12月版──AIとエージェントを含むセキュリティ設計

## 概要

- **12月版の変更。** Microsoft Cybersecurity Reference Architectures（MCRA）に、優先施策10項目のSecurity Rapid Modernization Planと、人・エージェント・従来型自動化の役割を定める運用モデルが加わった。既存のゼロトラスト設計にはAIリソース、エージェントID、アクセス経路を明示した。Agent 365は6月版で導入され、12月版で記載範囲が広がったとMicrosoftは説明する。 [Microsoft Community Hub](https://techcommunity.microsoft.com/blog/microsoft-security-blog/microsoft-cybersecurity-reference-architectures-mcra/4581591) · [Microsoft Learnの変更一覧](https://learn.microsoft.com/en-us/security/cybersecurity-reference-architecture/mcra)
- **セキュリティ運用と製品対応。** 更新したSOCの参照構成はAIも管理対象に含め、Defender、Sentinel、そのデータレイク、Fabricを統合する運用設計を示す。Microsoft Perceptionを追加し、役割と製品の対応表も見直した。参照図は目標とする構成を描くために使え、製品対応表は機能をMicrosoft製品で実現する際の例になる。 [Microsoft Learnの変更一覧](https://learn.microsoft.com/en-us/security/cybersecurity-reference-architecture/mcra)

## 実務向け6行

- 実現したいセキュリティ上の成果を決め、必要な機能と担当チームを特定する。
- エージェントID、管理者、データへのアクセス、ツールの認可経路を棚卸しする。
- 人の判断が要る操作と、停止・取り消しを実行できる役割を決める。
- 必要な制御を実際に使う基盤に対応付け、提供状況とライセンスを確認する。
- 担当者がエージェントの操作をID・認可から結果までたどれるか試す。
- 優先する不足を絞り、自組織の記録と試験で制御の効き方を確かめる。

## 未確認点

MCRAは設計や責任分担を検討する参照資料である。発表と変更一覧には導入効果の比較測定は示されていない。自組織の環境で必要な範囲をカバーできるかは、実際の連携・権限・インシデント対応手順に依存する。 [Microsoft Security Adoption Framework](https://learn.microsoft.com/security/adoption/adoption)

## 出典と確認範囲

- Mark Simos、[MCRA 12月版の発表](https://techcommunity.microsoft.com/blog/microsoft-security-blog/microsoft-cybersecurity-reference-architectures-mcra/4581591)、2026-12-14。2026-12-15 JSTに公開本文を読み、[Microsoft Learnの変更一覧](https://learn.microsoft.com/en-us/security/cybersecurity-reference-architecture/mcra)と[SAFのAIセキュリティ解説](https://learn.microsoft.com/en-us/security/saf/foundations/ai-security-governance)を照合した。スライド全体の確認と製品連携の動作検証は行っていない。

## 関連ノート

- [エージェント監督の3本柱](2026-three-pillar-agent-oversight.ja.md)

[テーマ索引](README.ja.md) | [読書・活用一覧](../../docs/reading-list.ja.md)
