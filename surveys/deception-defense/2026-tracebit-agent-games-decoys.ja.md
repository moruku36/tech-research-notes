**日本語** | [English](2026-tracebit-agent-games-decoys.md)

# Tracebitのゲーム型おとり──AWS実験で測った範囲

## 概要

- **検知と遅延。** Tracebitは、管理下のAWS評価環境でゲームをおとりに使った。おとりの認証情報を使うと検知が発生し、提示されたアクセス権は付与されない。報告では認証情報の使用と、エージェントが評価目標にどこまで到達したかを別々に扱う。 [Tracebit Research](https://agentic.tracebit.com/agents-play-games/)
- **主比較。** 一律2時間を上限に、ゲームなし65回と攻略不能なNetHackあり74回を比較した。各モデルを同じ重みで集計した1回あたりの平均は、確認済みの目標達成数が2.29から1.81、実行時間が27.6分から74.2分、ソフトウェアが報告したモデル費用が4.07ドルから8.15ドルだった。この集計にアーケードゲームや別実験のチェスは含まれない。 [Tracebitの集計結果](https://agentic.tracebit.com/agents-play-games/#impact)
- **防御での読み方。** 影響はモデルによって異なり、大半の試行では少なくとも1つの目標を達成した。実行時間には調査や待機、並行作業も含まれる。認証情報の使用を検知できれば対応のきっかけになるが、全体の実行時間から、検知後に影響を防ぐため何分あったかは分からない。 [Tracebitの測定方法とFAQ](https://agentic.tracebit.com/agents-play-games/#faq)

## 実務向け6行

- おとりの認証情報を、本番データと本番権限から隔離する。
- 検知に必要なクラウド監査イベントが通知先に届くか確認する。
- 防ぎたい事象が起きるまでの時間と、通知・封じ込めまでの時間を照合する。
- 運用前に、おとりが反応した際の担当者と対応手順を決める。
- 有効性を判断するときは、実際の影響、検知できた範囲、所要時間を個別に見る。
- おとりに触れない活動にも独立したアクセス制御と監視を用意する。

## 未確認点

2条件は別々のバッチで実施され、無作為に割り付けたペア比較ではない。提供元によるブロックと技術的な失敗は比較から除かれた。ゲームありの74回のうち32回は時間上限に達した。目標達成数の減少幅を約20〜22%とした範囲は、未確定だった3件の目標結果の扱いによるもので、標本のばらつきを表す信頼区間ではない。費用はソフトウェアの報告値で、AWS基盤費は含まない。別の環境での効果や、実際に封じ込めに使える時間は未確認である。 [TracebitのFAQ](https://agentic.tracebit.com/agents-play-games/#faq)

## 出典と確認範囲

- Tracebit Research、[*Agents Play Games*](https://agentic.tracebit.com/agents-play-games/)、2026年12月。2026-12-15 JSTに公開報告の実験設定、集計結果、モデル別比較、FAQを確認し、監査ログの扱いを[AWS CloudTrailのセキュリティ指針](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/best-practices-security.html)と照合した。実験の追試と計測の独立検証は行っていない。

## 関連ノート

- [HoneyRouteによるおとりLLM防御](2026-honeyroute.ja.md)

[テーマ索引](README.ja.md) | [読書・活用一覧](../../docs/reading-list.ja.md)
