**English** | [日本語](2026-nvidia-auto-ontology.ja.md)

# NVIDIA Auto-Ontology for analytics agents

## Overview

NVIDIA’s December 17, 2026 article introduces Auto-Ontology as an open toolkit for drafting, reviewing, serving, evaluating and exchanging business definitions. It links concepts such as revenue to source columns, calculation rules and joins. An analytics agent can retrieve this context through MCP or REST and return the SQL behind its answer. The article demonstrates the workflow on a sample database. [NVIDIA article](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/) · [Project repository](https://github.com/NVIDIA/auto-ontology)

## Six practical points

1. Use generated definitions as drafts. The build toolkit proposes concepts and relationships from schemas and other available context. Have a domain owner verify metric grain, join cardinality and exceptions before certifying anything used across dashboards or agents. [NVIDIA article](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/)
2. Review the supporting data and SQL together. In NVIDIA’s Wide World Importers walkthrough, the example query yields $588.80 from three invoice lines for one product in Pennsylvania in June 2015. The article also shows the agent identifying missing advertising-spend data when asked for return on ad spend. Pilot both a metric with a verified answer and a question the database cannot answer. [Sample and SQL](https://github.com/NVIDIA/auto-ontology) · [NVIDIA article](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/)
3. Compare the same questions, model and database against a schema-only baseline. The text-to-SQL evaluator executes the candidate and reference SQL and compares their results. Review questions that regress as well as those that improve. Measure token use and the time spent building, reviewing and updating the ontology in a separate cost calculation. [Evaluation repository](https://github.com/NVIDIA/auto-ontology-eval)
4. Read leaderboard scores in their exact settings. The BIRD-Interact result for Auto-Ontology with Claude Opus 5.5 is 24.9% for the 410-task Query track in agentic stress mode with follow-ups. The organizer’s public table data records 102/410 for that follow-up metric. BEAVER reports 14.1% execution accuracy for the same system and model under Setting 0, its end-to-end evaluation without subtask annotations. These submissions measure complete systems and do not isolate the effect of ontology context. [BIRD-Interact](https://bird-interact.github.io/) · [BEAVER](https://beaverbench.github.io/) · [NVIDIA results table](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/)
5. Test access boundaries separately from answer quality. The documented MCP tools are read-only, and the source connectors and data sent to models still need their own access controls. Verify who can query the data, what SQL and rows the agent can return, and which metadata or sample values reach model endpoints. [Project architecture](https://github.com/NVIDIA/auto-ontology/blob/main/docs/architecture.md)
6. Validate metric meaning after exchanging an ontology. Auto-Ontology supports import and export through Apache Ossie YAML. The converter documentation distinguishes common constructs from vendor-specific extensions and dialects. Check a sample set of measures, joins, and results after a round trip through the intended tools. [Apache Ossie converters](https://github.com/apache/ossie-converters)

## Sources and verification scope

- On December 18, 2026 JST, checked NVIDIA’s article, the project walkthrough and architecture, the comparison toolkit, Apache Ossie’s converter documentation, and both benchmark organizers’ public results. Also checked BIRD-Interact’s published table data for the metric behind 24.9%. [BIRD-Interact table data](https://bird-interact.github.io/script/task-category-results.js?v=20261213)
- The sample and benchmarks were not rerun. Improvements on a target dataset, tenant isolation, and preservation of semantics across tools remain unverified here.

Related notes cover [designing an ontology with Ontology Pipeline](2026-ogawa-ontology-pipeline.md) and [CI checks for BigQuery data agents](../articles/2026-google-cloud-bigquery-data-agent-cicd.md).

[Theme index](README.md)
