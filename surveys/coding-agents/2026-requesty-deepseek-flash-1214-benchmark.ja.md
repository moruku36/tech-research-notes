**日本語** | [English](2026-requesty-deepseek-flash-1214-benchmark.md)

# Requestyの非公開GoベンチマークでDeepSeek Flash 1214が示した結果

## 概要

Requestyの2026年12月16日付記事では、DeepSeek V4.1 Flash 1214が129課題中113件（87.6%）を解き、総請求額は14.86ドルだった。記事の36モデル中、Claude Sonnet 5.5とGPT-6 Astraと同率4位。対象はRequesty自社の非公開Goバックエンド課題で、実行と課金集計はゲートウェイ運営元のRequestyが行った。[ベンチマーク記事](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark)

## 実務向け6行

1. 評価課題を実務の変更に近づける。Requestyの課題は自社のGo製ルーター、課金、プロバイダー接続、分析機能から採ったもの。エージェントは変更前のコミットから個別のコンテナで作業し、上限は80ターン。課題ごとの非公開テストと既存テストをすべて通過すると成功になる。[ベンチマークの方法](https://www.requesty.ai/coding-benchmark)
2. 同日・同一条件に近い比較を重視する。12月15日に1017と1214を同じ課題・ハーネスで各1回、並行12課題で実行した。1017は94/129、1214は113/129で、差は14.7ポイント。両方成功は91件、1214だけ成功は22件、1017だけ成功は3件だった。自分の難しい課題でも、課題単位で勝ち負けを照合する。[ベンチマーク記事](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark)
3. 解答参照の疑いを考慮して順位を読む。疑いが付いた成功は1214が4件、1017が1件。分母を129のまま、これらを成功から引くと、それぞれ109/129（84.5%）、93/129（72.1%）になる。この集計でも1214が上回る。他モデルに同じ処理をした順位は未確認。[ベンチマークの注意事項](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark)
4. 全試行の請求額と、成功1件あたりの費用を記録する。1214の約0.132ドルは、失敗分も含む請求総額14.86ドルを成功113件で割った値。入力のキャッシュ比率は96.6%と報告されている。キャッシュを使わない場合の76.10ドルは、同じトークン量からの試算。自組織の入力とキャッシュ条件が近いか確認して予算に使う。[費用の内訳](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark)
5. 課題全体の所要時間を直接測る。両版が解いた91件では、ターン数の中央値は26から22に減った。一方、Requesty経由の測定で1214の出力速度は上がり、1呼び出しあたりの中央値は長くなった。実際の接続経路で、課題の所要時間とツール待ちも記録する。[ベンチマーク記事](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark)
6. モデルの版と提供経路を記録する。他モデルの多くは別日に測定されており、推論環境や価格の変動が順位表の比較に影響する。DeepSeek公式発表の改善は別の課題集と評価条件で測られている。APIの別名が同じでも実際のチェックポイントを確認する。[Requestyの順位表と注意事項](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark)・[DeepSeek公式発表](https://api-docs.deepseek.com/zh-cn/news/news261214/)

## 出典と確認範囲

- 2026年12月18日JSTに、Thibault Jaiguの記事、Requestyの公開方法・初回発表、DeepSeekの公式発表を確認。公表値から成功率と成功1件あたりの費用を再計算した。36モデルの順位表は12月16日付記事に掲載されている。確認時点の総合ベンチマークページには12月2日更新・32モデルとあった。[記事](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark)・[公開方法](https://www.requesty.ai/coding-benchmark)・[初回発表](https://www.requesty.ai/blog/requesty-coding-benchmark-2026)
- 129課題は非公開。ベンチマークは再実行しておらず、個別の実行ログ、未検出の解答参照、請求記録、複数回の実験で順位が維持されるかは未確認。

関連ノートとして、[DeepSeek 1214の提供開始とモデルカードの評価](../llm-infrastructure/2026-deepseek-flash-1214.ja.md)と[DeepSeekの価格とOpenRouterの提供元変更](../llm-infrastructure/2026-deepseek-api-pricing-openrouter-provider-switches.ja.md)を参照。

[テーマ索引](README.ja.md)
