**日本語** | [English](2026-openai-chatgpt-financial-services.md)

# ChatGPT for Financial Servicesの企業検索と金融分析の評価

## 概要

[OpenAIの12月22日の発表](https://openai.com/index/chatgpt-financial-services-updates/)は、[GPT-6.3 Astra](2026-openai-gpt-6-3-astra-launch.ja.md)を使う金融機関向けサービスの更新。Company Screenersで売上成長率や営業利益率から上場企業を絞り、開示資料をたどって買収による増収と既存事業の成長を切り分ける使い方を示した。決算説明会の文字起こしから録音の該当箇所に移れるため、出荷予定日が確約か見通しかを聞き直せる。メールでの融資条件の新旧比較や、Excel・Word・PowerPointとの履歴共有も紹介した。

### 推論と検索をどう測ったか

- **資料を渡した評価**　OpenAIは投資銀行業務の社内課題56件で、必要な情報を全モデルに提供した。平均スコアはGPT-6.3 Astraが50.9%、Claude Fable 5.2が46.8%で、差は4.1ポイント。前者の課題当たり費用は約70%低かったと報告した。平均点から案件の完遂率や部門全体の費用削減率は算出できない。
- **検索索引の評価**　検索前に金融資料を処理・要約する新索引と旧索引を、同じGPT-6.3 Astraで比較した。OpenAIによると、FrontierFinanceとVals AIのFinance Agent v2.1の両方で、試した推論強度5段階すべてで新索引のスコアが上回った。

### データと契約の境界

[専用プランの説明](https://help.openai.com/en/articles/20001517-chatgpt-for-financial-services)によると、追加されたLSEG I/B/E/Sは9指標の市場予想と過去5年分の予想履歴を、Grataは非公開企業などの所有関係や推定売上高を提供する。推定値と企業の報告値は区別する。Nasdaqの米国株価はFMP経由で少なくとも15分、Daloopaの財務データは24時間遅れる。

標準Enterpriseと金融向けプランの席は同一ワークスペースに混在できない。[設定ガイド](https://help.openai.com/en/articles/20001613-setting-up-and-using-chatgpt-for-financial-services)では、組み込みデータへのアクセスと、自社の既存契約で接続する追加データの権限を別に管理する。発表時点でS&P Globalなどの既存契約をChatGPTのサインインで利用する仕組みは連携作業中だった。

## 実務向け6行

1. 対象部署と情報隔壁に合わせてワークスペースを分ける。
2. 権限のある利用者で既知の資料を検索し、取得できなかった情報も記録する。
3. 数値に出典、対象期間、更新時刻、実績・予想・推定の区別を付ける。
4. 年次資料の返済予定を後続の四半期資料の借り換え注記と照合する。
5. 重要な発言は録音まで戻り、条件や留保を確認する。
6. 検索漏れと分析の誤りを分け、人の確認時間を含めて費用を測る。

## 出典と確認範囲

2026年12月23日JSTに追加。発表本文と公式ヘルプ2件を照合した。評価はOpenAIの報告で、追試、契約環境での操作、日本の個別企業での利用可否は未確認。[QD-Recの買収候補探索](2026-buffett-code-qd-rec.ja.md)は、企業を選ぶ理由の多様性を扱った別の実験。

[テーマ索引](README.ja.md)
