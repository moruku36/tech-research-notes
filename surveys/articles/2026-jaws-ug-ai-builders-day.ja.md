**日本語** | [English](2026-jaws-ug-ai-builders-day.md)

# JAWS-UG AI Builders Day 2026で見るエージェントの設計と運用

## 概要

rindo_610さんが、2026年12月19日にAWS Japan麻布台オフィスで開かれたJAWS-UG主催イベントから、聴講した9セッションを紹介した。専用チャットを作っても、利用者がすでにClaude Codeで仕事を進めていれば、資料作成の機能だけをMCPサーバーとして提供する方が使いやすい場合がある。質問の大半が定型なら、回答を先に用意できる。どの作業をその場でモデルに任せるかを、実際の使われ方から決めた事例が参考になる。[Qiita参加記](https://qiita.com/rindo_610/items/3ec1ca0b1f550cc59b39)・[開催概要](https://jawsug.connpass.com/event/401200/)

## 実務向け6行

1. 依頼をユーザーストーリーと受け入れ条件に落とす。参加記が紹介する「Strong Models, Better Methods」では、実装からテストを生成すると既存の挙動を追認しやすいと指摘する。例えば配賦表なら、対象期間、未登録アカウントの扱い、誰に確認するかを実装前に決める。[参加記](https://qiita.com/rindo_610/items/3ec1ca0b1f550cc59b39)
2. 成果物を直す権限と、次の依頼にも使う手順書を変える権限を分ける。横町さんの試作では、作業中にスクリプトによる照合、別エージェントのレビュー、人への確認を繰り返す。複数の作業記録をもとに共通手順を書き換えられるのは外側のメタレビューだけ。配賦表の一致数は242/340、243/290、290/290と分母が変わる。固定した340項目での改善率や別の依頼での成功率は算出できない。[登壇資料10〜17枚目](https://speakerdeck.com/yokomachi/agents-inside-a-factory-of-agents-inside-a-factory-of-dot-dot-dot?slide=10)
3. 業務マニュアルから判断手順をスキルに切り出し、金額計算や権限確認はスクリプトやツールで処理する。鈴木さんが勧める動名詞でのスキル命名はチームで採用できる慣例。Agent Skills仕様が定める名前の文字種・長さ・親ディレクトリ名との一致に加え、動名詞を必須とする規定はない。[登壇資料14〜20枚目](https://speakerdeck.com/takanorig/ai-builders-day-2026-agentskill-first-development?slide=14)・[Agent Skills仕様](https://agentskills.io/specification)
4. 外部サービスの認証情報と承認の記録をエージェントから分離する。遠藤さんの自社システムでは、仲介サービスDOGがSaaSの実際のAPIキーを保管し、メソッドとパスで要承認の操作を決める。業務アプリが承認内容をDOGへ直接送り、DOGがエージェントの再送内容と照合してから実行する。[登壇資料32〜39枚目](https://speakerdeck.com/ruzia/20261219-dog?slide=39)
5. 分析結果には実行場所とデータ範囲を添える。DuckDBの体験資料は船舶位置データ1日分の919万行を使い、準備中でも使えるボタンはサーバーで動くと注記する。障害調査の例ではALBログ、担当表、CloudTrailを結合する。AthenaのDuckDBは当時プレビューで、ワークグループで明示的に選ぶ必要がある。[登壇資料15〜18・29枚目](https://speakerdeck.com/ryuki0947/duckdb-intro-from-ai-builders-day-2026?slide=15)・[AWS発表](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/)・[エンジン選択](https://docs.aws.amazon.com/athena/latest/ug/duckdb-workgroups.html)
6. 定型質問と自由入力を分けて原価を測る。「みのるんエージェント」では質問の約6割が候補ボタン経由だった。回答を事前に生成・登録し、押されたときにLLMを呼ばない方式にした。登壇者が報告した1問3.38円から0.01円への低下はこの経路に限る。全体の予算には自由入力への回答費と事前回答の更新費も含める。[登壇資料21〜27枚目](https://speakerdeck.com/minorun365/ai-builders-day?slide=23)

## 出典と確認範囲

- 2026年12月20日JSTに参加記全文、主催者の開催概要、記事からリンクされた5件の登壇資料の公開テキスト、Agent Skills仕様とAWS公式文書を照合した。冒頭のAWS解説、Rajaさんの講演、スライド作成MCP、CopilotKitの内容は参加記に基づく。
- 会場での発言やデモは未確認。配賦表の採点データ、DOGの実装、質問ログや請求明細は独立に検証していない。受け入れ条件と費用集計についての提案は本ノートの考察。

関連ノートは[AgentCoreで繰り返す失敗を調べる仕組み](../llm-infrastructure/2026-aws-agentcore-continuous-insights.ja.md)と[エージェント群の費用観測と制御](../llm-infrastructure/2026-aws-reinvent-agent-fleet-cost-controls.ja.md)。

同じイベントの[登壇資料集を扱ったノート](2026-ai-builders-day-slide-collection.ja.md)では、別の6件から問い合わせの振り分け、記憶の訂正、評価、監査を取り上げた。

[テーマ索引](README.ja.md)
