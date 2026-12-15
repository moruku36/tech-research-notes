**日本語** | [English](2026-openai-dynamic-weird-machine-defense.md)

# OpenAIのNGINX実験と修正優先度

## 概要

- OpenAIは12月15日の記事で、NGINXのHTTP/2脆弱性CVE-2026-123007を用いた社内比較実験について、固定手順の比較対象が停止した条件で、モデルを使う方式が観測した全試行でコード実行に達したと報告した。公開された結果はOpenAIの実験条件に基づく。
- NGINXとF5は、NGINX Open Sourceの修正版として安定版1.30.7、メインライン1.31.9以降を案内している。ディストリビューションのバックポートやNGINX Plusは、提供元の勧告で適用状況を確認する。

## 実務向け6行

- 稼働中のNGINXを棚卸しし、コンテナ、Ingressコントローラ、マネージドサービスも対象にする。
- 外部に公開されたHTTP/2リスナーと、その管理担当を特定する。
- パッケージやサービスの提供元の勧告から、デプロイごとの修正版を確かめる。
- 外部露出、業務影響、信頼できる悪用情報を踏まえて修正順を決める。
- 更新後に実際のイメージやパッケージを確認し、更新済みの実体に通信が届くことを確かめる。
- 異常終了などの兆候を関連ログと照合し、既存のインシデント対応手順につなぐ。

## 未確認点

- 公開された比較には試行数や独立した再現結果が示されていない。他の構成での成功率、時間と費用、別の脆弱性への一般化は確認できない。
- シンガポールのCSAは、このCVEの悪用が報告されていると別途公表した。勧告には、実際の悪用にOpenAIの方式が使われたとの記載はない。

## 出典と確認範囲

- 2026年12月16日JSTにOpenAIの報告と提供元の勧告を読み、修正版と防御上の論点を照合した。攻撃による再現は行っていない。[OpenAIの記事](https://openai.com/index/dynamic-weird-machine-programming/) · [NGINXの勧告一覧](https://nginx.org/en/security_advisories.html) · [F5の勧告](https://my.f5.com/manage/s/article/K000163926) · [CSAの注意喚起](https://www.csa.gov.sg/alerts-and-advisories/alerts/al-2026-168/)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
