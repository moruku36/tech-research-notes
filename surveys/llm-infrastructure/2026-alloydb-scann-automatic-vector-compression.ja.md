**日本語** | [English](2026-alloydb-scann-automatic-vector-compression.md)

# AlloyDB ScaNN索引の自動ベクトル圧縮

## 概要

- AlloyDBのScaNN索引は圧縮した埋め込みを使い、テーブルには元の精度のベクトルを保持する。元の値で検索候補を再ランキングできる。
- 既定の設定では、作成時に主成分分析（PCA）を評価し、十分な再現率を保てる削減後の次元が見つからなければ見送る。既定の量子化方式は8ビットのSQ8。
- Googleの計算例では、1,536次元のfloat32をPCAで256次元にしてSQ8で量子化すると、ベクトル表現が6,144バイトから256バイトになり、容量は24分の1になる。

## 実務向け6行

- ベクトルの次元数と型を記録し、元データ、索引、作成時のメモリを個別に測る。
- 同じクエリで全件を正確に検索した上位k件を基準に、再現率を測る。
- PCAの有無とSQ8・FLATを比較し、条件付き検索でも再現率を確認する。
- 探索する区画と再ランキングの候補数を変え、再現率とp95遅延を記録する。
- 構築時間とピークメモリを、更新や同時クエリがある状態でも測る。
- 切り替えの判断は、自分のデータで得た再現率、遅延、運用費用に基づける。

## 書誌・確認範囲

- Yunchao Hou、Bin Song、Google Cloud Blog、2026-12-03。2026-12-06 JSTに記事、設定リファレンス、索引作成手順を確認。独立ベンチマークは未実施。
- [Google Cloudの技術記事](https://cloud.google.com/blog/products/databases/alloydb-scann-index-automatic-vector-compression)
- [ScaNN索引のリファレンス](https://docs.cloud.google.com/alloydb/docs/reference/ai/scann-index-reference)
- [ScaNN索引の作成手順](https://docs.cloud.google.com/alloydb/docs/ai/create-scann-index)

## 結果の読み方

24分の1はベクトル表現だけの計算値で、PCAでどこまで次元を減らせるかはデータに依存する。索引の構造、元ベクトルを持つテーブル、作成時の作業メモリを個別に計測する。Googleは4階層の索引で100億件超、再現率95%でp95遅延51 ms以下の結果を報告している。公式リファレンスはSQ8で小幅な再現率低下があり得ると説明する。

## 関連ノート

[AlloyDB OmniでローカルモデルをSQLから呼び出す](2026-google-alloydb-omni-local-models.ja.md)
