**日本語** | [English](2026-makabe-copilot-harness.md)

# GitHub Copilotの個人設定を減らし、チームの検証をどこに置くか

## 概要

[真壁徹氏の2026年12月23日の発表](https://speakerdeck.com/torumakabe/ghcp-harness-lookback2026)は、モデルを仕事に使うための周辺の仕組みを「ハーネス」と呼び、製品に組み込まれた機能と利用者が足す仕組みを分けている。日本マイクロソフトで顧客支援と社内開発に携わる本人の経験談だ。

### 個人の環境から何を外したか

[12枚目](https://speakerdeck.com/torumakabe/ghcp-harness-lookback2026?slide=12)では、個人で入れたazure-skillsの手順がチームの進め方と衝突した例を挙げる。真壁氏は保守が止まったプラグインや、読み返しても自分で説明できないスキルを整理した。チームで必要なものはリポジトリで共有する方針だ。

### 標準機能に任せた結果

[13〜14枚目](https://speakerdeck.com/torumakabe/ghcp-harness-lookback2026?slide=13)によると、特定の高性能モデルに固定していた時期と比べ、Copilot Fusionを既定にした後の月間AI Creditsは約10分の1になった。品質については本人の実感で、同じ作業量での比較かは分からない。[GitHubの料金説明](https://docs.github.com/en/copilot/concepts/models/copilot-fusion)では、Fusionが使った各モデルに通常の単価が適用され、複数モデルを使う場合もある。

本人の環境ではAssistedで90%以上が自動承認された。[Copilot CLIの仕様](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview)では、対象の許可要求をモデルが評価し、既存の権限や組織の規則は引き続き適用される。真壁氏が自作フックを減らせた背景には、勤務先の端末やネットワークの管理もあった。

### チームで揃える検証

[18〜19枚目](https://speakerdeck.com/torumakabe/ghcp-harness-lookback2026?slide=18)のチームは端末やOSが多様で、Rustのビルドも重い。ローカルでの利用は各自に委ね、Issueに書かれた不具合の再現や、PRの変更にテストが追いついているかの確認をGitHub上で行う。既出の[RSIBench](2026-rsibench.ja.md)と合わせると、設定を減らす場合にも未使用の課題で効果を確かめるという評価方法が考えられる。

## 実務向け6行

1. 個人設定を外した状態で同じ作業を試す。
2. 共有手順と衝突するスキルを特定する。
3. 残す設定には目的と見直し条件を書く。
4. 同種の完了タスク当たりのクレジットと手戻りを比べる。
5. 自動承認率と誤承認の件数を分けて記録する。
6. 過去の不具合で共有の再現チェックを試す。

## 出典と確認範囲

2026-12-27 JST追加。Speaker Deckの全21枚の公開文字起こし（主に11〜19枚目）とGitHubの公式資料2件を確認。本人の利用明細、承認ログ、チームのCI実績は未確認。

[テーマ索引](README.ja.md)
