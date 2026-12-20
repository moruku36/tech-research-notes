**日本語** | [English](2026-nvidia-nemotron-labs-cascade-3.md)

# Nemotron-Labs Cascade-3のコーディング評価と推論時のメモリ見積もり

## 概要

NVIDIAが2026年12月18日に公開したNemotron-Labs Cascade-3は、コードの修正や端末操作を行うエージェント向けのモデル。Cascade-2と同じNemotron 3 Nano 30B-A3Bの基盤モデルに、分野別に強化学習を進めるCascade RLと、複数分野のオンポリシー蒸留（MOPD）を適用した。NVIDIAはソフトウェア工学、端末操作、フロントエンド開発など5分野で計100万件近い環境・課題を用意したと説明する。[発表](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/)・[モデルカードと公開ウェイト](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)・[OpenMDW 1.1](https://openmdw.ai/license/1-1/)

## 実務向け6行

1. コード修正の成績にはエージェントの実行環境を添える。NVIDIAの報告値はSWE-bench Verifiedで75.7、Multilingualで73.1。SWE系ではmini-swe-agent 2.1.0、温度1.0、top_p 0.95を使用。Claude CodeやOpenHandsでも同じ値になるかは未確認。[評価設定](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B/blob/69f8b672dd1512d2c3025183798d2276ef400c52/README.md)
2. 比較表で同じ名前の行でも、課題の版を確認する。Cascade-3のSWE-bench Pro v1は59.4。結果図の脚注によると、比較対象のMetaは当初の731問、Qwenは修正版を使用した。Cascade-3がどちらを使ったかは明記されていない。[結果図と脚注](https://research.nvidia.com/labs/nemotron/images/nemotron-cascade-3/cascade3-first-fig.png)
3. 端末操作の評価では採点器の版も記録する。NVIDIAのTerminal-Benchの報告値は2.1が85.3、4.0が19.1、4.1が18.5。版をまたいだ差はモデルの性能変化を表さない。主催者は4.1で4.0の保存済み成果物を再採点した。NVIDIAは端末評価にmini-swe-agent 2.4.6とClaude Code 2.1.332を挙げるが、各行の実行環境や試行回数、4.1の値が再採点によるものかは不明。[主催者の変更記録](https://www.tbench.ai/news/terminal-bench-4-1)・[NVIDIAの評価表](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)
4. 重みを常駐させる場合は全体の容量を見積もる。各トークンで128個の候補から6個の専門家を選ぶMoEで、有効パラメーターは約30億。公開された13分割の重み全体は約316億パラメーターで、索引の合計63,155,886,464バイトを換算すると約58.82 GiBになる。[モデル設定](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B/blob/69f8b672dd1512d2c3025183798d2276ef400c52/config.json)・[重みの索引](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B/blob/69f8b672dd1512d2c3025183798d2276ef400c52/model.safetensors.index.json)
5. 長い入力が必要なら、想定する同時実行数でメモリ使用量と待ち時間を測る。設定上の上限は1,048,576トークン。重みに加えて、注意機構のKVキャッシュ、Mambaの状態、作業領域も必要になる。モデルカードのGPU 1基の起動例には、最大長での実測値がない。[配信例](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)
6. 複数ターンの試験では思考モードと過去の思考の保持を別々に設定する。標準では両方が有効で、`truncate_history_thinking=True` は直近のユーザー発話より前の応答から思考部分を除き、最終回答を残す。設定と入力トークン数を残すと、履歴の長さが費用に与える影響を追える。[会話テンプレート](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B/blob/69f8b672dd1512d2c3025183798d2276ef400c52/chat_template.jinja)

## 出典と確認範囲

- 2026年12月20日JSTにNVIDIAの発表と結果図、Hugging Faceの公開版 `69f8b67` のモデルカード、設定、重みの索引、会話テンプレートを照合した。52層の内訳はMamba 23層、MoE 23層、注意機構6層。容量は索引からの換算で、実行時のGPUメモリ使用量は測定していない。
- 発表ではデータ整備と学習の詳細を記した技術報告書は後日公開予定。環境と課題の内訳、手法ごとの寄与、全モデルを同条件で比較した結果は確認できない。推論やベンチマークの再実行は行っていない。

関連ノートは[初代Nemotron-Cascadeの分野別強化学習](2026-nvidia-nemotron-cascade-domain-rl.ja.md)。

[テーマ索引](README.ja.md)
