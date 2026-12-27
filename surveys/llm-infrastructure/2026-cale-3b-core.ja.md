**日本語** | [English](2026-cale-3b-core.md)

# Caleの初期3B推論モデルを配布ファイルから確認する

## 概要

[指定コミット](https://huggingface.co/parkingsoman/Qwen4-35B-A3B-3B-Reasoning-Core-BF16/commit/3a3acaf3dd60e557e9f19d7326421622e7117e54)は[Caleの実験集](2026-cale-specialists.ja.md)の初期試作 U17D_1_Raw32K を収録する。作者によればQwen4-35B-A3Bから追加の勾配学習や量子化を行わずに抽出した。36層で、層ごとの埋め込み表（PLE）を外し、語彙を32,768トークンに絞っている。

### ファイルから確認できたこと

[マニフェスト](https://huggingface.co/parkingsoman/Qwen4-35B-A3B-3B-Reasoning-Core-BF16/blob/3a3acaf3dd60e557e9f19d7326421622e7117e54/u17d_1_36l_raw32k_milestone1_sub3b_bf16.manifest.json)と配布されたsafetensorsのヘッダーを照合した。BF16の2,961,233,792要素とFP32の1,728要素を足すと、公称の2,961,235,520に一致する。対応表用の整数テンソルは集計から除いた。作者の「Pure BF16」という表記には、少数のFP32要素が含まれる。ファイル長は5,923,195,400バイト（約5.52 GiB）。

### 速度と正答は別に見る

[作者の検証記録](https://github.com/ParkingSoman/Cale_Experimentation/tree/a2c0a5f1e4fbc1ad5eaf836d8ae57fe6aa14ee4d/prototypes/qwen4-3b-reasoning-core)ではApple M5の単一ストリームで毎秒26.2トークン、ピークRSSは6.04 GB。一般知識の記憶を調べた13問で該当回答は0件だったが、コード・論理の厳格な評価でも69問中合格は0問だった。少数の知識問題で答えが出なかったことから、知識と推論能力を分離できたとは判断できない。

## 実務向け6行

1. モデル名に加えて配布コミットを固定する。
2. 重み、マニフェスト、語彙の対応を確認する。
3. 浮動小数点の重みと整数の対応表を分けて数える。
4. ファイル容量と実行時の常駐メモリを区別する。
5. 単一処理の速度と並列時の合計速度を分ける。
6. 用途に近いコード課題で正常終了と正答を確認する。

## 出典と確認範囲

2026-12-28 JST追加。指定版のモデルカード、マニフェスト、重みのヘッダーとGitHubの再現スクリプトを確認。重み全体のハッシュ照合、抽出、実機推論は未実施。

[テーマ索引](README.ja.md)
