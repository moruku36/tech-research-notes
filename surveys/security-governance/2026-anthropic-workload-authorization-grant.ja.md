**日本語** | [English](2026-anthropic-workload-authorization-grant.md)

# AnthropicのWorkload Authorization Grantとエージェント識別の限界

## 概要

- AnthropicのWorkload Authorization Grant（WAG）は、外部ツール用の共有資格情報をエージェントに持たせる代わりに、信頼済みのワークロードIDプロバイダーがエージェントごとの短命なJWTに署名する仕組み。接続先の認可サーバーが検証し、許可した場合に発行するアクセストークンをエージェントが対象サービスに提示する。
- ドラフトは発行者の事前登録を起点にし、エージェントごとのOAuthクライアント登録を必須にしない。ただし、信頼する発行者の全エージェントを自動で許可するわけではない。誰にどの権限を与えるかは接続先が決める。WAGが示すのはエージェント自身のIDで、人から委譲された権限ではない。
- Anthropicの発表では、Claude Tagは公開ベータ、Claude Managed Agentsはホスト型・セルフホスト型とも申請制の非公開ベータ。対応するIETF文書は個人提出のInternet-Draft（`-02`）で、IETFが承認した標準や公開済みRFCではない。

## 実務向け6行

- 信頼する発行者とテナントを限定し、署名・宛先・有効期限を検証してから認可する。
- 認可や監査でエージェントを識別するときは、表示名や主体ID単独ではなく、発行者と主体ID（`iss`、`sub`）を組み合わせる。
- 既定は拒否にし、接続先で必要最小限のスコープを付け、対象リソースごとの操作制限も適用する。
- エージェント自身の権限と利用者の代理権限を分け、後者が必要な操作では委譲や承認を別途確認する。
- 接続先の操作ログをセッション・ツール呼び出しの記録と突き合わせる。エージェントIDだけで実行回を特定できるとは限らない。
- 新しいトークンの発行拒否と、発行済みトークンの利用拒否を別々に試し、権限を外した後にアクセスが残る時間を測る。

## 書誌・確認範囲

- 2026-12-09 JSTに発表本文、ドラフトの発行者登録・トークン発行・セキュリティの各節、Claude Managed Agentsのクライアント・サーバー向け文書を照合。トークン交換や失効の実機検証、発表にある提携先や顧客の導入事例の再現は未実施。
- [Anthropicの12月8日の発表](https://claude.com/resources/articles/workload-authorization-grant)と[共有された `/ja/` URL](https://claude.com/ja/resources/articles/workload-authorization-grant)。後者が指す正規URLは英語版。
- [IETF Datatrackerの文書ステータス](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/)と[11月2日付の `-02` 本文](https://datatracker.ietf.org/doc/html/draft-carleton-workload-authz-grant-02)。[RFC 7523](https://www.rfc-editor.org/rfc/rfc7523)は既存のJWT bearer grantの仕様で、WAGそのもののRFCではない。
- Claude Platform Docsの[WAGの利用側](https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants)と[WAGの受け入れ側](https://platform.claude.com/docs/en/managed-agents/accept-workload-authorization-grants)の文書。

## 資料の読み方

公開文書では、Claude Managed Agentsの保管庫（vault）の設定は接続先を指定し、同じ設定でもアクセストークンはエージェントごとに分かれる。一方、同じエージェントが同じ設定を使う複数のセッションはトークンを共有する。どのエージェントが操作したかは区別できても、トークンだけではどの実行かまでは分からない。また、新規発行を止めるだけでは発行済みトークンは無効にならず、アクセスが切れる時点は接続先の有効期限や失効の適用方法に依存する。事業者をまたぐ相互運用性や失効までの時間は未確認。

## 関連ノート

[AWS IAMのエージェント・ワークロードIDプレビュー](2026-aws-iam-agent-workload-identity-preview.ja.md)では、別方式で実行主体のIDとロールの権限を分けている。
