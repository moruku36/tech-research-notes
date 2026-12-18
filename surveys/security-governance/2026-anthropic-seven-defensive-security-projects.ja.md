**日本語** | [English](2026-anthropic-seven-defensive-security-projects.md)

# Anthropicが挙げる防御側の中長期セキュリティ施策7件

## 概要

Anthropicの12月18日付記事でMichael Mooreは、短期に着手できる前編に続き、可観測性、資産台帳、復旧できるインフラ、パッチ適用、脅威モデルと変更レビュー、並行インシデント対応、耐量子暗号への移行の7件を挙げた。運用の出発点を示す記事で、7施策を導入した場合の効果は測っていない。[Anthropicの記事](https://claude.com/ja/resources/articles/seven-security-projects-defenders-start-now)

## 実務向け6行

1. 初動で必要な質問に答えるまでの時間を測る。情報源ごとにログの有無、時刻の整合、主体の識別を確認する。分析エージェントの読み取り権限を絞り、ログの内容は信頼せず、調査で参照した情報源を記録する。[記事](https://claude.com/ja/resources/articles/seven-security-projects-defenders-start-now)
2. 台帳を保ち、独立した経路で復旧できることを確かめる。最近のアラートから資産を選び、端末向けの監視で見落とされる機器も含め、所有者と依存先を確認する。本番の認証基盤が使えない前提で、独立管理のバックアップから重要サービスを復元して測る。[記事](https://claude.com/ja/resources/articles/seven-security-projects-defenders-start-now)
3. パッチ対応の完了は本番での修正確認まで測る。Anthropicの12月5日時点の集計では候補60,727件、保守担当への報告5,279件、上流での修正1,424件。外部審査を受けた6,265件のうち5,894件が有効とされたが、これは選ばれた一部。上流の修正は、利用側の環境にも適用して確認する必要がある。[公開ダッシュボード](https://red.anthropic.com/2026/cvd/)
4. マージ条件にする前にレビューの品質を測る。既知の指摘がある過去の変更と、問題のない変更を使い、参考情報としてレビューを始める。見逃しと誤検知を数え、信頼境界が変わる変更では脅威モデルを更新し、例外と承認者を記録する。[記事](https://claude.com/ja/resources/articles/seven-security-projects-defenders-start-now)
5. 対応が重なる状況を訓練し、影響の大きい判断は人が承認する。オフラインの手順書、代替の連絡経路、判断の記録方法を用意する。本番認証や対応ツールが使えない場合も含めて訓練し、最初の通知から封じ込めの確認までを測る。[記事](https://claude.com/ja/resources/articles/seven-security-projects-defenders-start-now)・[NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
6. 耐量子暗号への移行は鍵交換と署名の棚卸しから始める。委託先や製品に含まれる暗号、証明書と鍵の管理者、更新時の依存先を記録する。台帳の網羅率を追い、移行期間に新旧の実装を併用する場合は相互運用を確認する。[記事](https://claude.com/ja/resources/articles/seven-security-projects-defenders-start-now)

## 出典と確認範囲

2026年12月19日JSTに投稿URLと正規版の全文、協調開示ダッシュボードの集計方法、NISTのインシデント対応指針を確認した。日本語ロケールの本文は英語。記事に示されたパッチ期限はAnthropicの提案で、個々の脆弱性、導入効果、自環境での統制は未検証。

## 関連ノート

- [Anthropicの前編で示された短期の防御策](2026-anthropic-ai-transition-defensive-operations.ja.md)
- [OpenAIとAnthropicの暗号に関する共同声明](2026-openai-anthropic-cryptography-disclosure-pqc.ja.md)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
