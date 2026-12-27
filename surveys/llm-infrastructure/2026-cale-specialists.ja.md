**日本語** | [English](2026-cale-specialists.md)

# Caleで同じ規模のモデルに異なる得意分野を持たせる

## 概要

[ParkingSomanのCale](https://github.com/ParkingSoman/Cale_Experimentation)は、Qwen4-35B-A3Bから勾配学習を追加せずに小さなモデルを切り出す実験集だ。[初期の3B版](2026-cale-3b-core.ja.md)に続き、5.90Bの推論モデルや、共通部分に分野別の重みを組み合わせる5.97Bの試作を公開している。

### 同じ大きさでも何が変わるか

[専門モデルの比較表](https://github.com/ParkingSoman/Cale_Experimentation/tree/a2c0a5f1e4fbc1ad5eaf836d8ae57fe6aa14ee4d/prototypes/smorgasbord-6b-specialists)では、共通の1.94B部分と重みの再調整用データを固定した。残すのはルーティング対象のニューロンの12.5%。どれを残すかの順位付けに、課題を解いた実行記録を1〜16件使った。

数学の記録1件を使うと、数学24問の合格数は同規模の基準版の5問から16問に増えた。元の35Bは23問。正規表現・SQLの記録16件を使った版は同分野で8問から17問に伸びた一方、数学では0問だった。採点には正常終了と推論タグが閉じていることも必要で、数学版の未補正の20問と合格した16問には差がある。

約4.8 GBという配布量は専門部分1個分。初回には共通部分2.58 GBとSSD上の埋め込み表12.80 GBも必要になる。

## 実務向け6行

1. 対象業務と維持したい別分野の課題を用意する。
2. 選定用の記録と評価問題の重複を調べる。
3. 元モデルと同規模の基準版を両方比較に入れる。
4. 正答数と正常終了した正答数を分ける。
5. 共通ファイルと追加の重みの容量を別々に測る。
6. 専門版を切り替える時間も含めて処理時間を測る。

## 出典と確認範囲

2026-12-28 JST追加。[固定版の試作一覧](https://github.com/ParkingSoman/Cale_Experimentation/tree/a2c0a5f1e4fbc1ad5eaf836d8ae57fe6aa14ee4d/prototypes)と各READMEを確認。数値は作者の報告。データ重複の監査や別の問題集での再現は未実施。

[テーマ索引](README.ja.md)
