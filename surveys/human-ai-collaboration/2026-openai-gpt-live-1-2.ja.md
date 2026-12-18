**日本語** | [English](2026-openai-gpt-live-1-2.md)

# GPT-Live-1.2の全二重ビデオと利用上の限界

## 概要

OpenAIは12月18日、GPT-Live-1.2にライブ映像入力を追加した。応答中も、カメラや共有画面から抽出したフレームと音声を処理する。対象となるモバイル版ChatGPTの音声会話とLive APIから利用できる。ChatGPTのFree／Go向けの小型モデルGPT-Live-1.2 Quipは音声のみ。[OpenAIの発表](https://openai.com/ja-JP/index/introducing-gpt-live-1-2/) · [システムカード](https://deploymentsafety.openai.com/gpt-live-1-2)

## 実務向け6行

1. 利用する端末とワークスペースで提供状況を確認する。発表ではPlus、Pro、Business、Enterpriseのモバイル版が映像と画面共有の対象。ヘルプでは共有機能は順次展開で、Enterpriseは管理者が無効にでき、UAEの推論データ所在地を選択したEnterprise環境では公開時点でLive 1.1の音声のみとしている。[ChatGPT Voiceのヘルプ](https://help.openai.com/en/articles/20001274-chatgpt-voice)
2. Live APIは`v1/live/sessions`の`gpt-live-1.2`を使い、マイクと映像を同じWebRTC接続で送る。映像は入力のみ。音声モデルは推論やツール利用を別のバックエンドモデルに委譲できる。書き込みを伴う委譲は、実行結果を利用者が確認できるようにする。[APIモデル仕様](https://developers.openai.com/api/docs/models/gpt-live-1.2) · [システムカード](https://deploymentsafety.openai.com/gpt-live-1-2)
3. API費用はセッションの状態別に見積もる。モデル仕様の掲載額は音声で稼働中が毎分0.05ドル、映像共有中が0.07ドル、待機中が0.02ドル。バックエンドモデルとツール利用は別料金なので、代表的な通話で各状態の時間を測る。[APIモデル仕様](https://developers.openai.com/api/docs/models/gpt-live-1.2)
4. 評価は比較条件をそろえて読む。OpenAIの発表では映像ベンチマーク5件中4件で評価対象のモデルに勝つか同点だったが、比較値が掲載されていない組み合わせもある。ProactiveVideoQAのWEB+EGO部分集合におけるGPT-Live-1.2の得点は、脚注で英語版50.6%、日本語版50.7%と表記が分かれる。差の理由は未確認。[英語版](https://openai.com/index/introducing-gpt-live-1-2/) · [日本語版](https://openai.com/ja-JP/index/introducing-gpt-live-1-2/)
5. 映像を使う手順案内では、速い動き、小さな文字、飛ばした手順を試す。OpenAIはこれらを失敗例に挙げ、常時監視や緊急時の通知をモデルに頼らないよう求めている。導入評価では見逃しと誤った完了確認を別々に記録する。[提供状況と制限事項](https://openai.com/ja-JP/index/introducing-gpt-live-1-2/) · [システムカード](https://deploymentsafety.openai.com/gpt-live-1-2)
6. 業務画面を共有する前にデータ設定を確認する。ヘルプではクリップの保持と、クリップ・文字起こし・その他のファイルを学習に利用する設定を分けている。社内資料を扱う場合はアカウントとデータの種類に適用される条件を見る。[ChatGPT Voiceのデータ設定](https://help.openai.com/en/articles/20001274-chatgpt-voice)

## 出典と確認範囲

2026年12月19日（JST）に日英の発表、ChatGPT Voiceのヘルプ、[Live APIガイド](https://developers.openai.com/api/docs/guides/live)、モデル仕様、システムカードの構成・評価の説明を確認した。評価結果はOpenAIの公表値で、比較値の一部は他社資料に由来する。アカウントへの展開、実際の請求、ベンチマーク結果、端末での動作は独立に検証していない。

## 関連ノート

- [OpenAI Skydiveとデスクトップ操作の制御](2026-openai-skydive.ja.md)
- [ClaudeのQuick Write、音声での作業依頼、対面通訳](2026-claude-quick-write-voice.ja.md)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
