**English** | [日本語](2026-google-cloud-bigquery-data-agent-cicd.ja.md)

# CI/CD for BigQuery data agents and what the sample actually tests

## Overview

- Google Cloud shows how to export a published BigQuery data agent’s instructions, examples, glossary, and table references to JSON, review them in Git, and promote them with Cloud Build across separate development, staging, and production projects.
- Promotion updates the target agent through the Conversational Analytics API. The sample also registers the deployed no-code agent’s A2A card in Agent Registry. Discovery through the registry is distinct from permission to invoke the agent or read data.
- The article’s illustrative script can remap both project and dataset IDs. The linked implementation at the revision reviewed rewrites source-project references and assumes matching dataset and table names across environments. It runs offline deployer tests before deployment, not an evaluation of live SQL answers.

## Six practical points

- Review changes to instructions, verified SQL, glossary terms, and data sources separately in Git.
- Verify environment mappings and schema parity, including column descriptions and any agent-level metadata the exporter does not preserve.
- Give PR builds a separate, non-writing identity. A dry-run flag in PR-controlled code is not a security boundary.
- Check representative questions, generated SQL, query results, and billing limits after promotion against known staging data.
- Verify allowed and denied access under real caller identities. Test agent discovery and BigQuery data access separately.
- Rehearse rollback of the agent configuration and check the datasets, permissions, and registry entries it still depends on.

## Sources and verification scope

- Reviewed on 2026-12-09 JST. Read the article and checked the Google Cloud sample’s README and Cloud Build configuration. Did not run the sample, deploy agents, or measure answer accuracy.
- [Google Cloud article by Kash Arcot and Azul Luquet](https://cloud.google.com/blog/products/data-analytics/how-to-build-cicd-pipelines-for-bigquery-data-agents) and [BigQuery data agent documentation](https://docs.cloud.google.com/bigquery/docs/create-data-agents).
- Sample revision `f414e4e`: [README](https://github.com/GoogleCloudPlatform/data-agent-deployer/blob/f414e4e059c3bd2ce6fb5d8e828b6efbe24d377b/README.md) and [cloudbuild.yaml](https://github.com/GoogleCloudPlatform/data-agent-deployer/blob/f414e4e059c3bd2ce6fb5d8e828b6efbe24d377b/cloudbuild.yaml).

## What the evidence supports

A successful deploy shows that the configuration can be applied and the referenced tables can be resolved. The API’s table-existence check can pass even when staging tables are empty. Neither that check nor the sample’s test suite shows that the agent returns correct answers, propagates the intended caller identity in a live invocation, or can roll back a schema or IAM change by restoring JSON.
