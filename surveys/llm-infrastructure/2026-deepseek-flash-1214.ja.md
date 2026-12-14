**日本語** | [English](2026-deepseek-flash-1214.md)

# DeepSeek V4.1 Flash 1214──API名を維持したモデル更新

## 概要

- **API更新。** 12月14日の公式更新ログによると、Web・アプリ・APIがV4.1-Flash-1214に切り替わった。API名は引き続き `deepseek-flash` で、呼び出し方法と単価は据え置きとされる。料金表では旧名 `deepseek-v4-flash` と `deepseek-v4-flash-vision-exp` でも1214が応答し、旧版に固定する指定としては使えない。 [中国語版更新ログ](https://api-docs.deepseek.com/zh-cn/updates/) · [モデル・料金表](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/)
- **評価結果。** モデルカードによると、1017から1214でTerminal-Bench 4.1は39.2から61.1、OSWorld 2.1は公式のオフライン82題のサブセットで74.9から83.3になった。1214のコーディングエージェント評価にはClaude Codeを使い、一部の他モデルの値は各社の報告を引用している。DeepSeekは、出力長を同程度に保ちながらツールの並列呼び出しで待ち時間を短縮したと説明する。 [モデルカード](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
- **コンピューター操作。** 発表は、モデルとエージェントのハーネス、コンピューター操作のバックエンドを組み合わせる構成を説明している。対応する組み合わせと公開ウェイトへのリンクがあり、デモは個別の作業例を示す。動作や権限の扱いは利用する構成に依存する。 [DeepSeekの発表](https://api-docs.deepseek.com/zh-cn/news/news261214/)

## 実務向け6行

- API名が同じでも、配信されているモデル版を記録し、回帰を確認する。
- ベンチマーク版、問題の範囲、ハーネス、ツール権限をそろえて比べる。
- 成功タスクあたりの経過時間、再試行、トークン使用量を記録する。
- 処理結果に依存関係がある場合は、ツールを並列実行しても順序が保たれるか調べる。
- コンピューター操作の権限を作業範囲に絞り、影響の大きい操作には確認を求める。
- キャッシュの状態と時間帯の料金条件をそろえ、実際の請求額を比較する。

## 未確認点

公表スコアと処理時間から、別のアプリやハーネスでの改善幅は分からない。Skydiveなど別製品とOSWorldで比べるには、問題の範囲と実行条件をそろえる必要がある。モデルの自己改善に関する発表は学習を支えるエンジニアリング課題を対象とし、モデルが自律的に再帰的な自己改善サイクルを完遂したことまでは示していない。 [モデルカード](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) · [DeepSeekの発表](https://api-docs.deepseek.com/zh-cn/news/news261214/)

## 出典と確認範囲

- DeepSeek、[中国語版更新ログ](https://api-docs.deepseek.com/zh-cn/updates/)の2026-12-14欄。2026-12-15 JSTに該当欄、[発表本文](https://api-docs.deepseek.com/zh-cn/news/news261214/)、[モデルカード](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)、[モデル・料金表](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/)を照合した。APIの実呼び出し、計測の追試、コンピューター操作の動作確認は行っていない。

## 関連ノート

- [OpenAI Skydiveのコンピューター操作と応答速度](../human-ai-collaboration/2026-openai-skydive.ja.md)
- [DeepSeekのAPI価格とOpenRouterのプロバイダー切り替え](2026-deepseek-api-pricing-openrouter-provider-switches.ja.md)

[テーマ索引](README.ja.md) | [読書・活用一覧](../../docs/reading-list.ja.md)
