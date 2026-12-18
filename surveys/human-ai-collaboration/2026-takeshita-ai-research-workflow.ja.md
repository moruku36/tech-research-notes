**日本語** | [English](2026-takeshita-ai-research-workflow.md)

# 竹下昌志のAI研究ワークフロー 2026年版

## 概要

竹下昌志が2026年12月18日に公開した、哲学・自然言語処理の研究にAIを使う実践記録。2025年版に比べて文献探索をAIに任せる機会が増え、複数のエージェントをGUIで扱うようになった。最初の議論と詳細なアウトラインは自分で書き、読む順番や引用の妥当性も自分で判断する。研究成果の件数は少し増えたという自己報告で、より大きな変化としてメール、申請、スライド作成などの負担軽減を挙げている。同じ作業をAIの有無で比較した計測は示されていない。[2026年版](https://practical-ethics.hatenablog.jp/entry/2026/12/18/005407)・[2025年版](https://practical-ethics.hatenablog.jp/entry/2025/12/27/170130)・[著者の概要](https://mtakeshita.com/)

## 実務向け6行

1. 探索経路と本文の確認範囲を残す。AIが挙げた候補にはDOIや出版社へのリンクを添える。本文を取得できない資料は、利用権限のある方法で人が開く。要旨までか本文までかを記録し、網羅性が必要なら書誌検索も続ける。[2026年版](https://practical-ethics.hatenablog.jp/entry/2026/12/18/005407)
2. 訳文と原文を並べ、読む順番は専門知識のある人が決める。著者は複数モデルで翻訳を点検し、要約を選別に使いつつ、優先順位は自身の研究経験で決めている。訳が一致しても、哲学の議論で重要な用語や限定表現は原文で確かめる。翻訳精度の向上は、正解付きのデータで測った値ではない。[2026年版](https://practical-ethics.hatenablog.jp/entry/2026/12/18/005407)
3. 議論の骨格を人が書き、引用は提出前に検証する。CrossrefやOpenAlexで識別子・著者・題名を照合し、主張を支える箇所は原文で読む。記事が引用するACL論文は2024〜2025年のNLP会議6回の予稿集を対象に、機械で抽出した候補を人手で確認した。検出数はその方法で把握できた下限で、個々の誤りが生じた原因までは特定できない。[Crossref](https://support.crossref.org/hc/en-us/articles/213420286-Looking-up-metadata-and-identifiers)・[OpenAlex](https://help.openalex.org/data/works/)・[ACL論文の確認方法](https://aclanthology.org/2026.acl-long.2189.pdf#page=4)
4. 生成したスライドは議論の中身まで見直す。著者は過去のスライドとテンプレートを渡し、スライドや図の下書きにAIを使う。図のラベル・数値・出典が根拠と一致するかを確認する。AIが下書きした割合と、短縮時間や発表の質は別の指標になる。[2026年版](https://practical-ethics.hatenablog.jp/entry/2026/12/18/005407)
5. レビューと保守を含めて効果を測る。著者はOrcaでエージェント間の手動引き継ぎが減ったと述べる一方、ツールの採否判断と自作アプリの保守に負担を感じている。下書き、レビュー・修正、周辺業務の時間と、論文や発表の件数を分けて記録する。エージェントを連携する際は各作業に必要なメール・ファイル・操作権限を確認する。[2026年版](https://practical-ethics.hatenablog.jp/entry/2026/12/18/005407)・[Orcaの製品資料](https://orca.dev/)
6. 別分野に持ち込む前に検証する。著者は、専門知識があるからこそ指示を調整し、細かな誤りを拾えると述べている。新しい分野で試すなら、その分野の人が見つけた誤りを記録する。研究者間の格差が縮むか広がるかは、記事が示した二つの可能性で、集団での効果は測定されていない。[2026年版](https://practical-ethics.hatenablog.jp/entry/2026/12/18/005407)

## 出典と確認範囲

- 2026年12月18日JSTに[2026年版](https://practical-ethics.hatenablog.jp/entry/2026/12/18/005407)の本文を通読し、[2025年版](https://practical-ethics.hatenablog.jp/entry/2025/12/27/170130)の関連箇所、[ACL論文の書誌](https://aclanthology.org/2026.acl-long.2189/)と候補抽出・人手確認の手順を照合した。Crossref、OpenAlex、Orcaの公開資料も確認した。
- 時間短縮、成果件数、翻訳品質は著者の自己報告。紹介された手順やツールの実動作、引用調査の再現は未確認。

## 関連ノート

- [Googleの科学研究におけるAI利用調査が示す範囲](2026-google-ai-in-science-early-insights.ja.md)
- [ClaudeのQuick Write、音声での作業依頼、対面通訳](2026-claude-quick-write-voice.ja.md)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
