**日本語** | [English](2026-aws-governed-bedrock-inference.md)

# Amazon Bedrockの推論統制と強制範囲

## 概要

- AWSは、対応クライアントでAmazon Bedrockを共通の認証・統制の下で使うための、非本番向けサンプルを紹介する。
- 直接連携の構成では、AWS STSが一時認証情報を発行し、IAMがモデルとリージョンへのアクセスを絞る。推論はクライアントからBedrockへの直接呼び出しで、サンプルは推論を中継しない。
- オプションの利用者別予算は、ヘルパーが認証情報を発行する際の判定に使う。推論ごとの強制上限ではなく、サーバー側の計量も利用を記録するもので、リクエストを停止しない。

## 実務向け6行

- 人が操作するログインと、CIなどの無人ワークロード用のIDを分ける。
- 許可するモデルや実行エンドポイントは、クライアントのモデル選択画面ではなくIAMで確認する。
- 呼び出し元と実際の処理先を分け、地理別プロファイルと組織側の制限が処理地域の要件に合うか確認する。
- 予算判定、発行済み認証情報の有効期間、実請求を別々に扱う。計量の推定額は請求明細と照合する。
- アカウント単位のGuardrailsを有効にする前に、対象アカウント・リージョン・モデル・APIを確認する。
- 非本番アカウントで、想定する許可・拒否、利用主体の記録、予算判定を別々に確かめてから本番採用を判断する。

## サンプルの制御点

| 層 | どこで効くか | 確認すべき限界 |
| --- | --- | --- |
| OIDC直接連携とIAM | AWS STSがIdPのトークンをロールの信頼条件に照らして検証し、一時認証情報を発行する。手順に沿った連携ロールはモデルとリージョンへのアクセスを制限し、Mantleエンドポイントを拒否する。 | IAM Identity Centerなど別のID経路では、その許可セット側で同等の制限を設定する。 |
| オプションのクォータとテレメトリー | ヘルパーは認証情報の新規発行前にクォータを判定する。手順の既定ではClaude Codeのテレメトリーが集計対象。呼び出しログによる計量を有効にすると、他クライアントも集計できる。 | 予算判定は発行済み認証情報を無効にせず、推論ごとに拒否するものでもない。クライアントのテレメトリーだけでは全利用を集計できない。 |
| オプションのアカウント単位Guardrails | アカウント・リージョン単位で、対象範囲内のランタイム呼び出しに設定済みのガードレールを適用する。 | 他のワークロードにも影響し得る。Codex CLIが使うOpenAI Responses APIへの強制適用は記事の著者も未確認。 |

呼び出し元リージョンと実処理リージョンは一致するとは限らない。AWS公式文書では、地理別プロファイルは定義された地理範囲内に、グローバルプロファイルは世界の対応商用リージョンにルーティングできる。サンプルは許可された呼び出し元からのグローバルプロファイルも許容し得るため、クライアント設定に加えて推論プロファイルと組織ポリシーを確認する。

## 出典・確認範囲

- Jorge Segura Muñoz、Jaime Lecocq、AWS Machine Learning Blog、2026-12-07公開。2026-12-08 JSTに記事、コミットを固定したサンプルのREADME、Bedrockの該当文書を確認した。日本語ロケールのURLは英語記事を正規URLとしている。
- スタックはデプロイしていない。実環境での拒否、クォータ集計、請求、API別のGuardrailsの動作は未検証。
- [AWS公式記事](https://aws.amazon.com/blogs/machine-learning/build-a-governed-generative-ai-inference-solution-on-amazon-bedrock/) · [日本語ロケールのURL](https://aws.amazon.com/jp/blogs/machine-learning/build-a-governed-generative-ai-inference-solution-on-amazon-bedrock/) · [サンプルのREADME（コミット固定）](https://github.com/aws-samples/sample-governed-generative-ai-inference-solution-on-amazon-bedrock/blob/c0c8ae3a90240b75f32e22d44ae9ed81b5993b7b/README.md)
- [リージョン横断推論](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html) · [Guardrailsの強制適用](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-enforcements.html)

## 関連ノート

[AWS IAMのエージェント・ワークロードIDプレビュー](2026-aws-iam-agent-workload-identity-preview.ja.md)
