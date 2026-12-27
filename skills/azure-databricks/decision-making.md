# Azure Databricks — Decision Making

> This is a reference file for the main [SKILL.md](SKILL.md). This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

### Decision Making
| Topic | URL |
|-------|-----|
| Disable legacy Azure Databricks workspace features | https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/legacy-features |
| Plan migration from Standard to Premium tier workspaces in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/standard-tier |
| Manage and apply the Personal Compute policy | https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/personal-compute |
| Choose and manage classic vs serverless compute policies | https://learn.microsoft.com/en-us/azure/databricks/admin/compute-policies/ |
| Decide when to enable the Mission Critical add-on for Azure Databricks workspaces | https://learn.microsoft.com/en-us/azure/databricks/admin/mission-critical |
| Migrate Databricks identity from SCIM to AIM | https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim |
| Decide and configure Azure Databricks serverless workspaces | https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/serverless-workspaces |
| Migrate Knowledge Assistant agents to Genie Agents | https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant-migrate-to-genie-agents |
| Migrate agents from Model Serving to Databricks Apps | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/migrate-agent-to-apps |
| Choose structured retrieval tools for Databricks agents | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools |
| Choose replacements for legacy Databricks agent offerings | https://learn.microsoft.com/en-us/azure/databricks/agents/legacy/ |
| Use Databricks-provided MCPs with Unity Catalog governance | https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/built-in-mcp-services |
| Control Unity Gateway coding agent spending and budgets | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-costs |
| Use open-source models with coding agents to reduce cost | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-open-source-models |
| Compare supported coding and work agents in Unity Gateway | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-supported-agents |
| Track and analyze Unity Gateway AI spend by model and user | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability |
| Use Unity Gateway Insights to analyze agent usage | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/insights |
| Optimize coding agent costs with Smart Router | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/smart-router |
| Optimize and manage Databricks AI Search costs | https://learn.microsoft.com/en-us/azure/databricks/ai-search/cost-management |
| Decide and migrate from dbx to Databricks bundles | https://learn.microsoft.com/en-us/azure/databricks/archive/dev-tools/dbx/dbx-migrate |
| Migrate optimized LLM endpoints to provisioned throughput | https://learn.microsoft.com/en-us/azure/databricks/archive/machine-learning/migrate-provisioned-throughput |
| Decide when to use Databricks Light runtime | https://learn.microsoft.com/en-us/azure/databricks/archive/runtime/light |
| Plan migration of Databricks workloads to Spark 3.x | https://learn.microsoft.com/en-us/azure/databricks/archive/spark-3.x-migration/ |
| Select and configure the default Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/catalogs/default |
| Select Azure Databricks compute for workloads | https://learn.microsoft.com/en-us/azure/databricks/compute/choose-compute |
| Select and configure GPU-enabled Databricks compute | https://learn.microsoft.com/en-us/azure/databricks/compute/gpu |
| Select and connect Azure Databricks serverless compute | https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/ |
| Plan migration from classic to serverless Databricks compute | https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration |
| Choose serverless performance modes for jobs and pipelines | https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/performance-modes |
| Choose serverless configurations for streaming workloads | https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming |
| Size and manage Azure Databricks SQL warehouses | https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/warehouse-behavior |
| Choose the right Azure Databricks SQL warehouse type | https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/warehouse-types |
| Choose and configure Azure Databricks data connections | https://learn.microsoft.com/en-us/azure/databricks/connect/ |
| Evaluate file events for Unity Catalog external locations | https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/file-events-faq |
| Choose batch vs streaming in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/data-engineering/batch-vs-streaming |
| Choose the right ETL approach on Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/data-engineering/choose-etl-approach |
| Choose tables, views, and materialized views in Databricks | https://learn.microsoft.com/en-us/azure/databricks/data-engineering/tables-views |
| Choose between ABAC and table-level row filters in Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/abac-vs-rls-cm |
| Use impact analysis to assess downstream changes | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/impact-analysis |
| Choose managed vs external Unity Catalog assets | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/managed-versus-external |
| Choose and use evaluator models for guardrails | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/evaluator-models |
| Migrate legacy Unity Gateway guardrails to UC | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/migrate-legacy-guardrails |
| Upgrade legacy Databricks workspaces to Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/ |
| Plan and execute Azure Databricks UC-only migration | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/uc-only-migration |
| Select Databricks developer tools for common scenarios | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ |
| Manage Databricks usage dashboards via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/account-usage-dashboards-commands |
| Choose compute size for Databricks Apps workloads | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/compute-size |
| Use legacy Databricks Connect for older runtimes | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy |
| Migrate Python projects to Databricks Connect v2 | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/migrate |
| Migrate Scala workloads to Databricks Connect 13.3+ | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/migrate |
| Choose and use Databricks SDKs by language | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdks |
| Decide between CDKTF and Databricks Terraform provider | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf |
| Choose patterns for external access to Databricks data | https://learn.microsoft.com/en-us/azure/databricks/external-access/ |
| Use Compatibility Mode for external table access | https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode |
| Choose Unity Catalog integrations for external engines | https://learn.microsoft.com/en-us/azure/databricks/external-access/integrations |
| Choose and enable workspace vs account-level Genie One | https://learn.microsoft.com/en-us/azure/databricks/genie-one/enable-genie-one |
| Plan enterprise Genie usage tiers and budgets | https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide |
| Choose between Azure Databricks Free trial and Free Edition | https://learn.microsoft.com/en-us/azure/databricks/getting-started/free-trial-vs-free-edition |
| Plan Azure Databricks production setup journey | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/ |
| Choose Azure Databricks cloud tenant layout | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/before-you-start/cloud-tenant-ready |
| Decide Azure Databricks foundational layout | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/before-you-start/foundations |
| Design Unity Catalog data governance strategy | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/data-governance-strategy/ |
| Choose SQL vs Spark APIs for Lakeflow ingestion | https://learn.microsoft.com/en-us/azure/databricks/ingestion/ |
| Choose Auto Loader file detection modes | https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-detection-modes |
| Plan migration of existing data to Delta Lake on Databricks | https://learn.microsoft.com/en-us/azure/databricks/ingestion/data-migration/ |
| Understand Asana connector plans, tables, and history | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/asana-faq |
| Understand capabilities of Cribl Lakeflow connector | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/cribl-faq |
| Use CrowdStrike Falcon Event Stream connector effectively | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/crowdstrike-falcon-event-stream-faq |
| Plan GitLab connector usage across tiers | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/gitlab-faq |
| Resolve common Gmail connector usage questions | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/gmail-faq |
| Plan MySQL CDC ingestion with Lakeflow Connect | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/mysql |
| Plan Oracle CDC ingestion workflows in Databricks | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/oracle-integrated-overview |
| Plan PostgreSQL ingestion workflow in Lakeflow | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/postgresql |
| Answer SendGrid connector FAQs and plan requirements | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/sendgrid-faq |
| Answer common questions about the ServiceNow connector | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/servicenow-faq |
| Answer common Shopify Lakeflow connector questions | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/shopify-faq |
| Understand Snyk Audit Logs connector behavior and scope | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/snyk-audit-logs-faq |
| Use Square connector FAQ for usage decisions | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/square-faq |
| Use Strac connector FAQ for audit event ingestion | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/strac-faq |
| Answer Xero connector usage and subscription questions | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/xero-faq |
| Understand Zendesk Support connector concepts and pricing | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/zendesk-support-concepts |
| Understand Zip connector supported tables and usage | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/zip-faq |
| Choose Zerobus Ingest API protocols for producers | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-api-protocols |
| Select Zerobus Ingest message formats for workloads | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-message-types |
| Choose the right Microsoft Genie integration for Databricks | https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-genie |
| Migrate from Simba to Databricks ODBC Driver | https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/migration |
| Decide when to use serverless compute for Lakeflow Jobs | https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs |
| Migrate from Spark Submit tasks to JAR and notebook tasks | https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit |
| Apply cost optimization principles for Databricks | https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/ |
| Plan production Databricks deployments on Azure | https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/ |
| Design Databricks compute and workspace configuration | https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute |
| Design workspace strategy for Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/workspace-strategy |
| Choose Lakewatch scheduled vs streaming rules | https://learn.microsoft.com/en-us/azure/databricks/lakewatch/detections/choose-detection-rule-type |
| Assess MITRE ATT&CK coverage in Lakewatch | https://learn.microsoft.com/en-us/azure/databricks/lakewatch/detections/mitre-coverage |
| Choose programming languages for Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/languages/overview |
| Choose the right Lakeflow data loading pattern | https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/choose-pattern |
| Use materialized views effectively in Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/materialized-views |
| Select triggered or continuous mode for Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/pipeline-mode |
| Select serverless or classic compute for pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/serverless-vs-classic-compute |
| Choose between standalone and Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/standalone-pipelines |
| Choose and configure streaming tables in Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/streaming-tables |
| Understand migration from Delta Live Tables to Lakeflow | https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/where-is-dlt |
| Choose SQL or Python for Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-vs-python |
| Migrate from LIVE virtual schema to default mode | https://learn.microsoft.com/en-us/azure/databricks/ldp/live-schema |
| Choose and configure serverless Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/serverless |
| Choose and configure AI Runtime Python environments | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/develop-workloads/environment |
| Migrate classic Databricks GPU workloads to AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/migrate-classic-workloads |
| Decide between AI Runtime and classic Databricks compute | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/guides/why-ai-runtime |
| Choose distributed hyperparameter tuning options on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl-hyperparam-tuning/hyperopt-distributed-ml |
| Select best model types with Hyperopt and MLflow | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl-hyperparam-tuning/hyperopt-model-selection |
| Choose between Databricks Runtime ML and AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/databricks-runtime-ml |
| Choose Databricks Feature Store authoring strategy | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/ |
| Optimize Databricks Feature Store cost and usage | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management |
| Upgrade workspace feature tables to Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/upgrade-feature-table-to-uc |
| Use priority pay-per-token for latency-sensitive workloads | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/priority-mode |
| Plan and manage reserved provisioned throughput capacity | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/reserved-provisioned-throughput |
| Select Databricks foundation models by capabilities | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models |
| Choose and configure external models in Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/ |
| Decide and migrate models to Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc |
| Upgrade Databricks ML workflows to Unity Catalog models | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/upgrade-workflows |
| Choose Databricks options for batch model inference | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-inference/ |
| Migrate from legacy to serverless Databricks model serving | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/migrate-model-serving |
| Size and load test Databricks Model Serving endpoints | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/what-is-load-test |
| Decide when to use Spark vs. Ray on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/spark-ray-overview |
| Plan around Databricks AI model lifecycle policy | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/retired-models-policy |
| Plan migration paths to Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/migration/ |
| Assess and plan ETL pipeline migration to Databricks | https://learn.microsoft.com/en-us/azure/databricks/migration/etl |
| Select a path to migrate Parquet lakes to Delta Lake | https://learn.microsoft.com/en-us/azure/databricks/migration/parquet-to-delta-lake |
| Choose approaches to migrate platforms to Databricks | https://learn.microsoft.com/en-us/azure/databricks/migration/third-party |
| Plan enterprise data warehouse migration to lakehouse | https://learn.microsoft.com/en-us/azure/databricks/migration/warehouse-to-lakehouse |
| Migrate MLflow trace storage to Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/migrate-to-uc |
| Choose Lakebase backup and restore methods | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/backup-methods |
| Select Lakebase backend options for applications | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/build-applications |
| Plan one-time Postgres migrations to Lakebase | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/migrations |
| Select methods to move data in and out of Lakebase | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/move-data-in-and-out |
| Choose and manage Postgres versions in Lakebase | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-version-support |
| Choose Lakebase patterns and migration options | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/use-cases |
| Understand differences between Lakebase Autoscaling and Provisioned | https://learn.microsoft.com/en-us/azure/databricks/oltp/upgrade-to-autoscaling |
| Decide and migrate from Bloom filter indexes in Delta Lake | https://learn.microsoft.com/en-us/azure/databricks/optimizations/bloom-filters |
| Choose between WriteSerializable and Serializable isolation on Databricks | https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/isolation-levels |
| Choose pandas options and conversions on Databricks | https://learn.microsoft.com/en-us/azure/databricks/pandas/ |
| Choose the right Fabric–Databricks integration path | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/fabric |
| Choose and configure ADBC or ODBC drivers for Power BI–Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/adbc |
| Choose Databricks options for external data access | https://learn.microsoft.com/en-us/azure/databricks/query-federation/ |
| Federate another Databricks workspace and choose workflows | https://learn.microsoft.com/en-us/azure/databricks/query-federation/databricks |
| Plan Hive metastore federation and migration to Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts |
| Migrate legacy Databricks query federation to Lakehouse Federation | https://learn.microsoft.com/en-us/azure/databricks/query-federation/migrate |
| Select Salesforce connectors and use file sharing | https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud-file-sharing |
| Choose appropriate Azure Databricks preview release type | https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types |
| Understand Databricks Runtime versions and support | https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/ |
| Plan migration to Databricks Runtime 11.x | https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/11.x-migration |
| Plan migration to Databricks Runtime 12.x | https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/12.x-migration |
| Plan migration to Databricks Runtime 13.x | https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/13.x-migration |
| Plan migration to Databricks Runtime 14.x | https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/14.x-migration |
| Choose Databricks Runtime 16.4 LTS Scala variant | https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/16.4lts |
| Determine Databricks Runtime and feature support lifecycle | https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/databricks-runtime-ver |
| Decide on Databricks Runtime versions after end-of-support | https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/eos |
| Understand serverless DBU consumption by Azure Databricks SKU | https://learn.microsoft.com/en-us/azure/databricks/resources/pricing |
| Plan serverless connectivity to on-premises resources | https://learn.microsoft.com/en-us/azure/databricks/security/network/onprem/ |
| Select Databricks serverless connectivity options | https://learn.microsoft.com/en-us/azure/databricks/security/network/onprem/decision-options |
| Estimate and manage Azure Databricks networking costs | https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/cost-management |
| Use private network gateway for Databricks serverless connectivity | https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway |
| Choose VARIANT vs JSON strings in Databricks | https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant-json-diff |
| Decide between Spark Connect and Spark Classic | https://learn.microsoft.com/en-us/azure/databricks/spark/connect-vs-classic |
| Decide between SparkR and sparklyr on Databricks | https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-vs-sparklyr |
| Decide alternatives to deprecated Bloom filter indexes | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-create-bloomfilter-index |
| Use SYNC to upgrade Hive tables to Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-sync |
| Choose standalone materialized views vs pipelines | https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/ |
| Choose REPLACE WHERE flows vs materialized views | https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/replace-where-vs-materialized-views |
| Choose and size SQL warehouses for Databricks alerts | https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/compute |
| Choose synchronous vs asynchronous state checkpointing | https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/async-checkpointing |
| Select deduplication methods for Databricks streaming | https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/deduplication |
| Choose Structured Streaming output modes on Databricks | https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode |
| Configure Databricks Structured Streaming triggers | https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/triggers |
| Apply liquid clustering instead of partitions or Z-order | https://learn.microsoft.com/en-us/azure/databricks/tables/clustering |
| Use Unity Catalog foreign tables for federated data | https://learn.microsoft.com/en-us/azure/databricks/tables/foreign |
| Decide when to partition Databricks tables | https://learn.microsoft.com/en-us/azure/databricks/tables/partitions |
| Choose appropriate Azure Databricks table types | https://learn.microsoft.com/en-us/azure/databricks/tables/tables-concepts |
| Select Unity Catalog managed, external, or foreign tables | https://learn.microsoft.com/en-us/azure/databricks/tables/types |
| Choose BI connection patterns for metric views | https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/bi-tools |
| Choose aggregated vs unaggregated metric view materializations | https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/choose-materialization-type |
| Decide between volumes and FILE tables in Databricks | https://learn.microsoft.com/en-us/azure/databricks/unstructured/volumes-or-tables |
