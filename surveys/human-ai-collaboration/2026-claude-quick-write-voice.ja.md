**日本語** | [English](2026-claude-quick-write-voice.md)

# ClaudeのQuick Write、音声での作業依頼、対面通訳

## 概要

Anthropicは2026年12月17日、Claude Desktopから対応アプリのカーソル位置に口述や下書きを入力するQuick Writeと、対面の2人がスマートフォン1台を使って互いの発話を訳せるライブ翻訳をベータ公開した。発表では口述入力が60言語、音声モードが50言語に対応し、両方に日本語を含む。英語以外はベータで、発表には言語別の認識・翻訳精度や遅延の測定値はない。[公式発表](https://claude.com/resources/articles/talk-instead-of-type)・[モバイル口述入力](https://support.claude.com/en/articles/10065434-use-dictation-on-claude-mobile)・[音声モード](https://support.claude.com/en/articles/11101966-use-voice-mode)

## 実務向け6行

1. Quick Writeは端末とプランを確認する。Claude Desktop 19.28495.0以降のWindows、macOS 14以降、LinuxのX11で、Free・Pro・Max・Ultraが対象。Windowsの口述入力は既定で右Ctrlを長押しする。ターミナルやパスワード欄は対象外。Claude Desktopの端末ポリシーがあるPCでは、`quickWriteEnabled` による許可も必要。[Quick Writeのヘルプ](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop)・[管理端末の設定](https://support.claude.com/en/articles/12622667-enterprise-configuration-for-claude-desktop)
2. 挿入先とモデルに渡る文章を確認する。短い結果はその場に挿入されることがあり、入力先がないと口述内容はクリップボードに入る。依頼には選択文や貼り付けた文が含まれ、選択がなければウィンドウ内のテキストを読む許可が求められる場合がある。「常に許可」は同じアプリの別ウィンドウや同じサイトの別ページにも及ぶ。送信前に固有名詞、数字、口頭で訂正した箇所を確認する。[Quick Writeのヘルプ](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop)
3. 音声と文章の保存条件を確認する。Anthropicによると、Quick Writeの音声は処理のために送信され、保存されない。整形や文章作成を依頼するとQuick Writeの一覧にテキストが残り得る。一覧から削除しても、許可したウィンドウ内のテキストや貼り付け内容を含む依頼の記録は別途一定期間保持され得る。ヘルプに機能固有の期間は示されておらず、安全審査の対象は長く保持される場合がある。[Quick Writeのヘルプ](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop)
4. 対面通訳では相手にも仕組みを伝える。iPhoneとAndroidのベータはPro・Max・Ultra向けで、訳文を表示し読み上げる。公式ヘルプによると音声共有を有効にしていても文字起こし後に音声は削除され、会話はテキストで履歴に残る。重要な発言は相手と確認する。通常のモバイル音声モードや口述入力では、対象アカウントが任意で共有した録音を30日間保持する別の仕組みがある。[ライブ翻訳](https://support.claude.com/en/articles/19080023-use-live-translation)・[録音の共有](https://support.claude.com/en/articles/17644704-share-your-voice-recordings-with-anthropic)
5. 音声での会話と作業依頼は対象プランを確認する。通常の音声モードは対応クライアントで全プランが対象。音声で会話を続けながら文書・スライド・表計算の作成を依頼できるのはPro・Max・Ultra・Team。成果物は同じチャットで開いて確認でき、実行はプランの利用枠を消費する。[音声モード](https://support.claude.com/en/articles/11101966-use-voice-mode)
6. Claude Codeの通話中も画面上で操作を確認する。Claude Codeの通話ベータはWebとDesktopのPro・Max・Ultra・Team向け。権限確認や計画の承認には、Desktopの公式ガイドに従って画面上で応答する。[Claude Codeの発表](https://claude.com/changelog/voice-conversations-in-claude-code)・[Desktopガイド](https://code.claude.com/docs/en/desktop#talk-to-claude-in-a-voice-call)

## 出典と確認範囲

- 2026年12月18日JSTに[投稿URL](https://claude.com/ja/resources/articles/talk-instead-of-type)と[正規URL](https://claude.com/resources/articles/talk-instead-of-type)の本文を通読した。日本語サイトのURLでも本文は英語だった。各機能の公式ヘルプ、管理端末の設定、Claude Codeの個別発表とDesktopガイドを照合した。
- Windowsでの入力、管理ポリシーの適用、認識・翻訳の精度と遅延、サーバー側の保存挙動は実機で検証していない。

## 関連ノート

- [OpenAI Skydiveとデスクトップ操作の利用者制御](2026-openai-skydive.ja.md)
- [Anthropic EFSとAPIのゼロデータ保持の範囲](../security-governance/2026-anthropic-efs-customer-zdr.ja.md)

[テーマ索引](README.ja.md) | [読書一覧](../../docs/reading-list.ja.md)
