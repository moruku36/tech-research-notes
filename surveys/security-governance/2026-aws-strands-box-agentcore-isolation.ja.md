**日本語** | [English](2026-aws-strands-box-agentcore-isolation.md)

# AWS AgentCore上のStrands Boxと多層隔離の強制範囲

## 概要

- AgentCore RuntimeはセッションごとにFirecracker microVMを用意する。その内部でStrands BoxはOSの隔離とDogwoodポリシーにより、ファイル・コマンド・HTTP・MCPツールの操作を制限する。BoxはmicroVM内のカーネルを共有し、二つの層が守る境界は異なる。
- 記事の構成ではmicroVM外のAgentCore Gatewayが、許可済みの接続先へ送るリクエストにツール用資格情報を付ける。既定の `contained` と、インターネットへの経路がないVPCを追加する `private-vpc` は別物。AgentCore Memoryを使う場合はBoxのゲートウェイを経由せず、AgentCoreに直接接続する。
- CLIが作るゲートウェイはDogwoodを強制しない。AWSの実演は読み取り専用のGitHubリクエストが認証付きで通ることを示すもので、隔離の突破に耐えることや、許可された操作が利用者の意図に沿うことを実証してはいない。

## 実務向け6行

- Dogwood・実行ロール・ゲートウェイ・ネットワークそれぞれが、別の層が機能しない場合に何を止めるべきか決める。
- ツール用の秘密情報はエージェントの外に置き、接続先用の資格情報と実行ロールをどちらも最小権限にする。
- 既定は拒否とし、代表タスクで必要なファイル・コマンド・ツール呼び出しが通り、不要な操作が拒否されることを確かめる。
- ローカルでのポリシー確認とは別に、デプロイ先の外向き経路、エンドポイントポリシー、Memoryへの直接接続を確認する。
- 影響の大きい書き込みはBox内だけに頼らず、ゲートウェイや対象サービス側でも制限する。
- Boxの許可・拒否ログをゲートウェイと対象サービスのログに突き合わせる。許可の記録だけでは、意図した業務操作の成功は確認できない。

## 書誌・確認範囲

- 2026-12-09 JSTにAWSの手順、AgentCore開発者ガイド、Strands Boxの保護範囲を照合。AWSへのデプロイ、隔離の強度や資格情報の分離の独立検証は未実施。
- [AWS Machine Learning Blog英語版、2026-12-08](https://aws.amazon.com/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/)と[共有された日本向けURL](https://aws.amazon.com/jp/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/)。
- [AgentCoreのStrands Box開発者ガイド](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-get-started-box.html)と[Strands Boxが保護しない範囲](https://strandsagents.com/docs/user-guide/box/limitations/)。

## 資料の読み方

同じBoxポリシーをローカルと本番に適用できるが、強制する環境は同じではない。記事ではローカルの許可済み通信は接続先へ直接出るが、デプロイ後はゲートウェイやオプションのVPCを通る。ローカルの成功だけでは、本番の通信経路や資格情報の境界まで確認できない。

## 関連ノート

[AnthropicのWorkload Authorization Grant](2026-anthropic-workload-authorization-grant.ja.md)は接続先で実行主体を識別する仕組みで、エージェントの実行を隔離する問題とは別。
