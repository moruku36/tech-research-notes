**日本語** | [English](2026-sakana-sawara-rsi-interview.md)

# Sakana Sawaraの開発計画と「開発費100分の1」の根拠

## 概要

TBS CROSS DIG with Bloombergが2026年12月3日に収録し、12月17日に公開したSakana AIのデイビッド・ハCEOへの対談。Sakana AIは言語モデルSawaraを自社で事前学習し、順調に進めば最初のSawara Smallのウェイトを2027年春に公開する計画。対談の書き起こしでは、ハ氏は開発段階に応じて学習コストを10分の1、場合によっては100分の1にできるという仮説として説明している。確認した資料に、Sawaraの評価結果や、同等モデルを別の手法で作った場合との費用比較は掲載されていない。[TBS番組ページ](https://newsdig.tbs.co.jp/articles/withbloomberg/3164795?display=1)・[動画の24分20秒付近](https://www.youtube.com/watch?v=oY-kX5nmAXg&t=1460s)・[書き起こし](https://fasttube.cc/en/v/oY-kX5nmAXg)・[公式ロードマップ](https://sakana.ai/symposium-2026/)

## 実務向け6行

1. 春の公開はSmallの計画として追う。シンポジウム資料では、12月にSmallの事前学習を始め、順調なら2027年春にウェイトを公開し、その後に大規模モデルを開発する予定。日立との12月の共同発表でも春の計画に言及している。実際の学習開始、公開日、ウェイトのライセンスは未確認。[シンポジウム](https://sakana.ai/symposium-2026/)・[日立との提携](https://sakana.ai/hitachi-sakanaai/)
2. 評価対象は製品ごとに確認する。Sawaraはツール利用、コーディング、長時間の作業向けに設計中。公開済みのNamazu SmallはNVIDIA Nemotron 3 Nanoを土台とし、Fugu Max v2は複数モデルに仕事を割り当てる。Sawaraが公開されたら、同じ課題・実行環境・制限でSawara自体を評価する。[Sawaraの設計](https://sakana.ai/symposium-2026/)・[Namazu Small](https://sakana.ai/namazu-small/)・[Fugu Max v2](https://sakana.ai/sakana-code-release/)
3. 同じ品質を達成するまでの費用を比べる。データ準備、試行錯誤、最終学習、事後学習、評価、AIエージェントの推論費用を分け、計算費と総研究開発費も区別する。シンポジウムが引用したEpoch AIの推計では、OpenAIの2024年の研究開発向け計算費のうち、最終学習は約1割。この例で最終学習費が一定なら、ほかの計算費をすべて省いても総計算費は約1割残る。総額を100分の1にするには最終学習の費用も減らす必要がある。[動画の24分20秒付近](https://www.youtube.com/watch?v=oY-kX5nmAXg&t=1460s)・[Epoch AIの推計と手法](https://epoch.ai/gradient-updates/r-and-d-vs-training-compute)
4. RSIの公開実験は実験条件と一緒に読む。MASSではQwen3.6-27Bを出発点に、作業手順の探索と追加学習を2周行い、研究系4ベンチマークで出力トークン当たりのスコアが元モデルの1.2〜1.6倍になった。一方、ソフトウェア工学の2ベンチマークでは同じ指標が元モデルを下回った。この指標に、基盤モデルの新規開発費は含まれない。[MASSの結果と図3](https://pub.sakana.ai/mass/)・[プレプリントv1](https://arxiv.org/abs/2610.12176v1)
5. 誰が何を改善し、何を根拠に採用したかを確かめる。公式ロードマップでは、人の研究をAIが支援する段階から、将来はSawaraが後継版の開発を助ける段階を目指す。改善の報告では人が関わった工程、変更したモデルや手順、改善工程から切り離した評価を確認する。RSI Labも、ベンチマークを通っても実運用で悪化する例を課題として挙げている。[ロードマップ](https://sakana.ai/symposium-2026/)・[RSI Lab](https://sakana.ai/rsi-lab/)
6. 提携はどこまで検証が進んだかを確認する。日立との共同発表は今後の検証先を挙げ、実システムへの修復の適用は専門家が最終判断するとしている。調達の根拠にするなら、導入結果、承認の運用、ソブリンAI基盤が実際に依存するサービスを確認する。[日立との提携](https://sakana.ai/hitachi-sakanaai/)

## 出典と確認範囲

- 2026年12月18日JSTに、YouTubeの公開情報・概要欄とTBSの番組ページを確認した。公式の自動字幕は本文を取得できなかったため、発言は[第三者の時刻付き書き起こし](https://fasttube.cc/en/v/oY-kX5nmAXg)の該当箇所を参照し、照合できる範囲で公式ロードマップと研究資料を確認した。書き起こしと音声の照合は行っていない。
- 実際の学習予算、公開ライセンス、Sawaraの独立評価、自己改善がどこまで機能したかは未確認。上場の話題はこの技術ノートの対象外。

## 関連ノート

- [Sakana CodeとFugu Max v2](../coding-agents/2026-sakana-code-fugu-max-v2.ja.md)
- [Agentic Scientistと実験で確かめた範囲](../coding-agents/2026-sakana-agentic-scientist.ja.md)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
