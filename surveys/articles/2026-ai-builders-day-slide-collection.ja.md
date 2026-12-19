**日本語** | [English](2026-ai-builders-day-slide-collection.md)

# AI Builders Day 2026登壇資料集から読むエージェントの判断と記憶の訂正

## 概要

くらっちさん（@kuracchi_enj）が、2026年12月19日のAI Builders Dayの公開資料を集めた[Qiitaのリンク集](https://qiita.com/kuracchi_enj/items/9b7d2a4de72d0a4e671b)。本人は当日参加できず、X、Speaker Deck、connpassなどから収集した。確認時点で22件のうち5件は[別の参加者による聴講記のノート](2026-jaws-ug-ai-builders-day.ja.md)で扱っている。ここでは残る17件から6件を選び、判断をどこで行うか、判断の前提が誤っていたときに何を見直せるかを読む。

## 実務向け6行

1. 振り分けの速さ、正答数、総費用を同じ入力で比べる。七條さんの問い合わせ42件では、LLMだけで処理すると平均996ミリ秒で41件正解。確定ルール、Strands Decider、LLMの順に判定するとLLMを呼んだのは8件で、平均257ミリ秒、40件正解だった。東京の公開単価による42件分の試算は前者が0.0323米ドル、後者がGPU込みで0.443〜0.876米ドル。[振り分け実験18〜22枚目](https://speakerdeck.com/shichijoyuhi/20261219-ai-builders-day-2026-decision-upload?slide=18)
2. 外部APIを誰の権限で呼ぶかを接続先ごとに決める。伊賀さんの例では、Gatewayで利用者を識別しても、接続先で共通のAPIキーを使えば全員が同じ権限を持つ。利用者ごとのOAuth同意を使う場合は、認可を始めた本人と同意した本人が一致するか戻り先で確認する。[OAuth連携9〜13・21〜29枚目](https://speakerdeck.com/hironobuiga/20261219-ai-builders-day-agentcore-gateway-oauth?slide=9)・[AWSのセッション照合手順](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/oauth2-authorization-url-session-binding.html)
3. 判断を保存するときに、どの前提が変わると見直しが必要かも記録する。清水厚志さんの合成課題2題では、依存関係がそろえばファイル検索とグラフ探索の双方が各7件を特定した。依存を1本外すと、グラフを使った4応答のうち3応答が6件で探索を終えた。各条件1回の試行で、リンクの欠落を試す意味が分かる。[グラフ型メモリ10〜15枚目](https://speakerdeck.com/hbashimizu/aibuildersday-shimizu-graphmemory?slide=10)
4. 訂正文と元の誤りの両方で記憶を検索する。志水友輔さんの家族用LINEエージェントでは、給食があるという誤情報を訂正しても、10日後に給食用の持ち物が必要だという記憶が生まれた。管理用エージェントが派生した記憶も候補に挙げ、本人が何が残るかを確認して承認した分だけをLambdaで削除する。[長期記憶の点検6〜8・18〜22枚目](https://speakerdeck.com/yusukeshimizu/agentcore-memory-errors-that-persist?slide=19)
5. 評価器の成績を読むときは、誤りの作り方を確認する。安藤さんの社内チャットボット評価では、4モデルがすべて合格とした回答に誤りを1つ加え、15個の評価器全体での検出率を測った。重要かつ難しい5項目にOpus 5.5を使った構成の87%は、この人為的な誤りに対する値。実運用で見逃す割合は別に測る必要がある。[Strands Evals 24〜29枚目](https://speakerdeck.com/andoooooo_bb/strands-evals-de-tsukuru-zensha-no-hinshitsu-kanri-kaizen-kiban?slide=27)
6. ツールの実行前に許可・拒否・停止を記録し、実行後に返却量と所要時間を追記する。note社のSREエージェントは認証情報とツール側でも読み取り専用に制限し、監査ログには引数や結果の本文を残さない。呼び出しを止めた理由は後から調べられる。[SRE運用21〜22枚目](https://speakerdeck.com/shogo452/amazon-bedrock-agentcore-o-mochiita-sre-agent-no-kouchiku-to-unyou-1?slide=21)

## ほかの11件を探す

- 実行環境と制御 — [LambdaとAgentCore](https://speakerdeck.com/gawa/ai-builders-day-2026-lambda-vs-agentcore)・[ゼロトラスト設計](https://speakerdeck.com/kumaiu/jaws-ug-ai-buildersday-2026-ai-ejento-zero-torasuto-sekkei)・[Strandsのカスタマイズ](https://www.docswell.com/s/3335137/K4N23W-jaws-ai-bld-day-2026)・[Amazon Connectの設計](https://speakerdeck.com/shotashiratori/jaws-ug-20261219-hanesu-sekkei-no-gensoku)
- 業務と開発 — [業務プロセスの再設計](https://speakerdeck.com/icoxfog417/ai-bpr-in-jaws-ug-ai-builder-day)・[AI-DLCの失敗例](https://speakerdeck.com/kanamasa/ai-buidlerday-2026-ai-dlc-recap)・[企業でのAI-DLC](https://speakerdeck.com/msoono/kigyou-de-ai-dlc-o-ya-te-mi-te-wakata-risou-to-genjitsu-v3)・[開発プロセスの教育](https://speakerdeck.com/tomoki10/ai-native-sdlc-o-oshie-te-mi-te-kizuita-ai-jidai-no-kaihatsu-purosesu-no-kaekata)・[Kiro Crew](https://speakerdeck.com/licux/20261219-ai-builders-day)
- 実世界の課題 — [鶏小屋での改善活動](https://speakerdeck.com/tetutetu214/ai-builders-day-orenji-v31)・[ドローン操縦シミュレーション](https://speakerdeck.com/suzutatsu/slides)

## 出典と確認範囲

- 2026年12月20日JSTに[リンク集](https://qiita.com/kuracchi_enj/items/9b7d2a4de72d0a4e671b)の本文とリンク先の表題を照合。Speaker Deck 21件とドクセル1件を数え、併記されたXの投稿は件数から除いた。随時更新される一覧で、イベント全体の登壇数は示さない。
- 上の6件は該当スライドの公開テキストを確認し、振り分けの正答数は21枚目の画像、OAuthの本人確認はAWS公式文書とも照合した。ほかの11件は資料案内。発表当日の説明、会話や評価の元データ、請求額、運用環境は未確認で、実験は再現していない。

[テーマ索引](README.ja.md)
