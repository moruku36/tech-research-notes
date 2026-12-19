**日本語** | [English](2026-qiita-sakana-code-claude-code.md)

# Sakana CodeとClaude Codeを家計簿アプリの4課題で比べる

## 概要

ryunosukefujieさんが架空のTypeScript製家計簿アプリで、給料日を基準にした期間計算の修正、金額の解析、銀行明細CSVの読み込み、定期支払いの予測を各3回試した。どちらも12回すべてで隠しテストに満点を取った。同じ点数でも、支払い間隔に0を指定したときにエラーにするか、金額を計上するかで判断が分かれた。[Qiitaの比較記事](https://qiita.com/ryunosukefujie/items/51f4e798facae607d3b2)

## 実務向け6行

1. 比較した組み合わせを記録する。2026年12月16日の実験はSakana Code 0.2.1とFugu Max v2（`high`）、Claude Code 2.1.332とOpus 5.5（推論強度の指定なし）。毎回元のコードをコピーし、個人設定を読み込まずに実行した。モデルとエージェントの両方が変わるため、差を一方だけに帰せない。
2. 費用と時間を別々に見る。公開表の12回ずつを再集計すると、Sakana Codeは1回平均約0.13ドル、所要時間の中央値88秒。Claude Codeは約0.29ドル、61秒。前者はトークン量と公表単価からの試算、後者はCLIの `total_cost_usd`。実請求やレビュー工数は別途確認する。[Sakana AIの単価](https://sakana.ai/sakana-code-release/)・[Claude Codeの費用表示](https://code.claude.com/docs/en/costs)
3. 課題別に所要時間を確認する。期間計算の修正では3回の中央値がそれぞれ35秒と37秒で、全体とは順序が入れ替わる。自分の業務で多い課題を選び、繰り返し測る。
4. 既存の不具合を見つけたときの方針を決める。定期支払いの予測でClaude Codeは3回とも期間を別に計算して修正の可否を尋ねた。Sakana Codeは初回に独自計算、2回目に既存関数の出力補正、3回目に既存関数とテストの変更を選んだ。レビューでは計算処理の重複と、既存の集計への影響を確認する。
5. 仕様にない入力も受け入れテストに加える。支払い間隔が0週の場合、Claude Codeは3回ともエラーと報告した。Sakana Codeの報告はエラー、毎週に補正、支払いなしに分かれた。後の2通りでは見込み額が変わり得る。[各回の記録と最終報告](https://qiita.com/ryunosukefujie/items/51f4e798facae607d3b2)
6. 長い作業では変更を許す範囲をファイルにも残す。Sakana Code 0.2.1はモデルの容量が既知なら既定でその85%を要約の目安とする。要約後は冒頭のシステム指示に続き、新しい発言から選んだ約2万トークン分のユーザー発言と要約が残る。初期の条件が原文で残らない可能性がある。[しきい値](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/model_catalog.rs#L155-L182)・[定数](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/constants.rs#L88-L134)・[会話の再構成](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/common_tasks.rs#L46-L92)

## 出典と確認範囲

- 2026年12月19日JSTに、[12月18日公開の記事](https://qiita.com/ryunosukefujie/items/51f4e798facae607d3b2)の本文、24試行の表、課題1の初回差分、課題4の最終報告6件を確認。表に丸めて掲載された費用と時間から平均費用と時間の中央値を再計算した。キャッシュ入力の内訳は表になく、単価から各回の費用を独立に再現できない。
- [Sakana Codeの実装](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/common_tasks.rs#L222-L232)を確認。著者によると24回とも要約は起きていない。課題の再実行、隠しテストの内容、請求記録、要約後の挙動は未確認。課題は4種類に限られ、他の開発作業での同等性は判断できない。

関連ノートは[Sakana CodeとFugu Max v2の公式発表とベンチマークの条件](2026-sakana-code-fugu-max-v2.ja.md)。

[テーマ索引](README.ja.md)
