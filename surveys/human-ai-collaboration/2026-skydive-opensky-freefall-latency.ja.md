**日本語** | [English](2026-skydive-opensky-freefall-latency.md)

# Skydive・OpenSky・Freefallで見る画面操作の待ち時間

## 概要

田村さん（Gen Tamura）は、OpenAIのSkydiveの発表と、OpenSkyとFreefallの公開コードをもとに、次のクリックまでに何を先に進められるかを解説した。例えばメニューを開いて項目を選ぶとき、画面の取得や次の操作の計画を先に始めても、実行は画面や完了状態を確認してからにできる。3製品を同条件で実測した記事ではない。[Zenn記事](https://zenn.dev/satto_workspace/articles/99e355464ca33d)

## 実務向け6行

1. 「最大26倍」の測定区間を確認する。新しい画面情報に応じてクリックする試験で、従来のChatGPTのFastを基準に、同じGPT-6.1 Terraを使うSkydiveのDefaultは17倍、Fastestは26倍とOpenAIは報告した。OSWorld 2.1のタスク全体は同程度の精度で11分から約2分。アプリの処理待ちも含む。[公式発表](https://openai.com/ja-JP/index/meet-skydive/)
2. 画面転送だけに効果を帰さない。Skydiveは操作中も映像を受け取り、次の画面を都度要求する待ちを省く。OpenAIは推論基盤と端末との接続部分も更新し、実行前に介入できる同期式の安全確認も高速化した。工程別の短縮幅は不明。[技術説明](https://openai.com/index/meet-skydive/)・[システムカード](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)
3. 画像の鮮度と送信枚数を分けて管理する。OpenSkyのOpenAI Realtime経路では発話開始時に画像を送り、発話確定時に取得開始から500ミリ秒未満の別画像があれば追加する。3枚取得するテストの送信対象は1枚目と3枚目。クリックは承認後に対象周辺を再確認する。[実装](https://github.com/saadkamal/opensky/blob/8e02d71570c2984d508da64df018b8362bdc672f/app/realtime.js#L218-L249)・[テスト](https://github.com/saadkamal/opensky/blob/8e02d71570c2984d508da64df018b8362bdc672f/test/core.test.js#L242-L257)・[承認後の照合](https://github.com/saadkamal/opensky/blob/8e02d71570c2984d508da64df018b8362bdc672f/app/controls/guard.js#L149-L171)
4. 計画の先回りと実行の許可を分ける。Freefallは早期完了判定の条件を満たすと、次の計画を並行して作るが、判定まで命令を保留する。既定のしきい値は0.8。テストでは模擬値0.9なら次の計画を破棄してクリックは計1回、0.6なら続行して計2回になる。[計画と破棄](https://github.com/walidboulanouar/freefall/blob/b015caacb838178b6cb7855e0b2e413e052725a5/src/freefall/brain/loop.py#L1784-L1824)・[実行の保留](https://github.com/walidboulanouar/freefall/blob/b015caacb838178b6cb7855e0b2e413e052725a5/src/freefall/brain/loop.py#L1319-L1327)・[テスト](https://github.com/walidboulanouar/freefall/blob/b015caacb838178b6cb7855e0b2e413e052725a5/tests/test_brain.py#L186-L209)
5. 計測の始点と終点をそろえる。OpenSkyのGemini Liveの公開表では、合成音声の終了から模擬デスクトップへの初回指示までが8回で913〜1,577ミリ秒。実際のクリックや描画は含まない。Freefallのオフライン測定はモデルと通信を使わない。これらの値からSkydiveとの速度順位は出せない。[OpenSky計測表](https://github.com/saadkamal/opensky/blob/8e02d71570c2984d508da64df018b8362bdc672f/docs/latency.md#raw-timings)・[Freefall計測条件](https://github.com/walidboulanouar/freefall/blob/b015caacb838178b6cb7855e0b2e413e052725a5/BENCHMARKS.md#L1-L24)
6. 著者は、アプリの描画、画像の送信開始まで、通信と推論、確認から実行までの4区間を録画とログで追うことを提案する。承認待ちは別に記録する。Skydiveではモデルの速度を維持したまま操作を遅くできる。マウスを動かしても操作が再開し得るため、終了には停止ボタンを使う。[計測案](https://zenn.dev/satto_workspace/articles/99e355464ca33d)・[操作ヘルプ](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows)

## 出典と確認範囲

- 2026年12月20日JSTに12月19日付記事、OpenAIの発表・ヘルプ・システムカード、記事が指定したOpenSkyの `8e02d71` とFreefallの `b015caa` の関連コード・テスト・測定条件を確認。OpenSkyの初回指示時間の範囲は公開表から再集計した。
- 著者の手元デモの感想は定性的なもの。OSSのテストや実機比較は実行しておらず、Skydive内部で同じ処理を使うかは未確認。

関連ノートは[Skydiveの公式発表とWindows対応](2026-openai-skydive.ja.md)。

[テーマ索引](README.ja.md)
