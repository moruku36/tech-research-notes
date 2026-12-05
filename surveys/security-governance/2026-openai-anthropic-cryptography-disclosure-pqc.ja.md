**日本語** | [English](2026-openai-anthropic-cryptography-disclosure-pqc.md)

# OpenAI・Anthropicの暗号上の発見と耐量子暗号への移行前倒し

## 概要

- OpenAIとAnthropicは、未公開モデルの試験中に、現在使われている暗号の一部に数学的な弱点をそれぞれ独立に見つけ、米政府へ報告したと発表した。
- 両社は、今回の発見はNISTの耐量子暗号（PQC）標準に影響せず、一般利用者にとって差し迫った脅威はないと説明する。対象のアルゴリズムや発見手法の詳細は非公開。
- 両社は自社システムのPQC移行目標を2027年上半期に前倒しし、重要システムはそれより早く完了させる方針を示した。

## 実務向け6行

- 通信、証明書、コード署名、ファームウェアの公開鍵暗号と依存先を棚卸しする。
- サービスの重要度、機密保持が必要な期間、依存先の交換コストで優先度を決める。
- 鍵確立と署名を用途別に整理し、標準とベンダーの対応を確認する。
- 代表的なクライアントで試し、方式の交渉結果、相互運用、切り戻しを記録する。
- 重要システムの担当者と期限を決め、ベンダーが約束した対応範囲を確認する。
- 両社の発表、公的機関の脅威評価、自組織での導入確認をそれぞれ記録する。

## 書誌・確認範囲

- OpenAI・Anthropic、2026-12-05の共同声明。2026-12-06 JSTに両社の掲載版、米政府の発表、NISTの標準化ページを確認。発見の追試や移行完了の独立確認は未実施。
- [OpenAI掲載の共同声明](https://openai.com/index/joint-statement-recent-advances-cryptography/)
- [Anthropic掲載の共同声明](https://www.anthropic.com/news/joint-statement-cryptography)
- [NSAの12月2日の発表](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [米ONCD・NSA・CISAの声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/)
- [NISTの耐量子暗号プロジェクト](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography)

## 各声明の読み方

12月5日の声明は未公開モデルの試験による発見を扱う。両社は、結果へのアクセス制限とモデルの安全対策の強化も報告した。12月2日の業界声明はNIST標準への移行加速を支持する文書で、同日のNSAの勧告は米国の国家安全保障システムの所有者・運用者・ベンダーを対象とする。それぞれの対象を確認して移行日程を読む。

両社は今回の発見とAnthropicが公開した格子暗号の研究を別件としている。公表情報から対象の暗号方式や実用環境での悪用可能性は判断できない。2027年上半期は両社自身のシステムに対する目標。

## 関連ノート

- [12月2日の耐量子暗号移行に関する業界共同声明](2026-industry-joint-statement-pqc-migration.ja.md)
- [NSAの国家安全保障システム向け移行勧告](2026-nsa-nss-cnsa2-immediate-pqc-transition.ja.md)
