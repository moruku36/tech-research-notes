**English** | [日本語](2026-aws-eusc-partition-aware-iac.ja.md)

# Sharing IaC while separating identity and state for AWS European Sovereign Cloud

## Overview

[AWS’s December 23 walkthrough](https://aws.amazon.com/jp/blogs/architecture/building-partition-aware-infrastructure-as-code-for-the-aws-european-sovereign-cloud/) deploys a common CDK or Terraform codebase to commercial AWS and AWS European Sovereign Cloud. The latter uses partition `aws-eusc` and Region `eusc-de-east-1`. Separate accounts, Organizations, IAM and billing mean a Region change alone cannot carry deployment permissions across.

### Why global replacement fails

Service endpoints use `amazonaws.eu`, while the trust policy service principal in the example retains `<service>.amazonaws.com`. Use CloudFormation’s `AWS::Partition` and `AWS::URLSuffix` for their respective values. CDK provides `Stack.formatArn()` and `ServicePrincipal`. Terraform exposes target values through `aws_partition`.

Check the [service guide](https://docs.aws.eu/esc/latest/userguide/services.html) and record supported features per target. Decide which resources to generate at CDK synthesis or Terraform plan time. In a commercial plan, even dynamically generated ARNs already start with `arn:aws:`, so inspect a plan for the destination as well.

### What each partition needs

AWS configures a CI OIDC provider and role in each partition so each job obtains temporary credentials locally. Bootstrap CDK in each target account. Give each partition its own Terraform root module and S3 state bucket. ECR replication stays within a partition. Copy tested images by digest in one direction from the commercial registry to the sovereign registry.

In the article’s public-mode example, `esc-preflight` 0.3.1 reported findings on nine of eleven resources. A fixed ARN prefix permits a mechanical correction, while selecting the local identity to replace a commercial account in a key policy requires human judgment. The nine findings do not establish nine deployment failures.

## Six practical steps

1. Inventory ARNs, endpoints and trust relationships separately.
2. Document required features and alternatives per target.
3. Generate and review templates or plans for both targets.
4. Separate deployment roles and state storage.
5. Compare image digests and architectures before and after transfer.
6. Assign owners for policy and architecture decisions that require judgment.

## Sources and scope

Added 2026-12-25 JST. Checked the AWS article, service guide overview and [AWS sample README](https://github.com/aws-samples/sample-esc-preflight). The README examples use the command name `preflight-cli`. Findings reflect the article’s scan date. No CLI run, deployment or assessment of specific sovereignty requirements.

[Topic index](README.md)
