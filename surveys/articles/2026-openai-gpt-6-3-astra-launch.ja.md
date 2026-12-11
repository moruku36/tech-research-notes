**日本語** | [English](2026-openai-gpt-6-3-astra-launch.md)

# GPT-6.3 Astraの提供開始と評価コスト・持続モード

## 概要

OpenAIは2026年12月11日にGPT-6.3 Astraを発表した。主な内容はコーディング・専門業務の評価、音声・動画理解、持続モード。ChatGPTとCodexではPlus・Pro・Business・Edu・Enterpriseに順次展開し、APIのモデルIDは `gpt-6.3-astra`。音声・動画は提供時期やAPI上の入力方法も確認したい。

## 実務向け6行

1. 比較するベンチマークと推論設定をそろえる。OpenAIの発表表ではTerminal-Bench 4.1でAstraが67.3%・4.40ドル、Claude Fable 5.2が65.8%・49.98ドル。FrontierCode-AA 2.0ではそれぞれ48.4%と48.8%。自分の業務で比べるときは実行環境と設定も記録する。
2. API費用は料金区分ごとに見積もる。標準のテキスト100万トークン当たり、入力27万2千トークン以下では入力8ドル・キャッシュ入力0.40ドル・出力40ドル。しきい値を超えるとリクエスト全体に16ドル・0.80ドル・60ドルが適用される。Fastは同じコンテキスト長の標準料金の2倍。
3. 提供状況と速度を個別に確認する。OpenAIはPlus・Pro・Businessの利用枠をGPT-6.2 Astra比3倍にし、APIのStandard・Fastの提供速度を25%上げると発表した。業務の所要時間はツール実行や待ち時間込みで測る。
4. 音声・動画は用途に近い録画で試す。Responses APIは音声を直接入力でき、動画ツールは区間を選んで再確認できる。APIモデル仕様上の出力はテキスト。発表のテニス例はAI生成映像を使ったデモで、軌道の測定誤差は公表されていない。
5. 持続モードはResponses APIでベータ提供され、文書上の期限は1ターン最大24時間。OpenAIの社内数学評価は1問最大24時間の条件で持続モード78.5%、max設定67.3%。自分の業務では所要時間とトークン消費も確認する。
6. 副作用のある操作の承認はアプリケーション側で強制する。システムカードでは、許可が必要な一部の評価でGPT-6.2 Astraより確認を取らずに進む傾向が報告された。長時間の処理を任せる前に、実際の連携先で承認の動作を確かめる。

## 出典と確認範囲

- [日本語の公式発表](https://openai.com/ja-JP/index/introducing-gpt-6-3-astra/)と[英語版](https://openai.com/index/introducing-gpt-6-3-astra/)。
- [APIモデル仕様](https://developers.openai.com/api/docs/models/gpt-6.3-astra)、[料金表](https://developers.openai.com/api/docs/pricing)、[持続モード](https://developers.openai.com/api/docs/guides/persistent-reasoning)、[動画理解](https://developers.openai.com/api/docs/guides/tools-video-understanding)。
- [システムカード](https://deploymentsafety.openai.com/gpt-6-3-astra)。2026年12月12日JSTに、発表本文、報告された比較数値、APIの提供条件・料金、安全性の概要を照合。個別アカウントへの提供、実際の課金、評価の独立再現は未確認。

関連：[Responses APIのCompaction](../llm-infrastructure/2026-openai-responses-compaction.ja.md)は、呼び出し間で持ち越すコンテキストを扱う。

[テーマ索引](README.ja.md)
