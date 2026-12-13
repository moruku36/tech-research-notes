**日本語** | [English](2026-chatgpt-long-running-work.md)

# ChatGPTの長時間作業──Persistent modeとGoal mode

## 概要

- デスクトップ版のPersistent modeでは、Codexが同じターン内で試行を重ね、途中の指示を反映して未完の作業に戻れる。ガイドでは既定でオフ。**Settings → General**で有効にし、GPT‑6.3 Astraを選んでモデル選択欄の**∞**を押す。利用中の推論強度は固定される。対応モデルでは `/persistent` と `/goal` がともにPersistent modeを起動する。Persistent modeが利用できない場合は `/goal` でGoal modeを開始し、デスクトップの進捗欄で一時停止・再開・編集・解除ができる。 [デスクトップ版ガイド](https://learn.chatgpt.com/docs/long-running-work?surface=app) · [Astraの製品更新](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra)
- Persistent modeは作業を開いたまま、新しい入力を待てる。ガイドによると、**Resting**表示中はモデルのトークンを消費せず、再開して確認や操作をすると消費する。長い試行で利用枠に早く達する場合もある。待機を含む指示には、確認先、変化を検知した場合の対応、終了条件を含める。通常の権限・承認の設定が適用される。 [デスクトップ版ガイド](https://learn.chatgpt.com/docs/long-running-work?surface=app)
- 対話型Codex CLIとIDE拡張ではGoal mode、ウェブでホスト実行する長時間作業にはChatGPT Workが案内されている。定期確認の実行間隔はスケジュール機能の文書に記載されている。プロバイダーごとに対応は異なる。CLI 0.177.3のリリースと変更内容では、BedrockとVertex AIのモデル一覧にAstraが載る一方、両方で未対応のPersistent推論を選べないようにしている。 [クライアント別ガイド](https://learn.chatgpt.com/docs/long-running-work.md) · [スケジュール機能](https://learn.chatgpt.com/docs/automations) · [Codex CLI 0.177.3](https://github.com/openai/codex/releases/tag/rust-v0.177.3) · [該当の変更](https://github.com/openai/codex/pull/67276)

## 実務向け6行

- 欲しい成果と、完了を判定するテストやレビュー基準を書く。
- 試行を繰り返せる作業では、時間・再試行・利用量の上限を決める。
- 待機する作業では、確認先・対応を始める条件・終了条件を指定する。
- 一定間隔での確認が要件なら、実行スケジュールを設定する。
- 関連する修正指示は同じチャットで出し、並行でコードを書くときはworktreeを分ける。
- 無人で進める前に、対象クライアント・モデル・プロバイダーで有効な設定を確認する。

## 出典と確認範囲

- 2026-12-14 JSTに[指定のデスクトップ版ガイド](https://learn.chatgpt.com/docs/long-running-work?surface=app)、[デスクトップ・ウェブ・CLI・IDEの各節を含むMarkdown版](https://learn.chatgpt.com/docs/long-running-work.md)、[GPT‑6.3 Astraの製品更新](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra)、[Codex CLI 0.177.3のリリースノート](https://github.com/openai/codex/releases/tag/rust-v0.177.3)と関連変更を照合した。製品文書とリリース記録の確認であり、個別アカウントの提供状況、Windowsのスリープや切断時の動作、実際の確認間隔やトークン消費は未検証。ガイドの動画はデモで、一般的な所要時間や品質向上の測定結果は示していない。

## 関連ノート

[人とAIの協働で目標を第一級の情報として扱う提案](2026-goals-first-class-abstractions.ja.md)では、共有した目標を明示し、途中で更新できるようにする設計を扱う。
