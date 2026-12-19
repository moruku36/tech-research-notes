**日本語** | [English](2026-openai-skydive.md)

# OpenAI Skydive──操作の応答速度、タスク時間、利用者の制御

## 概要

- **提供範囲。** Skydiveは画面のライブ映像を使い、音声・文字で指示を受けながらデスクトップのアプリを操作するChatGPT機能。発表時の提供先はmacOSで、ProはEEA・英国・スイスを除く地域、Business Premiumは世界全体が対象。12月18日の追記でWindows版ChatGPTデスクトップアプリでも利用可能と発表された。 [OpenAIの発表](https://openai.com/index/meet-skydive/)
- **速度の測り方。** 新しい画面情報を見てクリックする試験で、OpenAIは従来のChatGPTコンピューター操作のFast設定と同じGPT-6.1 Terraを使い、応答がDefaultで17倍、Fastestで26倍速かったと報告する。OSWorld 2.1では同程度の成功精度で、タスク時間が約11分から約2分になった。ページやアプリの応答待ちも全体時間を左右する。 [OpenAIの発表](https://openai.com/index/meet-skydive/)
- **停止とデータ。** ヘルプによると、マウスやキーボードを操作すると一時停止する場合があるものの、一部の処理は続く。タスク終了には停止ボタンを使う。Macでは入力欄にカーソルがない場合に1秒以内にEscキーを2回押す方法もある。OpenAIは画面画像・映像・音声を保存せず、安全性チェックで懸念が検出された場合に入力の文字起こし・画面の要約・操作記録を保持することがあると説明している。 [ヘルプセンター](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows) · [OpenAIの発表](https://openai.com/index/meet-skydive/)

## 実務向け6行

- 自分のOS、契約プラン、地域が提供対象か確認する。
- 普段の作業で、完了までの時間、成功、手直しの量を測る。
- 元に戻せる編集をコピーで試し、成果物を確認する。
- 作業を確実に終える場合は明示的な停止操作を行い、アプリの状態を確認する。
- ChatGPT WorkとCodexとの共有枠を確認し、音声の待ち受け時間も含めて使用量を追う。
- 画面に映る情報と、規約上保持されうる文字記録が、扱うデータの条件に合うか確かめる。

## 出典と確認範囲

- OpenAI、[*Meet Skydive*](https://openai.com/index/meet-skydive/)、2026-12-14。2026-12-15 JSTに公開本文を読み、[ヘルプセンター](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows)と[システムカードのSkydive付録](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)を照合した。速度はOpenAIが発表構成を測った値。速度・安全策の追試は行っておらず、別のアプリや業務での結果は未確認である。
- 2026年12月20日JSTに[発表の更新](https://openai.com/index/meet-skydive/)と[Mac・Windows向けヘルプ](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows)でWindows対応と停止方法を再確認した。実機では未検証。

## 関連ノート

- [Skydive・OpenSky・Freefallで見る画面操作の待ち時間](2026-skydive-opensky-freefall-latency.ja.md)
- [ChatGPTの長時間作業──Persistent modeとGoal mode](2026-chatgpt-long-running-work.ja.md)
- [DeepSeek Flashの12月更新とコンピューター操作](../llm-infrastructure/2026-deepseek-flash-1214.ja.md)

[テーマ索引](README.ja.md) | [読書・活用一覧](../../docs/reading-list.ja.md)
