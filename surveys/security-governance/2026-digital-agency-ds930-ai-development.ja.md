**日本語** | [English](2026-digital-agency-ds930-ai-development.md)

# デジタル庁DS-930「AI駆動開発実践ガイドブック」の適用範囲と確認項目

## 概要

デジタル庁は2026年12月17日にDS-930の初版（1.0）を公表した。標準ガイドライン一覧ではInformative（参考文書）。政府情報システムの企画、整備、運用・改善で職員や受託者がAIを使う際の実践方法を示し、判断と成果物の受入れは人が担う。DS-920や統一基準群、各組織の規程を前提としている。[ガイドブック](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/e2a06143-ed29-4f1d-9c31-0f06fca67afc/d6556305/20261217_resources_standard_guidelines_guideline_01.pdf)・[標準ガイドライン一覧](https://www.digital.go.jp/resources/standard_guidelines)・[公表資料](https://www.digital.go.jp/press/f6c7d91a-85ac-48ce-b5d8-c6dbb2495c79)

## 実務向け6行

1. 着手前に適用する規程を確認する。DS-930によると、完成するシステムに生成AIを組み込まない場合でも、政府職員が開発に生成AIツールを使えばDS-920の対象となる。ガバメントAI 源内（源内工房を含む）を使う場合は源内基準を先に確認し、規定がない事項でDS-930を参照する。[DS-930 §§1.1.2〜1.1.3](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/e2a06143-ed29-4f1d-9c31-0f06fca67afc/d6556305/20261217_resources_standard_guidelines_guideline_01.pdf#page=7)・[DS-920 第2.0版](https://www.digital.go.jp/news/decb64eb-f26e-41cb-8d37-f3dd173108b8)・[源内基準](https://www.digital.go.jp/policies/genai/agent-safety-standard)
2. 情報の格付けに合うツール、アカウント、処理環境を使う。何の用途で組織の承認を得ているか、入力の処理・保存場所、保持期間、学習利用の有無を判断材料にする。本文に登場する製品や設定は例であり、採否は組織と用途ごとに決まる。[DS-930 §1.3](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/e2a06143-ed29-4f1d-9c31-0f06fca67afc/d6556305/20261217_resources_standard_guidelines_guideline_01.pdf#page=16)
3. 受託者の利用条件を調達仕様書・契約に落とす。新規案件ではAIツールの利用可否と条件、入力可能な情報、品質基準、証跡と報告方法を定める。AI利用の定めがない既契約で利用を始める場合は、書面で合意し利用前の承認を得る手順を示している。再委託先の監督、成果物とログの引き渡しも決める。[DS-930 §§1.4.2〜1.4.3](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/e2a06143-ed29-4f1d-9c31-0f06fca67afc/d6556305/20261217_resources_standard_guidelines_guideline_01.pdf#page=22)
4. 人が要求・仕様から期待結果を決め、確定した受入れ用のテストケースは実装エージェントに変更させない。型検査などの決定的な検証に、実装時に見せないケースやミューテーションテストを組み合わせる。別のAIにテスト設計を支援させる場合も、その結果は人が確認する。[DS-930 §1.6.3](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/e2a06143-ed29-4f1d-9c31-0f06fca67afc/d6556305/20261217_resources_standard_guidelines_guideline_01.pdf#page=35)
5. コーディングエージェントに本番環境の権限を渡さない。ファイル、通信、認証情報の境界はエージェント自身が解除できない仕組みで強制し、機械的に判定できる項目はCIやブランチ保護に組み込む。成果物の受入れや残留リスクの判断は人が担う。生成物が多い場合、人は生成・検証の方法の妥当性も確認できる。[DS-930 §1.6.3](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/e2a06143-ed29-4f1d-9c31-0f06fca67afc/d6556305/20261217_resources_standard_guidelines_guideline_01.pdf#page=37)・[§2.3](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/e2a06143-ed29-4f1d-9c31-0f06fca67afc/d6556305/20261217_resources_standard_guidelines_guideline_01.pdf#page=66)
6. AIなしの同等業務を比較基準とし、全体のリードタイム、レビュー工数、手戻り、リリース後に見つかった不具合、AI利用費用を追う。準備や再実行も工数に含める。カバレッジなどの数値は設定例として、案件のリスクと品質要件に合わせる。[DS-930 §§1.6.4〜1.6.5](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/e2a06143-ed29-4f1d-9c31-0f06fca67afc/d6556305/20261217_resources_standard_guidelines_guideline_01.pdf#page=37)

## 出典と確認範囲

- 2026年12月17日JSTに、公開PDF全96ページのうち、改定履歴、適用範囲と文書の位置付け、委託条件、品質保証と計測、セキュリティ設定例とチェックリストの該当箇所を確認した。公式一覧の位置付けと、参照されるDS-920・源内基準の公表資料も照合した。[DS-930本文](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/e2a06143-ed29-4f1d-9c31-0f06fca67afc/d6556305/20261217_resources_standard_guidelines_guideline_01.pdf)・[公表資料](https://www.digital.go.jp/press/f6c7d91a-85ac-48ce-b5d8-c6dbb2495c79)
- 本文§2.4には、開始前、リリース前、インシデント発生時、AI可読文書、低リスクツールの簡易承認申請のチェックリストがある。公表資料では、別添のチェックリスト等を順次示す予定としている。[本文のチェックリスト](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/e2a06143-ed29-4f1d-9c31-0f06fca67afc/d6556305/20261217_resources_standard_guidelines_guideline_01.pdf#page=79)・[公表資料](https://www.digital.go.jp/press/f6c7d91a-85ac-48ce-b5d8-c6dbb2495c79)
- 確認したのは指針と設定例、収集すべき証跡。個別案件での導入状況、削減工数、設定例の有効性は未確認。

関連ノートとして、[調達でのセキュリティ・バイ・デザインの証跡](2026-nri-secure-security-by-design.ja.md)と[行政分野の試作から分かる調達上の論点](2026-anno-govbot-ai-procurement.ja.md)を参照。

[テーマ索引](README.ja.md)
