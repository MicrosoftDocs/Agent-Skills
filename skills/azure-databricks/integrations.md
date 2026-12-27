# Azure Databricks — Integrations & Coding Patterns

> This is a reference file for the main [SKILL.md](SKILL.md). This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Track Databricks model serving costs with system tables | https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/model-serving-cost |
| Analyze serverless compute costs via billing system tables | https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/serverless-billing |
| Monitor Databricks default storage costs via system tables | https://learn.microsoft.com/en-us/azure/databricks/admin/usage/default-storage |
| Query Databricks billable usage system table for costs | https://learn.microsoft.com/en-us/azure/databricks/admin/usage/system-tables |
| Migrate SCIM identity scripts to Azure Databricks IAM v2 | https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/migrate-to-iam-v2 |
| Add Databricks sessions and memory to existing Python agents | https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial |
| Use Databricks legacy managed memory REST API | https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-store-api |
| Enable code execution tools via sandbox MCP | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/code-interpreter-tools |
| Create Unity Catalog function-based agent tools | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool |
| Build multi-agent systems with Genie and LangGraph | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/multi-agent-genie |
| Build Databricks Apps agents with the deprecated Supervisor API | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/supervisor-api-app |
| Call MCP tools from custom Python agents | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools |
| Integrate Databricks Apps with MCP tools securely | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools-in-app |
| Query AI Search indexes with Databricks MCP server | https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/ai-search |
| Run AI-generated SQL via Databricks SQL MCP server | https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/databricks-sql |
| Query Genie Agent via MCP server on Databricks | https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/genie-agent |
| Use Genie One MCP server to ground external agents | https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/genie-mcp |
| Call external REST APIs via Unity Catalog connections proxy | https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/rest-api-proxy |
| Expose Unity Catalog functions as MCP tools | https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/uc-functions |
| Integrate Unity Ontology MCP tools with external agents | https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/unity-ontology |
| Query Databricks agents via invocation APIs | https://learn.microsoft.com/en-us/azure/databricks/agents/query-llms |
| Connect coding agents to Unity Gateway Skills via CLI | https://learn.microsoft.com/en-us/azure/databricks/agents/uc-skills/use-uc-skills |
| Connect ChatGPT desktop via Codex agent to Unity Gateway | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-chatgpt-desktop |
| Connect Claude Code to Unity Gateway models and tools | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-claude |
| Configure Claude desktop with Unity Gateway and Anthropic relay | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-claude-desktop |
| Connect Codex CLI to Unity Gateway models and skills | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex |
| Connect GitHub Copilot clients to Unity Gateway models | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-copilot |
| Integrate Cursor IDE with Unity Gateway models and tools | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-cursor |
| Connect Gemini CLI to Unity Gateway models and tools | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-gemini |
| Add MCP tools and shared skills to coding agents | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-mcp-skills |
| Configure OpenCode to use Unity Gateway models and skills | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-opencode |
| Connect Pi agents to Unity Gateway models and skills | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-pi |
| Run coding agents through Unity Gateway CLI | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-quickstart |
| Query Databricks model services via unified APIs | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/query-model-services |
| Manage Unity Catalog skills via APIs and SDKs | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference |
| Integrate Claude OpenTelemetry traces with Databricks | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/trace-claude-requests |
| Use AI Search example notebooks for integrations | https://learn.microsoft.com/en-us/azure/databricks/ai-search/example-notebooks |
| Query Databricks AI Search indexes via SDK, REST, and SQL | https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search |
| Integrate AI Search with OpenAI embedding models | https://learn.microsoft.com/en-us/azure/databricks/ai-search/vector-search-external-embedding-model-example |
| Use GTE foundation embeddings with AI Search | https://learn.microsoft.com/en-us/azure/databricks/ai-search/vector-search-foundation-embedding-model-gte-example |
| Use Databricks AI Search Python SDK for endpoints and indexes | https://learn.microsoft.com/en-us/azure/databricks/ai-search/vector-search-python-sdk-example |
| Stream from Azure Blob using legacy AQS connector | https://learn.microsoft.com/en-us/azure/databricks/archive/azure/aqs |
| Read and write data between Databricks and Azure Cosmos DB | https://learn.microsoft.com/en-us/azure/databricks/archive/azure/cosmosdb |
| Stream data from Databricks to Azure Synapse with Structured Streaming | https://learn.microsoft.com/en-us/azure/databricks/archive/azure/stream-synapse |
| Configure legacy PolyBase connector between Databricks and Synapse | https://learn.microsoft.com/en-us/azure/databricks/archive/azure/synapse-polybase |
| Connect Azure Databricks to Amazon Redshift | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/amazon-redshift |
| Use Amazon S3 Select connector with Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/amazon-s3-select |
| Connect Azure Databricks to Google BigQuery | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/bigquery |
| Connect Cassandra to Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/cassandra |
| Integrate Couchbase with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/couchbase |
| Use Databricks JDBC connector between workspaces | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/databricks |
| Read and write data to Elasticsearch from Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/elasticsearch |
| Configure JDBC connections from Azure Databricks to external databases | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/jdbc |
| Query MariaDB from Azure Databricks using JDBC | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/mariadb |
| Read and write data to MongoDB Atlas from Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/mongodb |
| Query MySQL from Azure Databricks using JDBC | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/mysql |
| Connect Azure Databricks to Neo4j using neo4j-spark-connector | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/neo4j |
| Query PostgreSQL from Azure Databricks using JDBC | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/postgresql |
| Use Azure Databricks Snowflake connector for I/O | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/snowflake |
| Use spark-xml library with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/spark-xml-library |
| Use the Apache Spark connector for Azure SQL Database and SQL Server in Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/sql-databases-azure |
| Connect Azure Databricks to SQL Server using JDBC | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/sql-server |
| Enable SQL Server CDC for Databricks ingestion | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/sql-server-cdc |
| Enable SQL Server change tracking for Databricks connector | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/sql-server-ct |
| Configure legacy SQL Server DDL capture for Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/sql-server-ddl-legacy |
| Integrate Azure Databricks with Azure Synapse Analytics | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/synapse-analytics |
| Connect Azure Databricks to Azure Synapse dedicated SQL pool | https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/synapse-analytics-dedicated-pool |
| Use legacy Databricks clusters CLI commands | https://learn.microsoft.com/en-us/azure/databricks/archive/dev-tools/cli/clusters-cli |
| Run and manage Databricks jobs with legacy CLI | https://learn.microsoft.com/en-us/azure/databricks/archive/dev-tools/cli/jobs-cli |
| Work with Databricks repos via the legacy CLI | https://learn.microsoft.com/en-us/azure/databricks/archive/dev-tools/cli/repos-cli |
| Manage Databricks job runs with the legacy CLI | https://learn.microsoft.com/en-us/azure/databricks/archive/dev-tools/cli/runs-cli |
| Manage Databricks workspace objects with legacy CLI | https://learn.microsoft.com/en-us/azure/databricks/archive/dev-tools/cli/workspace-cli |
| Develop Databricks code with dbx in Visual Studio Code | https://learn.microsoft.com/en-us/azure/databricks/archive/dev-tools/dbx/ide-how-to |
| Connect Azure Databricks to Excel via ODBC | https://learn.microsoft.com/en-us/azure/databricks/archive/integrations/excel |
| Import external Hive tables stored in cloud storage into Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/hive-tables |
| Use Koalas (pandas API on Spark) in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/koalas |
| Use ai_generate_text in Databricks SQL for reviews | https://learn.microsoft.com/en-us/azure/databricks/archive/machine-learning/ai-generate-text-example |
| Enable Databricks inference tables via REST API | https://learn.microsoft.com/en-us/azure/databricks/archive/machine-learning/enable-model-serving-inference-tables |
| Convert Spark Parquet data to Petastorm datasets | https://learn.microsoft.com/en-us/azure/databricks/archive/machine-learning/petastorm |
| Run distributed training with Horovod on Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/machine-learning/train-model/horovod |
| Launch HorovodRunner distributed jobs on Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/machine-learning/train-model/horovod-runner |
| HorovodRunner CNN training examples on Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/machine-learning/train-model/horovod-runner-examples |
| Use horovod.spark for distributed deep learning | https://learn.microsoft.com/en-us/azure/databricks/archive/machine-learning/train-model/horovod-spark |
| Run Hugging Face NLP inference on Databricks with Spark | https://learn.microsoft.com/en-us/azure/databricks/archive/machine-learning/train-model/model-inference-nlp |
| Use spark-tensorflow-distributor for distributed TensorFlow | https://learn.microsoft.com/en-us/azure/databricks/archive/machine-learning/train-model/spark-tf-distributor |
| Track MLflow experiments in Java and Scala on Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/mlflow/quick-start-java-scala |
| Track ML experiments with MLflow in R on Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/mlflow/quick-start-r |
| Export and import ML models with MLeap on Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/model-export/mleap-model-export |
| Track PySpark training and save models as MLeap | https://learn.microsoft.com/en-us/azure/databricks/archive/model-export/tracking-ex-pyspark |
| Access Amazon S3 from Azure Databricks using DBFS | https://learn.microsoft.com/en-us/azure/databricks/archive/storage/amazon-s3 |
| Connect Azure Databricks to Data Lake Storage via OAuth | https://learn.microsoft.com/en-us/azure/databricks/archive/storage/tutorial-azure-storage |
| Configure legacy WASB driver for Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/archive/storage/wasb-blob |
| Manage Databricks Sandboxes via Python SDK | https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/sandbox-usage-guide |
| Connect apps and agents to Lakehouse Real-Time warehouses | https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time-applications |
| Run shell commands using Azure Databricks web terminal | https://learn.microsoft.com/en-us/azure/databricks/compute/web-terminal |
| Create JDBC connection to Workday Live Data Query | https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection-workday |
| Use Spark data sources with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources |
| Configure Databricks access to ADLS and Blob Storage | https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage |
| Integrate Azure Databricks with Google Cloud Storage | https://learn.microsoft.com/en-us/azure/databricks/connect/storage/gcs |
| Use Kafka as source or sink in Databricks streaming | https://learn.microsoft.com/en-us/azure/databricks/connect/streaming/kafka/ |
| Subscribe to Google Pub/Sub with Structured Streaming | https://learn.microsoft.com/en-us/azure/databricks/connect/streaming/pub-sub |
| Configure Apache Pulsar streaming integration in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/connect/streaming/pulsar |
| Configure Unity Catalog external location for DBFS root | https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-dbfs-root |
| Use custom calculation functions in Databricks dashboards | https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference |
| Author LOD expressions for Databricks dashboards | https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail |
| Embed Databricks dashboards into external apps | https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/ |
| Use Azure Databricks dashboard REST CRUD APIs | https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api |
| Manage Databricks dashboard permissions via Workspace API | https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/manage-permissions |
| Automate Databricks dashboards with Workspace APIs | https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api |
| Apply ABAC policies to OpenSharing data recipients | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/opensharing |
| Create Databricks data profiles using SDK and API | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api |
| Update Databricks jobs after upgrading to Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/jobs-update |
| Configure external guardrail enforcement via Unity Gateway | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies |
| External guardrail HTTP API contract for Unity Gateway | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policy-api |
| Implement custom Python guardrail policies in Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/python-policies |
| Use MERGE to upsert into Delta Lake tables | https://learn.microsoft.com/en-us/azure/databricks/delta/merge |
| Build a Python UDF custom operator for Designer | https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-compound-interest-udf |
| Build Gmail email sender custom operator for Designer | https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender |
| Implement K-means clustering UDTF operator in Designer | https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf |
| Create SQL UDF operator to send Slack messages | https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-send-slack-message-sql-udf |
| Implement logic for Lakeflow custom operators | https://learn.microsoft.com/en-us/azure/databricks/designer/write-operator-logic |
| Use private artifacts in Databricks bundles | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/artifact-private |
| Run Databricks CLI from Azure Cloud Shell | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/databricks-cli-from-azure-cloud-shell |
| Manage custom OAuth app integrations via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/account-custom-app-integration-commands |
| Manage Unity Catalog catalogs via Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/catalogs-commands |
| Use Databricks CLI external-lineage commands | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/external-lineage-commands |
| Manage external metadata in Unity Catalog CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/external-metadata-commands |
| Manage Databricks feature store via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/feature-engineering-commands |
| Perform Databricks fs and DBFS operations via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/fs-commands |
| Use Databricks CLI genie command group | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/genie-commands |
| Configure Git credentials using Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/git-credentials-commands |
| Configure global init scripts with Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/global-init-scripts-commands |
| Manage Databricks instance pools via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/instance-pools-commands |
| Create and manage Databricks jobs via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/jobs-commands |
| Manage Databricks Knowledge Assistants via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/knowledge-assistants-commands |
| Manage Databricks Labs applications with CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/labs-commands |
| Manage Lakeview dashboards using Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/lakeview-commands |
| Use lakeview-embedded CLI for dashboard embedding | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/lakeview-embedded-commands |
| Use lakewatch commands in Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/lakewatch-commands |
| Install and manage libraries via Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/libraries-commands |
| Manage Workspace Model Registry via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/model-registry-commands |
| Manage notification destinations via Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/notification-destinations-commands |
| Create and manage online tables via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/online-tables-commands |
| Manage pipelines with Databricks CLI commands | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/pipelines-commands |
| Control Lakebase Postgres via Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/postgres-commands |
| Manage marketplace exchange filters via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/provider-exchange-filters-commands |
| Manage Databricks Marketplace exchanges via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/provider-exchanges-commands |
| Manage Databricks Marketplace provider files via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/provider-files-commands |
| Manage Databricks Marketplace listings via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/provider-listings-commands |
| Manage Marketplace personalization requests via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/provider-personalization-requests-commands |
| Manage provider analytics dashboards via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/provider-provider-analytics-dashboards-commands |
| Manage Databricks Marketplace providers via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/provider-providers-commands |
| Use Databricks CLI providers commands for OpenSharing | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/providers-commands |
| Connect to Lakebase Postgres with Databricks CLI psql | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/psql-command |
| Manage data quality monitors with quality-monitor-v2 CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/quality-monitor-v2-commands |
| Create and manage quality monitors via Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/quality-monitors-commands |
| Manage Databricks SQL queries using CLI commands | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/queries-commands |
| Use deprecated queries-legacy commands in Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/queries-legacy-commands |
| Access SQL query history with Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/query-history-commands |
| Retrieve recipient activation info via Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/recipient-activation-commands |
| Manage recipient federation policies with Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/recipient-federation-policies-commands |
| Manage Unity Catalog share recipients using CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/recipients-commands |
| Manage Unity Catalog registered models via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/registered-models-commands |
| Manage Databricks Git repos with CLI commands | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/repos-commands |
| Use Databricks CLI sandbox command group | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/sandbox-commands |
| Manage Unity Catalog schemas with Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/schemas-commands |
| Create and manage Databricks serving endpoints via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/serving-endpoints-commands |
| Manage Unity Catalog shares using Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/shares-commands |
| Configure storage credentials via Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/storage-credentials-commands |
| Sync local files to Databricks workspace using CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/sync-commands |
| Manage system schemas using Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/system-schemas-commands |
| Administer Unity Catalog tables with Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/tables-commands |
| Use Databricks CLI vector-search-endpoints commands | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/vector-search-endpoints-commands |
| Manage AI Search indexes with Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/vector-search-indexes-commands |
| Retrieve Databricks CLI version information | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/version-command |
| Manage Unity Catalog volumes with Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/volumes-commands |
| Control SQL warehouses using Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/warehouses-commands |
| Configure Unity Catalog workspace bindings via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/workspace-bindings-commands |
| Manage Databricks workspace files via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/workspace-commands |
| Update Databricks workspace settings with CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/workspace-conf-commands |
| Manage workspace entity tag assignments via CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/workspace-entity-tag-assignments-commands |
| Integrate Databricks Apps with AI Search indexes | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/vector-search |
| Use Databricks Utilities via Databricks Connect for Python | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/databricks-utilities |
| Python code patterns using Databricks Connect | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/examples |
| Build local Python Databricks apps with Connect | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-apps |
| Implement Python UDFs with Databricks Connect | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf |
| Use sparklyr with Databricks Connect for R | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/r/ |
| Use Databricks Utilities via Databricks Connect for Scala | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/databricks-utilities |
| Scala code patterns using Databricks Connect | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/examples |
| Run Scala UDFs with Databricks Connect | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/udf |
| Run SQL on Databricks warehouses with SQL CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-sql-cli |
| Configure JetBrains DataGrip to work with Databricks | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/datagrip |
| Configure DBeaver connections to Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/dbeaver |
| Use the Databricks SQL Driver for Go | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver |
| Use the Databricks SQL Driver for Node.js | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver |
| Connect Python pyodbc to Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/pyodbc |
| Use Databricks SQL Connector for Python | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector |
| Use English SDK to generate PySpark objects | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-english |
| Automate Azure Databricks with Go SDK | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-go |
| Automate Azure Databricks with Java SDK | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-java |
| Automate Databricks with JavaScript SDKs | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-javascript |
| Automate Azure Databricks with the Python SDK | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python |
| Automate Databricks with the R SDK | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-r |
| Use Databricks SQL Statement Execution REST API | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial |
| Use the Databricks SQLAlchemy dialect with Databricks | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqlalchemy |
| Use Databricks SQLTools driver in VS Code | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqltools-driver |
| Manage Azure Databricks with Terraform provider | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/ |
| Create Databricks clusters, notebooks, jobs with Terraform | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cluster-notebook-job |
| Provision Azure Databricks service principals with Terraform | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/service-principals |
| Use Databricks models via Unity Gateway in VS Code Chat | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/chat |
| Debug Python and notebooks with Databricks Connect | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/databricks-connect |
| Run and debug Databricks notebooks via Databricks Connect | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/notebooks |
| Run Python tests on Databricks using the IDE extension | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/pytest |
| Integrate Iceberg clients with Unity Catalog tables | https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg |
| Use Unity REST API from external Delta clients | https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest |
| Query Unity Catalog views from external engines | https://learn.microsoft.com/en-us/azure/databricks/external-access/views |
| Use Databricks file APIs across storage locations | https://learn.microsoft.com/en-us/azure/databricks/files/ |
| Unzip and read compressed files in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/files/unzip-files |
| Programmatically manage Databricks workspace files | https://learn.microsoft.com/en-us/azure/databricks/files/workspace-interact |
| Integrate Genie Agents via Genie API | https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api |
| Integrate Genie Agents with MCP tools and sources | https://learn.microsoft.com/en-us/azure/databricks/genie-agents/external-tools |
| Manage Genie Agents programmatically with API | https://learn.microsoft.com/en-us/azure/databricks/genie-agents/manage-using-api |
| Configure GitHub search integration for Genie Code | https://learn.microsoft.com/en-us/azure/databricks/genie-code/github-mcp |
| Integrate applications with Genie One API for data Q&A | https://learn.microsoft.com/en-us/azure/databricks/genie-one/api |
| Connect Azure Databricks to governed data sources | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/access-your-data/ |
| Ingest databases and SaaS data with Lakeflow Connect | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/access-your-data/managed-connectors/ |
| Ingest database changes via Lakeflow CDC connectors | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/access-your-data/managed-connectors/cdc |
| Ingest database rows with query-based Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/access-your-data/managed-connectors/query-based |
| Auto Loader patterns for common data formats | https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/patterns |
| Use COPY INTO to load cloud storage data into Delta | https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/copy-into/ |
| Load data with COPY INTO using Unity Catalog volumes | https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/copy-into/unity-catalog |
| Incrementally clone Parquet/Iceberg to Delta Lake | https://learn.microsoft.com/en-us/azure/databricks/ingestion/data-migration/clone-parquet |
| Convert Parquet and Iceberg tables to Delta Lake | https://learn.microsoft.com/en-us/azure/databricks/ingestion/data-migration/convert-to-delta |
| Use Databricks APIs to ingest from Google Drive | https://learn.microsoft.com/en-us/azure/databricks/ingestion/google-drive |
| Use the Adobe Analytics Lakeflow connector | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/adobe-analytics |
| Configure Dynamics 365 connector options in Lakeflow | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/d365-reference |
| Use GitHub connector reference options and tables | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/github-reference |
| Use Gmail connector reference tables and schemas | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/gmail-reference |
| Configure GA4 and BigQuery for Databricks ingestion | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/google-analytics-source-setup |
| Configure OAuth for HubSpot Databricks ingestion | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/hubspot-source-setup |
| Build integrated SQL Server CDC pipelines in Lakeflow | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/sql-server-integrated-pipeline |
| Use Databricks Lakeflow Connect SQL Server connector | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/sql-server-reference |
| Use Lakeflow Connect Twilio connector with Databricks | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/twilio |
| Build Lakeflow Connect pipelines for Twilio data | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/twilio-pipeline |
| Run SQL queries on Zerobus OpenTelemetry Delta tables | https://learn.microsoft.com/en-us/azure/databricks/ingestion/opentelemetry/queries |
| Configure SFTP ingestion with Lakeflow Auto Loader | https://learn.microsoft.com/en-us/azure/databricks/ingestion/sftp |
| Ingest SharePoint files with Databricks APIs | https://learn.microsoft.com/en-us/azure/databricks/ingestion/sharepoint |
| Ingest semi-structured data with VARIANT type | https://learn.microsoft.com/en-us/azure/databricks/ingestion/variant |
| Ingest data via Arrow Flight into Zerobus Ingest | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-arrow-flight |
| Ingest data into Unity Catalog with Zerobus | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-ingest |
| Configure Cribl Stream destination for Zerobus Ingest | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/cribl-stream |
| Configure Datadog pipelines to send logs via Zerobus | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/datadog-observability-pipelines |
| Stream Debezium Server CDC events to Zerobus Ingest | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/debezium |
| Load dltHub pipelines into Zerobus Ingest via Python SDK | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/dlt |
| Replicate source tables to Zerobus Ingest with Filament | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/filament |
| Forward Google ADK agent traces to Zerobus via OTLP | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/google-adk |
| Send telemetry to Zerobus Ingest using Grafana Alloy | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/grafana-alloy |
| Stream Hightouch events to Unity Catalog via Zerobus | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/hightouch |
| Send LangChain and LangGraph traces to Zerobus via OpenInference | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/langchain-openinference |
| Log LiteLLM Gateway requests to Zerobus Ingest tables | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/litellm |
| Configure Litmus Edge to send data to Zerobus Ingest | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/litmus-edge |
| Send LlamaIndex traces to Zerobus Ingest via OTEL | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/llamaindex |
| Use MATLAB Interface to write to Zerobus Ingest | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/mathworks-matlab |
| Publish MQTT client data to Zerobus Ingest tables | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/mqtt-clients |
| Send Apache NiFi flows to Zerobus Ingest via REST | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/nifi |
| Send Node-RED flow data to Zerobus Ingest via MQTT | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/node-red |
| Forward OpenLIT traces and metrics to Zerobus Ingest | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/openlit |
| Configure OpenTelemetry Collector to send data to Zerobus Ingest | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/otel-collector |
| Send syslog-ng logs to Zerobus Ingest via OpenTelemetry | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/syslog-ng |
| Export Telegraf metrics to Zerobus Ingest using OTEL output | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/telegraf |
| Configure Twilio Data Destinations with Zerobus Ingest | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/twilio-data-destinations |
| Use Vector databricks_zerobus sink to write to Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-integrations/vector |
| Use Kafka-compatible producer APIs with Zerobus Ingest | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-kafka |
| Publish MQTT v5 JSON messages to Zerobus Ingest | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-mqtt |
| Configure dbt Core SSO with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/integrations/configure-oauth-dbt |
| Use the Azure Databricks Excel Add-in to access Lakehouse data | https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/ |
| Use Genie One in Excel to query Databricks data and sheets | https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/genie |
| Import and query Databricks data with the Excel Add-in | https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/query-data |
| Write Excel data back to Unity Catalog with the Databricks Add-in | https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/write-back |
| Use Databricks Connector for Google Sheets | https://learn.microsoft.com/en-us/azure/databricks/integrations/google-sheets/ |
| Connect Google Sheets to Azure Databricks with connector | https://learn.microsoft.com/en-us/azure/databricks/integrations/google-sheets/connect |
| Schedule Databricks data refreshes in Google Sheets | https://learn.microsoft.com/en-us/azure/databricks/integrations/google-sheets/schedule-refresh |
| Write back from Google Sheets to Databricks tables | https://learn.microsoft.com/en-us/azure/databricks/integrations/google-sheets/write-back |
| Use Databricks ODBC and JDBC drivers | https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-odbc-bi |
| Use the open source Databricks JDBC Driver | https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/ |
| Set up Databricks connections using JDBC Driver | https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/configure |
| Use JDBC metadata for Databricks metric views | https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/metadata |
| Use Databricks JDBC Java API for async queries | https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/reference |
| Manage Unity Catalog volumes via Databricks JDBC | https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/volumes |
| Use legacy Simba JDBC Driver with Databricks | https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/ |
| Test applications using the Simba JDBC Driver | https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/testing |
| Manage Unity Catalog volume files via Simba JDBC | https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/volumes |
| Connect Lovable apps to Databricks with OAuth M2M | https://learn.microsoft.com/en-us/azure/databricks/integrations/lovable |
| Add Genie MCP server as a tool in Microsoft Foundry | https://learn.microsoft.com/en-us/azure/databricks/integrations/microsoft-foundry |
| Connect Databricks Genie to Microsoft Copilot Cowork | https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-cowork |
| Integrate Databricks Genie with Microsoft 365 Copilot | https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-m365-copilot |
| Use Azure Databricks data and Genie Agents in Microsoft Copilot Studio | https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/copilot-studio |
| Create Azure Databricks connections in Microsoft Power Platform | https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/setup |
| Use the Databricks Genie app in Microsoft Teams for data Q&A | https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams |
| Connect to Databricks with the ODBC Driver | https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/ |
| Connect Python and R clients to Databricks via ODBC | https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/connect-databricks-excel-python-r |
| Manage Unity Catalog volume files via Databricks ODBC | https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/volumes |
| Connect Replit-hosted apps to Databricks with OAuth | https://learn.microsoft.com/en-us/azure/databricks/integrations/replit |
| Orchestrate Lakeflow Jobs with Apache Airflow | https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs |
| Run Java and Scala JAR tasks on serverless Jobs | https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows |
| Access Lakeflow job parameters from task code | https://learn.microsoft.com/en-us/azure/databricks/jobs/parameter-use |
| Create and use Lakeflow Integrations tasks in jobs | https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/lakeflow-integrations |
| Author Lakeflow Integrations with Python API and YAML | https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/lakeflow-integrations-reference |
| Orchestrate Power BI semantic model refresh with Lakeflow Jobs | https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/powerbi |
| Configure Lakewatch alert export destinations | https://learn.microsoft.com/en-us/azure/databricks/lakewatch/alerts/alert-destinations/ |
| Export Lakewatch alerts and errors to Jira | https://learn.microsoft.com/en-us/azure/databricks/lakewatch/alerts/alert-destinations/jira |
| Open PagerDuty incidents from Lakewatch alerts | https://learn.microsoft.com/en-us/azure/databricks/lakewatch/alerts/alert-destinations/pagerduty |
| Export Lakewatch alerts to ServiceNow incidents | https://learn.microsoft.com/en-us/azure/databricks/lakewatch/alerts/alert-destinations/servicenow |
| Send Lakewatch alerts to Slack channels | https://learn.microsoft.com/en-us/azure/databricks/lakewatch/alerts/alert-destinations/slack |
| Send Lakewatch alerts to Microsoft Teams | https://learn.microsoft.com/en-us/azure/databricks/lakewatch/alerts/alert-destinations/teams |
| Trigger Tines stories from Lakewatch alerts | https://learn.microsoft.com/en-us/azure/databricks/lakewatch/alerts/alert-destinations/tines |
| Export Lakewatch alerts via HTTPS webhooks | https://learn.microsoft.com/en-us/azure/databricks/lakewatch/alerts/alert-destinations/webhook |
| Use Lakewatch API connectors with Unity Catalog connections | https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/api-connectors |
| Configure Netskope log ingestion with Lakewatch API | https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/netskope |
| Ingest SentinelOne activity logs into Lakewatch | https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/sentinelone |
| Use ai_query function with Databricks models | https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-query |
| Build Databricks batch inference pipelines with AI Functions | https://learn.microsoft.com/en-us/azure/databricks/large-language-models/batch-inference-pipelines |
| Implement custom API ingestion in Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion |
| Use AUTO CDC APIs in Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc |
| Define Lakeflow datasets with Python decorators | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/definition-function |
| Use @append_flow for Lakeflow streaming backfills | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-append-flow |
| Use create_auto_cdc_flow for Lakeflow CDC processing | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes |
| Use create_auto_cdc_from_snapshot_flow for CDC snapshots | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes-from-snapshot |
| Route streams with Lakeflow create_auto_router | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-create-auto-router |
| Create managed tables with create_table in pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-create-table |
| Implement foreach_batch_sink for custom streaming logic | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-foreach-batch-sink |
| Implement foreach_sink for streaming rows in Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-foreach-sink |
| Define materialized views with @materialized_view | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-materialized-view |
| Implement MERGE flows with @merge_flow | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-merge-flow |
| Define REPLACE USING flows with @dp.replace_flow | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-replace-flow |
| Register sinks with create_sink in Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-sink |
| Create streaming tables with create_streaming_table | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-streaming-table |
| Define streaming tables with @table decorator | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-table |
| Use @update_flow for real-time Lakeflow sinks | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-update-flow |
| Create temporary views with @temporary_view | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-view |
| Apply CDC to streaming tables with AUTO CDC INTO | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-apply-changes-into |
| Create temporary views with SQL in pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-temporary-view |
| Use partial schema inference in Python Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/partial-schema-inference |
| Develop Lakeflow pipelines using Python APIs | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev |
| Generate Lakeflow pipelines from metadata with sdp-meta | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sdp-meta |
| Develop Lakeflow pipelines using SQL statements | https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev |
| Implement Lakeflow pipeline event hooks in Python | https://learn.microsoft.com/en-us/azure/databricks/ldp/event-hooks |
| Ingest Event Hubs data via Kafka in Lakeflow | https://learn.microsoft.com/en-us/azure/databricks/ldp/event-hubs |
| Expose Lakeflow datasets to external Delta/Iceberg | https://learn.microsoft.com/en-us/azure/databricks/ldp/external-access |
| Use ForEachBatch sink for custom streaming writes | https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-batch |
| Use ForEach sinks to write rows to custom destinations | https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-sink |
| Configure Lakeflow sinks to Delta and Kafka | https://learn.microsoft.com/en-us/azure/databricks/ldp/ldp-sinks |
| Create Unity Catalog managed Iceberg datasets for external engines | https://learn.microsoft.com/en-us/azure/databricks/ldp/managed-iceberg |
| Use notebook-scoped Python libraries in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-python-libraries |
| Run AI Runtime workloads in custom Docker images | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/connecting/cli/docker-images |
| Push Docker images to Databricks Artifact Registry via CLI | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/connecting/cli/image-push |
| Run distributed training with Databricks AI Runtime SDK | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/connecting/distributed-training |
| Use coding agents with Databricks AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/develop-workloads/coding-agents/ |
| Load training data via Unity Catalog on AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/develop-workloads/dataloading |
| Stream Unity Catalog tables into PyTorch with UCDataset | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/develop-workloads/load-uc-tables |
| Run Ray workloads on AI Runtime GPUs | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/develop-workloads/ray |
| Distributed DeepSpeed training on Databricks GPUs | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-deepspeed |
| Run distributed H100 GPU workloads with Databricks AI Runtime SDK | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-api-h100-starter |
| Train CNN image classifier on AI Runtime GPUs | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-cnn-mnist |
| Distributed fine-tune OpenAI gpt-oss-20b on AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-gpt-oss-20b |
| PyTorch FSDP distributed training on Databricks AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-pytorch-fsdp |
| Fine-tune Llama-3.2-3B with Unsloth and LoRA on AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth |
| Distributed Unsloth finetuning of Llama-3.2-3B on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth-distributed |
| Fully fine-tune Qwen3-4B on Databricks AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3-4b |
| Fine-tune and serve Qwen3.5-0.8B with AI Runtime and vLLM | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3.5-0.8b |
| Distributed SFT of GPT-OSS 120B with DDP/FSDP on AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-gpt-oss-120b-ddp-fsdp |
| Fine-tune Olmo3 7B with Axolotl and QLoRA on AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-olmo3-7b-lora-axolotl |
| Qwen2.5-32B batch inference with Ray Data and vLLM | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-raydata-vllm-batch-inference |
| Train RetinaNet object detector on AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-retinanet-image-detection-model-training |
| Reinforcement learn Gemma4-2B with Unsloth on AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-rl-gemma4-2b |
| Fine-tune Llama 3.2 1B on Databricks AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b |
| Time series forecasting with GluonTS on AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101 |
| Batch speech-to-text with Whisper large-v3-turbo on AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-whisper-batch-inference |
| Parallelize Hyperopt tuning with Spark and MLflow | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl-hyperparam-tuning/hyperopt-spark-mlflow-integration |
| Integrate Optuna with MLflow on Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl-hyperparam-tuning/optuna |
| Use AutoML Python API for classification on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/classification-train-api |
| Integrate Databricks Feature Store with AutoML | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/feature-store-integration |
| Use AutoML Python API for forecasting on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/forecasting-train-api |
| Use AutoML Python API for regression on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/regression-train-api |
| Use automatic feature lookup in Model Serving | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/automatic-feature-lookup |
| Deploy and query Databricks feature serving endpoints | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-serving-tutorial |
| Define Databricks Feature Views from diverse sources | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views |
| Use Databricks Feature Views API for ML features | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference |
| Implement on-demand feature computation in Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features |
| Publish features to external online stores | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/publish-features |
| Use the Databricks Feature Engineering Python client | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/python-api |
| Use feature serving for structured RAG on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/rag |
| Implement secondary key features with Feature Views | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/secondary-keys |
| Integrate third-party online stores with Feature Store | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/third-party-online-stores |
| Train models with Databricks feature tables | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store |
| Train models with Databricks Feature Views | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-with-declarative-features |
| Call Databricks Foundation Models via REST APIs | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference |
| Configure Databricks external endpoints for OpenAI models | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial |
| Load training data with Mosaic Streaming on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/load-data/streaming |
| Save Spark DataFrames as TFRecord files on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/load-data/tfrecords-save-load |
| Save Model Serving telemetry to Unity Catalog tables | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs |
| Package custom Python models with MLflow pyfunc | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/deploy-custom-python-code |
| Implement OpenAI-style function calling on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/function-calling |
| Send Databricks endpoint metrics to Datadog or New Relic | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-datadog-new-relic |
| Export Azure Databricks serving metrics to monitoring tools | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-serving-endpoint |
| Fine-tune and serve BERT classifiers on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-example-bert-classifier |
| Serve embedding models for search on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-example-embeddings |
| Deploy Hugging Face image classifiers on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-example-image-classification |
| Fine-tune and serve LoRA adapters with Databricks vLLM | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-example-llm-lora-adapters |
| Host reranker models on Databricks GPU endpoints | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-example-reranker |
| Serve scikit-learn models on Databricks endpoints | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-example-scikit-learn |
| Use provider-native APIs for OpenAI, Anthropic, Gemini | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/provider-native-apis |
| Use Anthropic Messages API with Databricks models | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-anthropic-messages |
| Send chat and general-purpose queries to Databricks models | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-chat-models |
| Query embedding models via Unity Gateway | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-embedding-models |
| Use Google Gemini API with Databricks model serving | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-gemini-api |
| Call Databricks Open Responses API across providers | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-open-responses-models |
| Query Databricks models with OpenAI Responses API | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-openai-responses |
| Query reasoning-optimized models via Unity Gateway | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-reason-models |
| Query System One models via TypeSafe API | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-systemone-models |
| Send vision model queries through Unity Gateway | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-vision-models |
| Query custom model serving endpoints via UI, CLI, SDK, and SQL | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-custom-model-endpoints |
| Send requests to Databricks foundation model endpoints | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models |
| Send protobuf requests to Databricks custom model endpoints | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/send-protobuf-requests |
| Generate structured JSON outputs with Databricks models | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/structured-outputs |
| Integrate web search via MCP on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/web-search |
| Featurize data for transfer learning with pandas UDFs | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/preprocess-data/transfer-learning-tensorflow |
| Connect Ray and Spark in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/connect-spark-ray |
| Integrate MLflow tracking with Ray workloads | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-mlflow |
| Implement distributed image inference with Databricks and deep learning frameworks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/reference-solutions/images-etl-inference |
| Use DeepSpeed distributor for large PyTorch models on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/deepspeed |
| Use pyspark.ml.connect for distributed ML on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/distributed-ml-for-spark-connect |
| Run distributed PyTorch training with TorchDistributor on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/spark-pytorch-distributor |
| Fine-tune Hugging Face models on Databricks GPU | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/fine-tune-model |
| Prepare datasets for fine-tuning Hugging Face models on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/load-data |
| Train PyTorch models on single nodes in Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/pytorch |
| Use deprecated sparkdl.xgboost for distributed XGBoost | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/sparkdl-xgboost |
| Use TensorBoard for ML debugging on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/tensorboard |
| Train TensorFlow models on Databricks with TensorBoard | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/tensorflow |
| Train XGBoost models on Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/xgboost |
| Integrate XGBoost with Spark ML pipelines in Scala | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/xgboost-scala |
| Use xgboost.spark for distributed XGBoost on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/xgboost-spark |
| Build dashboards from MLflow system tables | https://learn.microsoft.com/en-us/azure/databricks/mlflow/build-dashboards |
| Log model dependencies for Databricks MLflow deployments | https://learn.microsoft.com/en-us/azure/databricks/mlflow/log-model-dependencies |
| Configure Databricks Model Registry webhooks for integrations | https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks |
| Log, load, and register MLflow models on Databricks | https://learn.microsoft.com/en-us/azure/databricks/mlflow/models |
| Use MLflow code-based scorer examples | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/code-based-scorer-examples |
| Evaluate agents with mlflow.genai.evaluate | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness |
| Implement MLflow custom LLM judges with make_judge() | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-judge/ |
| Create MLflow custom LLM judges with make_judge() | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-judge/create-custom-judge |
| Develop and iterate MLflow code-based scorers | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-dev-workflow |
| Implement custom code-based scorers in MLflow | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorers |
| MLflow evaluation harness usage examples for GenAI | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/eval-examples |
| Evaluate and improve a RAG agent with MLflow | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app |
| Use third-party GenAI scorers with MLflow evaluate() | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/ |
| Configure DeepEval scorers in MLflow GenAI | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/deep-eval |
| Integrate Guardrails AI validators as MLflow scorers | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/guardrails |
| Configure Arize Phoenix scorers in MLflow GenAI | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/phoenix |
| Configure RAGAS scorers in MLflow GenAI | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/ragas |
| Use TruLens scorers for RAG and agents in MLflow | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/trulens |
| Optimize prompts with mlflow.genai.optimize_prompts() | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/automatically-optimize-prompts |
| Create and manage MLflow prompt registry entries | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/create-and-edit-prompts |
| Use Prompt Registry API examples in MLflow | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/examples |
| Track prompt and app versions with MLflow lineage | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/track-prompts-app-versions |
| Use MLflow prompt registry in deployed agents | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/use-prompts-in-deployed-apps |
| Enable automatic MLflow tracing for GenAI frameworks | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/automatic-tracing |
| Use MLflow Tracing integrations with GenAI frameworks | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/ |
| Enable MLflow Tracing for AG2 multi-agent workflows | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/ag2 |
| Integrate Agno agents with MLflow Tracing | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/agno |
| Trace Anthropic LLM calls using MLflow | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/anthropic |
| Enable MLflow Tracing for AutoGen multi-agent runs | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/autogen |
| Trace Amazon Bedrock LLMs with MLflow | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/bedrock |
| Trace Claude Code agents with MLflow | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/claude-code |
| Integrate CrewAI multi-agent flows with MLflow Tracing | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/crewai |
| Trace Databricks Foundation Models using MLflow | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/databricks-foundation-models |
| Enable MLflow tracing for DeepSeek via OpenAI SDK | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/deepseek |
| Enable MLflow tracing for DSPy workflows | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/dspy |
| Configure MLflow tracing for Google Gemini SDK | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/gemini |
| Integrate Groq SDK with MLflow tracing | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/groq |
| Trace Haystack pipelines with MLflow autologging | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/haystack |
| Trace Instructor structured outputs with MLflow | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/instructor |
| Enable MLflow tracing for LangChain chains | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/langchain |
| Export Langfuse OpenTelemetry traces to Databricks | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/langfuse |
| Trace LangGraph executions via MLflow LangChain autolog | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/langgraph |
| Configure MLflow tracing for LiteLLM gateway calls | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/litellm |
| Enable MLflow tracing for LlamaIndex engines | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/llama_index |
| Integrate Mistral SDK with MLflow tracing | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/mistral |
| Trace local Ollama LLM endpoints via MLflow | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/ollama |
| Export MLflow traces using OpenTelemetry formats | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/open-telemetry |
| Enable MLflow tracing for OpenAI LLM invocations | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/openai |
| Trace OpenAI Agents SDK with MLflow | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/openai-agent |
| Trace PydanticAI agents and tools with MLflow | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/pydantic-ai |
| Integrate Semantic Kernel with MLflow tracing | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/semantic-kernel |
| Trace Smolagents workflows with MLflow autolog | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/smolagents |
| Trace Strands Agents SDK with MLflow | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/strands |
| Trace deprecated OpenAI Swarm agents with MLflow | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/swarm |
| Enable MLflow tracing for txtai embeddings and search | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/txtai |
| Implement manual and custom MLflow tracing | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing |
| Use the MLflow MCP server with agents | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/mlflow-mcp |
| Query MLflow traces via Python SDK and SQL | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk |
| Export MLflow traces to OpenTelemetry collectors | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/otel-export |
| Implement custom MLflow scorers for RAG evaluation | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tutorials/examples/custom-scorers |
| Optimize chained prompts with MLflow GenAI | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tutorials/examples/multi-prompt-optimization |
| Tutorial: Optimize prompts using MLflow GEPA | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tutorials/examples/prompt-optimization-quickstart |
| Connect to Lakebase Postgres using supported clients | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connect |
| Connect to Lakebase using DBeaver configuration | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connect-dbeaver |
| Quickstart connecting to Lakebase Postgres securely | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connect-overview |
| Configure pgAdmin to manage Lakebase databases | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connect-pgadmin |
| Monitor Lakebase performance with PgHero integration | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connect-pghero |
| Connect to Lakebase Postgres using psql | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connect-psql |
| Use Lakebase Data API for RESTful Postgres access | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api |
| Connect external apps to Lakebase with Databricks SDK | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-connect |
| Connect external apps to Lakebase via REST API | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-manual-api |
| Connect external monitoring tools to Lakebase | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-monitoring-tools |
| Use framework-specific code to connect to Lakebase | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/framework-examples |
| Configure logical replication with Lakebase Postgres | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/logical-replication |
| Back up Lakebase with pg_dump and pg_restore | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/pg-dump-restore |
| Connect to Lakebase using standard Postgres clients | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-clients |
| Access Databricks-to-Databricks OpenSharing data as recipient | https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks |
| Integrate SAP Business Data Cloud with Databricks OpenSharing | https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/ |
| Create and manage SAP BDC connections in OpenSharing | https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/create-connection |
| Grant Databricks OpenSharing access to SAP BDC | https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/share-to-sap |
| Access OpenSharing shares via Iceberg REST Catalog | https://learn.microsoft.com/en-us/azure/databricks/opensharing/sharing-over-oidc-iceberg |
| Apply pandas function APIs to PySpark DataFrames | https://learn.microsoft.com/en-us/azure/databricks/pandas/pandas-function-apis |
| Convert between PySpark and pandas DataFrames | https://learn.microsoft.com/en-us/azure/databricks/pandas/pyspark-pandas-conversion |
| Connect AI agents to Databricks MCP servers | https://learn.microsoft.com/en-us/azure/databricks/partner-connect/ai-agents |
| Connect Azure Databricks to ingestion partners via Partner Connect | https://learn.microsoft.com/en-us/azure/databricks/partner-connect/ingestion |
| Connect Databricks to ML partners via Partner Connect | https://learn.microsoft.com/en-us/azure/databricks/partner-connect/ml |
| Connect Databricks to data prep partners via Partner Connect | https://learn.microsoft.com/en-us/azure/databricks/partner-connect/prep |
| Walkthrough: Connect Fivetran to Databricks via Partner Connect | https://learn.microsoft.com/en-us/azure/databricks/partner-connect/walkthrough-fivetran |
| Read Unity Catalog data from Fabric via OneLake | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/fabric-mirror |
| Publish Unity Catalog catalogs to Microsoft Fabric | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/fabric-publish |
| Connect Databricks SQL warehouses to Hex | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/hex |
| Connect Looker to Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/looker |
| Connect Google Data Studio to Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/looker-studio |
| Connect MicroStrategy to Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/microstrategy |
| Connect Mode analytics to Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/mode |
| Integrate Microsoft Power BI with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/ |
| Configure Power BI Desktop connections to Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop |
| Publish Unity Catalog metric views as Power BI semantic models | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/publish-metric-views |
| Publish Azure Databricks data to Power BI service | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service |
| Integrate Preset BI with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/preset |
| Connect Qlik Sense to Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/qlik-sense |
| Connect Sigma BI to Databricks SQL warehouses | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/sigma |
| Configure Tableau integration with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau |
| Connect ThoughtSpot to Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/bi/thoughtspot |
| Connect Anomalo data quality to Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/anomalo |
| Connect erwin Data Modeler to Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/erwin |
| Integrate Lightup data quality with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/lightup |
| Connect Azure Databricks workspaces to Monte Carlo | https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/monte-carlo |
| Connect Precisely Data Integrity Suite to Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/data-governance/precisely |
| Connect Privacera security platform to Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/data-security/privacera |
| Integrate Fivetran with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/fivetran |
| Integrate Hevo Data pipelines with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/hevo |
| Connect Informatica Cloud Data Integration to Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/informatica-cloud-data-integration |
| Integrate Qlik Replicate with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/qlik |
| Connect Rivery to Databricks SQL warehouses | https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/rivery |
| Integrate RudderStack with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/rudderstack |
| Connect Snowplow behavioral data to Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/snowplow |
| Integrate StreamSets pipelines with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/streamsets |
| Integrate Azure Databricks clusters with Dataiku | https://learn.microsoft.com/en-us/azure/databricks/partners/ml/dataiku |
| Set up John Snow Labs on Databricks clusters | https://learn.microsoft.com/en-us/azure/databricks/partners/ml/john-snow-labs |
| Connect Azure Databricks clusters to Labelbox | https://learn.microsoft.com/en-us/azure/databricks/partners/ml/labelbox |
| Integrate SuperAnnotate with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/ml/superannotate |
| Connect dbt Core to Azure Databricks workspaces | https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt |
| Connect Azure Databricks workspaces to dbt Cloud | https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud |
| Integrate Matillion Data Productivity Cloud with Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/prep/matillion |
| Connect Prophecy low-code platform to Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/prep/prophecy |
| Connect Census reverse ETL to Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/reverse-etl/census |
| Connect Hightouch reverse ETL to Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/reverse-etl/hightouch |
| Connect AtScale semantic layer to Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/semantic-layer/atscale |
| Integrate Stardog semantic layer with Databricks | https://learn.microsoft.com/en-us/azure/databricks/partners/semantic-layer/stardog |
| Implement PySpark custom data sources on Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources |
| Use the PySpark Catalog API on Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/catalog |
| Cache tables with Catalog.cacheTable in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/catalog/cachetable |
| Clear cached tables with Catalog.clearCache | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/catalog/clearcache |
| Create tables using Catalog.createTable in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/catalog/createtable |
| Get current catalog with Catalog.currentCatalog | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/catalog/currentcatalog |
| Get current database with Catalog.currentDatabase | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/catalog/currentdatabase |
| Check database existence with Catalog.databaseExists | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/catalog/databaseexists |
| Drop global temp views with Catalog.dropGlobalTempView | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/catalog/dropglobaltempview |
| Drop temp views with Catalog.dropTempView in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/catalog/droptempview |
| Check function existence with Catalog.functionExists | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/catalog/functionexists |
| Retrieve databases with Catalog.getDatabase in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/catalog/getdatabase |
| Retrieve functions with Catalog.getFunction in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/catalog/getfunction |
| Retrieve tables and views with Catalog.getTable | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/catalog/gettable |
| Use Column.otherwise for default PySpark conditions | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/column/otherwise |
| Apply window specifications with Column.over | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/column/over |
| Perform regex matching with Column.rlike | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/column/rlike |
| Check string prefixes with Column.startswith | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/column/startswith |
| Safely convert types with Column.try_cast | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/column/try_cast |
| Use Column.when for conditional expressions in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/column/when |
| Modify struct fields with Column.withField | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/column/withfield |
| Use Azure Databricks PySpark DataFrame APIs | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe |
| Aggregate entire DataFrames with agg in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/agg |
| Assign aliases to DataFrames with alias | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/alias |
| Compute approximate quantiles with DataFrame.approxQuantile | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/approxquantile |
| Use DataFrame.asTable for table-valued functions | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/astable |
| Persist Databricks PySpark DataFrames with cache | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/cache |
| Repartition DataFrames with coalesce in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/coalesce |
| Collect DataFrame rows into local lists | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/collect |
| Select columns by regex with DataFrame.colRegex | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/colregex |
| Retrieve DataFrame column names with columns property | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/columns |
| Calculate column correlations with DataFrame.corr | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/corr |
| Count rows in a PySpark DataFrame | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/count |
| Compute sample covariance with DataFrame.cov | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/cov |
| Create global temp views from DataFrames | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/createglobaltempview |
| Create or replace global temp views in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/createorreplaceglobaltempview |
| Create or replace local temp views from DataFrames | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/createorreplacetempview |
| Create local temp views with DataFrame.createTempView | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/createtempview |
| Perform cross joins between PySpark DataFrames | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/crossjoin |
| Generate crosstab frequency tables with DataFrame.crosstab | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/crosstab |
| Create aggregation cubes with DataFrame.cube | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/cube |
| Compute basic statistics with DataFrame.describe | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/describe |
| Return distinct rows with DataFrame.distinct | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/distinct |
| Drop columns from DataFrames with drop | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/drop |
| Remove duplicate rows with DataFrame.dropDuplicates | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/dropduplicates |
| Drop duplicates within watermark for streaming DataFrames | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/dropduplicateswithinwatermark |
| Drop null or NaN rows with DataFrame.dropna | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/dropna |
| Inspect DataFrame schema with dtypes property | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/dtypes |
| Compute set differences with DataFrame.exceptAll | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/exceptall |
| Build EXISTS subqueries with DataFrame.exists | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/exists |
| Explain logical and physical plans with DataFrame.explain | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/explain |
| Use DataFrame.persist storage levels in PySpark on Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/persist |
| Get DataFrame.storageLevel in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/storagelevel |
| Use DataFrame.unpersist to clear cached data in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/unpersist |
| Use DataFrameNaFunctions for null handling in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframenafunctions |
| Drop null and NaN rows with DataFrameNaFunctions.drop | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframenafunctions/drop |
| Fill null values using DataFrameNaFunctions.fill | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframenafunctions/fill |
| Replace values with DataFrameNaFunctions.replace in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframenafunctions/replace |
| Load data with PySpark DataFrameReader on Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader |
| Read CSV files with DataFrameReader.csv in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/csv |
| Load Excel files using DataFrameReader.excel in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/excel |
| Specify input formats with DataFrameReader.format | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/format |
| Read database tables via DataFrameReader.jdbc in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/jdbc |
| Load JSON and JSON Lines with DataFrameReader.json | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/json |
| Load data sources using DataFrameReader.load | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/load |
| Set input options using DataFrameReader.option | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/option |
| Read ORC files using DataFrameReader.orc in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/orc |
| Read Parquet files with DataFrameReader.parquet | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/parquet |
| Define input schemas using DataFrameReader.schema | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/schema |
| Load tables as DataFrames with DataFrameReader.table | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/table |
| Read text files with DataFrameReader.text in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/text |
| Load XML files using DataFrameReader.xml in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/xml |
| Use DataFrameStatFunctions for statistics in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframestatfunctions |
| Compute approximate quantiles with DataFrameStatFunctions.approxQuantile | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframestatfunctions/approxquantile |
| Calculate column correlation using DataFrameStatFunctions.corr | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframestatfunctions/corr |
| Compute sample covariance with DataFrameStatFunctions.cov | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframestatfunctions/cov |
| Generate crosstab frequency tables with DataFrameStatFunctions.crosstab | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframestatfunctions/crosstab |
| Find frequent items using DataFrameStatFunctions.freqItems | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframestatfunctions/freqitems |
| Perform stratified sampling with DataFrameStatFunctions.sampleBy | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframestatfunctions/sampleby |
| Write DataFrames with PySpark DataFrameWriter on Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter |
| Bucket output data using DataFrameWriter.bucketBy | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/bucketby |
| Cluster data for performance with DataFrameWriter.clusterBy | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/clusterby |
| Use DataFrameWriter.csv options in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv |
| Write DataFrames to Excel in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/excel |
| Specify output data source format in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/format |
| Insert DataFrame rows into tables with DataFrameWriter.insertInto | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/insertinto |
| Write DataFrames to databases via DataFrameWriter.jdbc | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/jdbc |
| Write JSON output using DataFrameWriter.json in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/json |
| Control DataFrameWriter save modes in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/mode |
| Set output options using DataFrameWriter.option | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/option |
| Configure multiple output options with DataFrameWriter.options | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/options |
| Write DataFrames as ORC in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/orc |
| Write Parquet files with DataFrameWriter.parquet | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/parquet |
| Partition output data with DataFrameWriter.partitionBy | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/partitionby |
| Save DataFrames to data sources with DataFrameWriter.save | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/save |
| Save DataFrames as tables using DataFrameWriter.saveAsTable | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/saveastable |
| Sort bucketed output using DataFrameWriter.sortBy | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/sortby |
| Write text files using DataFrameWriter.text in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/text |
| Export DataFrames to XML in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml |
| Write DataFrames with DataFrameWriterV2 in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriterv2 |
| Append DataFrames to tables with WriterV2 | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriterv2/append |
| Cluster table data with DataFrameWriterV2 | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriterv2/clusterby |
| Create tables from DataFrames with WriterV2 | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriterv2/create |
| Create or replace tables with WriterV2 | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriterv2/createorreplace |
| Set single write option on WriterV2 | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriterv2/option |
| Configure multiple write options on WriterV2 | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriterv2/options |
| Overwrite filtered rows with WriterV2 in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriterv2/overwrite |
| Overwrite table partitions with WriterV2 | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriterv2/overwritepartitions |
| Partition tables with DataFrameWriterV2 | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriterv2/partitionedby |
| Replace existing tables with WriterV2 | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriterv2/replace |
| Set table properties with WriterV2 in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriterv2/tableproperty |
| Select WriterV2 output providers in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriterv2/using |
| Implement custom PySpark data sources in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasource |
| Define custom data source name identifiers | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasource/name |
| Implement DataSource.reader for custom sources | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasource/reader |
| Provide schema for custom Databricks data sources | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasource/schema |
| Implement simpleStreamReader for custom sources | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasource/simplestreamreader |
| Implement streamReader for streaming data sources | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasource/streamreader |
| Implement streamWriter for streaming sinks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasource/streamwriter |
| Implement DataSource.writer for custom sinks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasource/writer |
| Use DataSourceArrowWriter for Arrow-based sinks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcearrowwriter |
| Implement write logic for DataSourceArrowWriter | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcearrowwriter/write |
| Implement DataSourceReader for custom reads | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcereader |
| Partition custom data source reads in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcereader/partitions |
| Implement filter pushdown in DataSourceReader | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcereader/pushfilters |
| Implement read method for DataSourceReader | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcereader/read |
| Register custom data sources in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourceregistration |
| Use DataSourceRegistration.register for custom sources | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourceregistration/register |
| Use DataSourceStreamArrowWriter for streaming sinks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcestreamarrowwriter |
| Implement write for DataSourceStreamArrowWriter | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcestreamarrowwriter/write |
| Implement DataSourceStreamReader for streaming sources | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcestreamreader |
| Handle commit notifications in DataSourceStreamReader | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcestreamreader/commit |
| Use DataStreamWriter.start for PySpark streaming | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datastreamwriter/start |
| Write streaming output to tables with table() | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datastreamwriter/table |
| Stream DataFrame results to tables with toTable | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datastreamwriter/totable |
| Work with Geography values in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/geography |
| Create Geography objects from WKB in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/geography/fromwkb |
| Get WKB bytes from Geography objects | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/geography/getbytes |
| Retrieve SRID from Geography values in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/geography/getsrid |
| Work with Geometry values in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/geometry |
| Create Geometry objects from WKB in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/geometry/fromwkb |
| Get WKB bytes from Geometry objects | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/geometry/getbytes |
| Retrieve SRID from Geometry values in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/geometry/getsrid |
| Use GroupedData for aggregations in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/groupeddata |
| Compute custom aggregates with GroupedData.agg | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/groupeddata/agg |
| Calculate group averages with GroupedData.avg | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/groupeddata/avg |
| Count records per group with GroupedData.count | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/groupeddata/count |
| Compute group maximums with GroupedData.max | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/groupeddata/max |
| Compute group means with GroupedData.mean | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/groupeddata/mean |
| Compute group minimums with GroupedData.min | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/groupeddata/min |
| Pivot DataFrame columns with GroupedData.pivot | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/groupeddata/pivot |
| Sum numeric columns per group with GroupedData.sum | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/groupeddata/sum |
| Implement custom InputPartition for DataSourceReader | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/inputpartition |
| Capture DataFrame metrics with Observation in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/observation |
| Retrieve observed metrics with Observation.get | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/observation/get |
| Generate plots from PySpark DataFrames with PySparkPlotAccessor | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/plotaccessor |
| Create stacked area plots from PySpark DataFrames | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/plotaccessor/area |
| Create vertical bar plots from PySpark DataFrames | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/plotaccessor/bar |
| Create horizontal bar plots from PySpark DataFrames | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/plotaccessor/barh |
| Create box plots from PySpark DataFrame columns | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/plotaccessor/box |
| Draw histograms from PySpark DataFrame columns | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/plotaccessor/hist |
| Generate KDE plots with PySparkPlotAccessor.kde | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/plotaccessor/kde |
| Plot DataFrames as line charts in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/plotaccessor/line |
| Generate pie charts from PySpark DataFrames | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/plotaccessor/pie |
| Create scatter plots from PySpark DataFrames | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/plotaccessor/scatter |
| Use Row objects in PySpark DataFrames | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/row |
| Convert Row objects to Python dicts with asDict | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/row/asdict |
| Implement SimpleDataSourceStreamReader for PySpark streaming | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/simpledatasourcestreamreader |
| Commit offsets with SimpleDataSourceStreamReader in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/simpledatasourcestreamreader/commit |
| Get initial offsets for SimpleDataSourceStreamReader | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/simpledatasourcestreamreader/initialoffset |
| Use read method on SimpleDataSourceStreamReader in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/simpledatasourcestreamreader/read |
| Re-read batches using readBetweenOffsets in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/simpledatasourcestreamreader/readbetweenoffsets |
| Use SparkSession as entry point for PySpark DataFrames | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/sparksession |
| Add local artifacts to SparkSession client sessions | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/sparksession/addartifacts |
| Access Spark Connect client via SparkSession.client | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/sparksession/client |
| Create DataFrames from various sources in SparkSession | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/sparksession/createdataframe |
| Register custom data sources with SparkSession.dataSource | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/sparksession/datasource |
| Generate numeric ranges as DataFrames in SparkSession | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/sparksession/range |
| Read data into DataFrames with SparkSession.read | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/sparksession/read |
| Read streaming data with SparkSession.readStream | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/sparksession/readstream |
| Execute SQL queries with SparkSession.sql in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/sparksession/sql |
| Manage streaming queries via SparkSession.streams | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/sparksession/streams |
| Access tables as DataFrames with SparkSession.table | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/sparksession/table |
| Call table-valued functions using SparkSession.tvf | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/sparksession/tvf |
| Register user-defined functions with SparkSession.udf | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/sparksession/udf |
| Register user-defined table functions with SparkSession.udtf | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/sparksession/udtf |
| Control continuous queries with StreamingQuery in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquery |
| Wait for streaming query termination with awaitTermination | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquery/awaittermination |
| Inspect streaming query failures with StreamingQuery.exception | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquery/exception |
| Debug streaming queries using StreamingQuery.explain | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquery/explain |
| Use StreamingQuery.id for persistent query identification | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquery/id |
| Check streaming query activity with isActive | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquery/isactive |
| Retrieve last progress update with StreamingQuery.lastProgress | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquery/lastprogress |
| Name and identify streaming queries with StreamingQuery.name | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquery/name |
| Process all available streaming data with processAllAvailable | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquery/processallavailable |
| Use StreamingQuery.runId for per-run identification | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquery/runid |
| Check current streaming query status with StreamingQuery.status | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquery/status |
| Stop running streaming queries with StreamingQuery.stop | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquery/stop |
| Listen to streaming query lifecycle with StreamingQueryListener | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquerylistener |
| Handle idle streaming queries with onQueryIdle | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquerylistener/onqueryidle |
| Track streaming progress events with onQueryProgress | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquerylistener/onqueryprogress |
| React to streaming query start with onQueryStarted | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquerylistener/onquerystarted |
| Handle streaming query termination with onQueryTerminated | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquerylistener/onqueryterminated |
| Manage active streaming queries with StreamingQueryManager | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquerymanager |
| List active streaming queries with StreamingQueryManager.active | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquerymanager/active |
| Register streaming listeners with StreamingQueryManager.addListener | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquerymanager/addlistener |
| Wait for any streaming query termination with awaitAnyTermination | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquerymanager/awaitanytermination |
| Get streaming queries by ID with StreamingQueryManager.get | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquerymanager/get |
| Deregister streaming listeners with StreamingQueryManager.removeListener | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquerymanager/removelistener |
| Reset terminated streaming state with resetTerminated | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/streamingquerymanager/resetterminated |
| Define Python user-defined functions with UserDefinedFunction | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/udf |
| Mark UDFs as nondeterministic with asNondeterministic | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/udf/asnondeterministic |
| Manage UDF registration with UDFRegistration in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/udfregistration |
| Register Python functions as SQL UDFs with UDFRegistration.register | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/udfregistration/register |
| Register Java UDFs as SQL functions with registerJavaFunction | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/udfregistration/registerjavafunction |
| Register Java aggregate functions in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/udfregistration/registerjavaudaf |
| Create Python user-defined table functions with UserDefinedTableFunction | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/udtf |
| Mark UDTFs as deterministic with asDeterministic | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/udtf/asdeterministic |
| Register user-defined table functions in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/udtfregistration |
| Register Python table functions as SQL in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/udtfregistration/register |
| Use VariantVal type in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/variantval |
| Parse JSON into VariantVal in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/variantval/parsejson |
| Convert VariantVal to JSON with time zones | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/variantval/tojson |
| Convert VariantVal to Python structures | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/variantval/topython |
| Define window specifications in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/window |
| Set window ordering with Window.orderBy | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/window/orderby |
| Set window partitioning with Window.partitionBy | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/window/partitionby |
| Configure range-based window frames in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/window/rangebetween |
| Configure row-based window frames in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/window/rowsbetween |
| Use WindowSpec for partitioning and frames | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/windowspec |
| Define ordering in WindowSpec.orderBy | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/windowspec/orderby |
| Define partitioning in WindowSpec.partitionBy | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/windowspec/partitionby |
| Set rangeBetween frames in WindowSpec | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/windowspec/rangebetween |
| Set rowsBetween frames in WindowSpec | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/windowspec/rowsbetween |
| Use WriterCommitMessage in custom data sources | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/writercommitmessage |
| Use FileType and FileRef in Databricks PySpark UDFs | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/file-type |
| Use abs PySpark function on Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/abs |
| Use acos PySpark function on Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/acos |
| Use acosh PySpark function on Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/acosh |
| Use add_months date function in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/add_months |
| Use aggregate array function in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/aggregate |
| Classify documents with ai_classify in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ai_classify |
| Extract structured data with ai_extract | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ai_extract |
| Parse binary documents with ai_parse_document | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ai_parse_document |
| Call model serving endpoints with ai_query | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ai_query |
| Use any_value aggregate function in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/any_value |
| Estimate distinct counts with approx_count_distinct | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/approx_count_distinct |
| Compute approximate percentiles in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/approx_percentile |
| Create array columns with array function | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/array |
| Aggregate values into arrays with array_agg | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/array_agg |
| Append elements to arrays with array_append | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/array_append |
| Remove nulls from arrays with array_compact | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/array_compact |
| Check array membership with array_contains | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/array_contains |
| Remove duplicates from arrays with array_distinct | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/array_distinct |
| Implement PyArrow-native UDTFs in Azure Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/arrow_udtf |
| Use bitmap_or_agg PySpark function in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/bitmap_or_agg |
| Use bitwise_not PySpark function in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/bitwise_not |
| Aggregate booleans with bool_and in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/bool_and |
| Aggregate booleans with bool_or in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/bool_or |
| Use broadcast joins with PySpark in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/broadcast |
| Round values with bround in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/bround |
| Trim characters with btrim in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/btrim |
| Call SQL functions from PySpark in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/call_function |
| Invoke user-defined functions with call_udf in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/call_udf |
| Get collection cardinality with PySpark in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/cardinality |
| Compute cube root with cbrt in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/cbrt |
| Compute ceiling with ceil in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ceil |
| Compute ceiling with ceiling in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ceiling |
| Convert integers to characters with char in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/char |
| Measure string length with char_length in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/char_length |
| Measure string length with character_length in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/character_length |
| Convert integers to characters with chr in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/chr |
| Handle nulls with coalesce in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/coalesce |
| Reference columns with col in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/col |
| Apply collations to columns with collate in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/collate |
| Retrieve column collation with collation in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/collation |
| Collect values into lists with collect_list in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/collect_list |
| Collect unique values with collect_set in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/collect_set |
| Concatenate columns with concat in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/concat |
| Concatenate strings with separators using concat_ws | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/concat_ws |
| Search substrings with contains in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/contains |
| Convert number bases with conv in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/conv |
| Convert time zones with convert_timezone in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/convert_timezone |
| Compute Pearson correlation with corr in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/corr |
| Compute cosine with cos in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/cos |
| Compute hyperbolic cosine with cosh in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/cosh |
| Compute cotangent with cot in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/cot |
| Count rows with count aggregate in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/count |
| Count distinct values with count_distinct in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/count_distinct |
| Conditionally count values with count_if in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/count_if |
| Build count-min sketches with PySpark in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/count_min_sketch |
| Compute population covariance with covar_pop in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/covar_pop |
| Compute sample covariance with covar_samp in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/covar_samp |
| Use crc32 PySpark function in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/crc32 |
| Build map columns with create_map in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/create_map |
| Compute cosecant with csc in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/csc |
| Use cume_dist window function in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/cume_dist |
| Get current date with curdate in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/curdate |
| Retrieve current catalog in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/current_catalog |
| Retrieve current database in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/current_database |
| Get current_date in Databricks PySpark queries | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/current_date |
| Retrieve current_schema in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/current_schema |
| Get current_time in Databricks PySpark queries | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/current_time |
| Get current_timestamp in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/current_timestamp |
| Get current_timezone in Databricks PySpark sessions | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/current_timezone |
| Retrieve current_user in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/current_user |
| Add days to dates with date_add in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/date_add |
| Compute day differences with date_diff in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/date_diff |
| Format dates and timestamps with date_format in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/date_format |
| Convert Unix days to date with date_from_unix_date | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/date_from_unix_date |
| Extract date parts with date_part in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/date_part |
| Subtract days from dates with date_sub in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/date_sub |
| Truncate timestamps with date_trunc in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/date_trunc |
| Compute day differences with datediff in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/datediff |
| Extract date parts with datepart in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/datepart |
| Get day of month with day in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/day |
| Get day names with dayname in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/dayname |
| Get day of month with dayofmonth in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/dayofmonth |
| Get day of week with dayofweek in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/dayofweek |
| Get day of year with dayofyear in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/dayofyear |
| Decode binary to string with decode in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/decode |
| Convert radians to degrees with degrees in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/degrees |
| Rank rows without gaps using dense_rank in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/dense_rank |
| Sort columns descending with desc in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/desc |
| Sort descending with nulls first in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/desc_nulls_first |
| Sort descending with nulls last in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/desc_nulls_last |
| Use mathematical constant e in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/e |
| Access array or map elements with element_at in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/element_at |
| Select nth argument with elt in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/elt |
| Encode strings to binary with encode in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/encode |
| Check string suffixes with endswith in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/endswith |
| Use PySpark explode function in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/explode |
| Use h3_compact PySpark function in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_compact |
| Use h3_coverash3 PySpark function in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_coverash3 |
| Use h3_coverash3string PySpark function in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_coverash3string |
| Compute H3 grid distance with PySpark h3_distance | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_distance |
| Convert H3 IDs to hex strings in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_h3tostring |
| Generate H3 hexagonal rings with h3_hexring | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_hexring |
| Check H3 parent-child relationships in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_ischildof |
| Detect H3 pentagon cells with PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_ispentagon |
| Validate H3 cell IDs using PySpark h3_isvalid | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_isvalid |
| Find neighboring H3 cells with h3_kring | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_kring |
| Get H3 neighbors and distances with h3_kringdistances | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_kringdistances |
| Map longitude/latitude to H3 IDs in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_longlatash3 |
| Map longitude/latitude to H3 string IDs | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_longlatash3string |
| Get maximum child H3 cell with h3_maxchild | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_maxchild |
| Get minimum child H3 cell with h3_minchild | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_minchild |
| Convert point geography to H3 ID in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_pointash3 |
| Convert point geography to H3 string ID | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_pointash3string |
| Call h3_polyfillash3 PySpark function for H3 cells | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_polyfillash3 |
| Use h3_polyfillash3string PySpark function for H3 IDs | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_polyfillash3string |
| Get H3 cell resolution with PySpark h3_resolution | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_resolution |
| Convert H3 strings to big integers in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_stringtoh3 |
| Apply h3_tessellateaswkb PySpark function for geography chips | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_tessellateaswkb |
| Get H3 children cells with h3_tochildren | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_tochildren |
| Get H3 parent cell with h3_toparent | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_toparent |
| Safely cover geography with H3 IDs using h3_try_coverash3 | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_try_coverash3 |
| Safely cover geography with H3 string IDs | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_try_coverash3string |
| Safely compute H3 grid distance with h3_try_distance | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_try_distance |
| Safely polyfill polygons with H3 IDs | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_try_polyfillash3 |
| Safely polyfill polygons with H3 string IDs | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_try_polyfillash3string |
| Safely tessellate geography into H3 WKB chips | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_try_tessellateaswkb |
| Validate H3 cells safely with h3_try_validate | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_try_validate |
| Uncompact H3 cell sets with PySpark h3_uncompact | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_uncompact |
| Validate H3 cells with h3_validate in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/h3_validate |
| Compute hash codes with Databricks PySpark hash | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/hash |
| Convert binary and integers to hex in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/hex |
| Build numeric histograms with histogram_numeric | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/histogram_numeric |
| Create HllSketch aggregates with hll_sketch_agg | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/hll_sketch_agg |
| Estimate unique counts from HllSketch in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/hll_sketch_estimate |
| Merge HllSketches with hll_union in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/hll_union |
| Aggregate and merge HllSketches with hll_union_agg | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/hll_union_agg |
| Use PySpark hmac function in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/hmac |
| Extract hour from timestamps with PySpark hour | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/hour |
| Compute hypot values with PySpark on Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/hypot |
| Handle nulls with ifnull in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ifnull |
| Pattern matching with ilike in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ilike |
| Capitalize words using initcap in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/initcap |
| Explode struct arrays with inline in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/inline |
| Explode arrays with inline_outer in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/inline_outer |
| Get input file block length in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/input_file_block_length |
| Get input file block start offset in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/input_file_block_start |
| Retrieve input file name in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/input_file_name |
| Find substring positions with instr in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/instr |
| Convert IP or CIDR to binary in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ip_as_binary |
| Convert IP or CIDR to string in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ip_as_string |
| Work with IPv4/IPv6 CIDR blocks in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ip_cidr |
| Check CIDR containment with Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ip_cidr_contains |
| Normalize IP addresses with Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ip_host |
| Get CIDR network portion in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ip_network |
| Use ip_network_first alias in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ip_network_first |
| Get last address of CIDR in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ip_network_last |
| Retrieve CIDR prefix length in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ip_prefix_length |
| Determine IP version from address in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ip_version |
| Validate UTF-8 strings with is_valid_utf8 in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/is_valid_utf8 |
| Check variant nulls with is_variant_null in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/is_variant_null |
| Detect NaN values with isnan in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/isnan |
| Test non-null values with isnotnull in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/isnotnull |
| Test null values with isnull in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/isnull |
| Invoke Java methods via java_method in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/java_method |
| Count JSON array elements with json_array_length in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/json_array_length |
| Extract JSON object keys with json_object_keys in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/json_object_keys |
| Create rows from JSON fields with json_tuple in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/json_tuple |
| Merge bigint KLL sketches with kll_merge_agg_bigint in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_merge_agg_bigint |
| Merge double KLL sketches with kll_merge_agg_double in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_merge_agg_double |
| Merge float KLL sketches with kll_merge_agg_float in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_merge_agg_float |
| Build bigint KLL sketches with kll_sketch_agg_bigint in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_agg_bigint |
| Build double KLL sketches with kll_sketch_agg_double in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_agg_double |
| Build float KLL sketches with kll_sketch_agg_float in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_agg_float |
| Get item count from bigint KLL sketches in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_get_n_bigint |
| Use kll_sketch_get_n_double in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_get_n_double |
| Use kll_sketch_get_n_float in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_get_n_float |
| Extract bigint quantiles from KLL sketches in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_get_quantile_bigint |
| Extract double quantiles from KLL sketches in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_get_quantile_double |
| Extract float quantiles from KLL sketches in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_get_quantile_float |
| Get bigint ranks from KLL sketches in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_get_rank_bigint |
| Get double ranks from KLL sketches in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_get_rank_double |
| Get float ranks from KLL sketches in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_get_rank_float |
| Merge bigint KLL sketches in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_merge_bigint |
| Merge double KLL sketches in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_merge_double |
| Merge float KLL sketches in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_merge_float |
| Summarize bigint KLL sketches as strings in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_to_string_bigint |
| Summarize double KLL sketches as strings in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_to_string_double |
| Summarize float KLL sketches as strings in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kll_sketch_to_string_float |
| Compute kurtosis using Databricks PySpark function | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/kurtosis |
| Use lag window function in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/lag |
| Get last value in groups with Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/last |
| Get last day of month with Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/last_day |
| Use last_value window function in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/last_value |
| Convert strings to lowercase in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/lcase |
| Use lead window function in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/lead |
| Find least value across columns in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/least |
| Extract leftmost characters with Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/left |
| Measure string and binary length in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/length |
| Compute Levenshtein distance in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/levenshtein |
| Use like pattern matching in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/like |
| Concatenate values with listagg in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/listagg |
| Concatenate distinct values with listagg_distinct | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/listagg_distinct |
| Create literal columns with lit in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/lit |
| Compute natural logarithms with ln in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ln |
| Get current localtimestamp in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/localtimestamp |
| Locate substring positions in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/locate |
| Use log function with bases in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/log |
| Compute base-10 logarithms with log10 in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/log10 |
| Compute log1p (ln(1+x)) in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/log1p |
| Compute base-2 logarithms with log2 in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/log2 |
| Convert strings to lower case with Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/lower |
| Left-pad strings with lpad in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/lpad |
| Trim leading spaces with ltrim in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ltrim |
| Build dates from components with make_date in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/make_date |
| Use make_dt_interval for PySpark DayTimeIntervalType | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/make_dt_interval |
| Create intervals with PySpark make_interval | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/make_interval |
| Build time values using PySpark make_time | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/make_time |
| Create timestamps with PySpark make_timestamp | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/make_timestamp |
| Use make_timestamp_ltz for local-timezone timestamps | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/make_timestamp_ltz |
| Create local date-times with make_timestamp_ntz | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/make_timestamp_ntz |
| Clean invalid UTF-8 with make_valid_utf8 in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/make_valid_utf8 |
| Build year-month intervals with make_ym_interval | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/make_ym_interval |
| Check map keys using map_contains_key in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/map_contains_key |
| Extract map entries with map_entries in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/map_entries |
| Filter map columns with map_filter in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/map_filter |
| Create maps from arrays with map_from_arrays | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/map_from_arrays |
| Build maps from entries using map_from_entries | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/map_from_entries |
| Get map keys with map_keys in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/map_keys |
| Get map values with map_values in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/map_values |
| Merge maps with map_zip_with in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/map_zip_with |
| Mask sensitive strings with PySpark mask function | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/mask |
| Compute group maximums with PySpark max | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/max |
| Select values by maximum key using max_by | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/max_by |
| Generate MD5 hashes with PySpark md5 | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/md5 |
| Calculate averages with PySpark mean (avg) | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/mean |
| Compute medians with PySpark median function | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/median |
| Compute group minimums with PySpark min | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/min |
| Select values by minimum key using min_by | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/min_by |
| Extract minute field with PySpark minute | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/minute |
| Find most frequent values with PySpark mode | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/mode |
| Extract month field with PySpark month | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/month |
| Get abbreviated month names with monthname | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/monthname |
| Use PySpark months partition transform in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/months |
| Compute months_between dates in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/months_between |
| Build structs with named_struct in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/named_struct |
| Handle NaN values with nanvl in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/nanvl |
| Return negative values with PySpark negate | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/negate |
| Use negative function to negate values in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/negative |
| Find next weekday date with PySpark next_day | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/next_day |
| Get current timestamp with PySpark now | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/now |
| Use nth_value window function in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/nth_value |
| Assign ntile group IDs with PySpark ntile | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ntile |
| Use partitioning.bucket with DataFrameWriterV2 | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/partitioning_bucket |
| Partition data by days with partitioning.days | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/partitioning_days |
| Partition timestamps by hours with partitioning.hours | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/partitioning_hours |
| Partition data by months with partitioning.months | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/partitioning_months |
| Partition data by years with partitioning.years | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/partitioning_years |
| Use regexp boolean function in Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regexp |
| Count regex matches with regexp_count in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regexp_count |
| Extract regex groups with regexp_extract in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regexp_extract |
| Extract all regex matches with regexp_extract_all | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regexp_extract_all |
| Find regex match positions with regexp_instr in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regexp_instr |
| Match regex patterns with regexp_like in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regexp_like |
| Replace substrings using regexp_replace in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regexp_replace |
| Return first regex substring with regexp_substr | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regexp_substr |
| Compute regression average X with regr_avgx | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regr_avgx |
| Compute regression average Y with regr_avgy | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regr_avgy |
| Count regression pairs with regr_count in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regr_count |
| Get regression intercept with regr_intercept | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regr_intercept |
| Compute regression R-squared with regr_r2 | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regr_r2 |
| Compute regression slope with regr_slope in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regr_slope |
| Compute regression Sxx with regr_sxx in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regr_sxx |
| Compute regression Sxy with regr_sxy in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regr_sxy |
| Compute regression Syy with regr_syy in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/regr_syy |
| Repeat string columns with repeat in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/repeat |
| Replace substrings with replace function in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/replace |
| Reverse strings and arrays with reverse in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/reverse |
| Get rightmost characters with right in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/right |
| Round to nearest integer with rint in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/rint |
| Match regex patterns with rlike in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/rlike |
| Round values with HALF_UP mode using round in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/round |
| Assign row numbers with row_number window function | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/row_number |
| Right-pad strings with rpad in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/rpad |
| Trim trailing spaces with rtrim in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/rtrim |
| Infer schema from CSV strings with schema_of_csv | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/schema_of_csv |
| Infer schema from JSON strings with schema_of_json | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/schema_of_json |
| Get SQL schema of variant with schema_of_variant | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/schema_of_variant |
| Merge variant schemas with schema_of_variant_agg | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/schema_of_variant_agg |
| Infer schema from XML strings with schema_of_xml | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/schema_of_xml |
| Compute secant values with sec function in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/sec |
| Extract seconds from dates with second in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/second |
| Split text into sentences and words with sentences | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/sentences |
| Generate integer sequences with sequence in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/sequence |
| Get current session user with session_user in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/session_user |
| Create dynamic session windows with session_window in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/session_window |
| Compute SHA1 hashes with sha function in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/sha |
| Compute SHA-1 hex digests with sha1 in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/sha1 |
| Use st_collect_agg for spatial aggregation in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_collect_agg |
| Use st_crosses to test geometry intersections in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_crosses |
| Use st_dimension PySpark function for geometry | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_dimension |
| Use st_disjoint PySpark function for geometry | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_disjoint |
| Use st_distance PySpark function for geometries | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_distance |
| Use st_distancesphere for spherical distances | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_distancesphere |
| Use st_distancespheroid for geodesic distance | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_distancespheroid |
| Use st_dump to split multi geometries | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_dump |
| Use st_dwithin for distance-based filters | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_dwithin |
| Use st_endpoint on Databricks linestrings | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_endpoint |
| Use st_envelope to compute bounding boxes | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_envelope |
| Aggregate envelopes with st_envelope_agg | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_envelope_agg |
| Use st_equals to compare geometries | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_equals |
| Estimate SRID with st_estimatesrid in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_estimatesrid |
| Use st_exteriorring to get polygon shells | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_exteriorring |
| Swap coordinates with st_flipcoordinates | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_flipcoordinates |
| Force 2D projection with st_force2d | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_force2d |
| Parse EWKT geography with st_geogfromewkt | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geogfromewkt |
| Parse GeoJSON geography with st_geogfromgeojson | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geogfromgeojson |
| Parse WKT geography with st_geogfromtext | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geogfromtext |
| Parse WKB geography with st_geogfromwkb | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geogfromwkb |
| Parse WKT geography with st_geogfromwkt | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geogfromwkt |
| Generate geohash with st_geohash in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geohash |
| Access multi-geometry elements with st_geometryn | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geometryn |
| Get geometry type string with st_geometrytype | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geometrytype |
| Parse EWKB geometry with st_geomfromewkb | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geomfromewkb |
| Parse EWKT geometry with st_geomfromewkt | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geomfromewkt |
| Create polygons from geohash with st_geomfromgeohash | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geomfromgeohash |
| Parse GeoJSON geometry with st_geomfromgeojson | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geomfromgeojson |
| Parse WKT geometry with st_geomfromtext | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geomfromtext |
| Parse WKB geometry with st_geomfromwkb | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geomfromwkb |
| Parse WKT geometry with st_geomfromwkt | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_geomfromwkt |
| Get interior polygon rings with st_interiorringn | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_interiorringn |
| Compute geometry intersections with st_intersection | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_intersection |
| Test geometry intersection with st_intersects | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_intersects |
| Check empty geometries with st_isempty | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_isempty |
| Validate geometries with st_isvalid in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_isvalid |
| Measure geometry length with st_length | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_length |
| Access M coordinate with st_m in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_m |
| Create envelopes with st_makeenvelope in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_makeenvelope |
| Build linestrings from points with st_makeline | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_makeline |
| Create point geometries with st_makepoint | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_makepoint |
| Use st_makepolygon PySpark geospatial function | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_makepolygon |
| Use st_makevalid PySpark geometry function in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_makevalid |
| Convert geometries to multi with st_multi | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_multi |
| Get coordinate dimensions with st_ndims | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_ndims |
| Count points in geometry with st_npoints | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_npoints |
| Count polygon rings with st_nrings in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_nrings |
| Count geometries in collections with st_numgeometries | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_numgeometries |
| Get interior ring count with st_numinteriorrings | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_numinteriorrings |
| Count points in geospatial data with st_numpoints | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_numpoints |
| Use st_overlaps PySpark geometry function in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_overlaps |
| Compute geometry perimeter with st_perimeter | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_perimeter |
| Create point geometries with st_point in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_point |
| Create points from geohash with st_pointfromgeohash | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_pointfromgeohash |
| Access nth point in linestring with st_pointn | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_pointn |
| Find interior point on geometry with st_pointonsurface | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_pointonsurface |
| Remove points from linestrings with st_removepoint | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_removepoint |
| Reverse vertex order with st_reverse in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_reverse |
| Rotate geometries around Z axis with st_rotate | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_rotate |
| Scale geometries in PySpark with st_scale | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_scale |
| Set nth point in linestring with st_setpoint | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_setpoint |
| Set geometry SRID in PySpark with st_setsrid | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_setsrid |
| Simplify geometries with st_simplify in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_simplify |
| Use st_snaptogrid PySpark geometry function in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_snaptogrid |
| Retrieve SRID from geospatial values with st_srid | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_srid |
| Get first point of linestring with st_startpoint | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_startpoint |
| Test geometry adjacency with st_touches in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_touches |
| Transform geometry CRS with st_transform in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_transform |
| Translate geometries with st_translate in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_translate |
| Union two geometries with st_union in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_union |
| Aggregate geometry unions with st_union_agg in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_union_agg |
| Check containment relationships with st_within in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_within |
| Get X coordinate from point with st_x | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_x |
| Get maximum X coordinate with st_xmax in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_xmax |
| Get minimum X coordinate with st_xmin in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_xmin |
| Get Y coordinate from point with st_y | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_y |
| Get maximum Y coordinate with st_ymax in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_ymax |
| Get minimum Y coordinate with st_ymin in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_ymin |
| Get Z coordinate from point with st_z | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_z |
| Get maximum Z coordinate with st_zmax in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_zmax |
| Get minimum Z coordinate with st_zmin in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/st_zmin |
| Reshape columns into rows with stack in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/stack |
| Evaluate string prefixes with startswith in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/startswith |
| Use PySpark substr function in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/substr |
| Use to_avro for Databricks Schema Registry integration | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/to_avro |
| Convert struct columns to CSV strings with to_csv | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/to_csv |
| Use try_ip_as_binary in Azure Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/try_ip_as_binary |
| Use try_ip_as_string in Azure Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/try_ip_as_string |
| Use try_ip_cidr for CIDR handling in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/try_ip_cidr |
| Use try_ip_host for IP normalization in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/try_ip_host |
| Use try_to_date function in Azure Databricks PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/try_to_date |
| Parse geography with try_to_geography in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/try_to_geography |
| Parse geometry with try_to_geometry in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/try_to_geometry |
| Convert columns to TimeType with try_to_time | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/try_to_time |
| Decode URLs safely with try_url_decode in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/try_url_decode |
| Validate UTF-8 strings with try_validate_utf8 | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/try_validate_utf8 |
| Extract sub-variants safely with try_variant_get | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/try_variant_get |
| Decompress Zstandard data with try_zstd_decompress | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/try_zstd_decompress |
| List available string collations in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/tvf-collations |
| Use TableValuedFunction.inline in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/tvf-inline |
| Use TableValuedFunction.inline_outer in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/tvf-inline_outer |
| Use TableValuedFunction.json_tuple in PySpark Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/tvf-json_tuple |
| Use TableValuedFunction.stack in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/tvf-stack |
| Explode variant objects and arrays with variant_explode | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/tvf-variant_explode |
| Explode variants with outer semantics using variant_explode_outer | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/tvf-variant_explode_outer |
| Get DDL type strings with typeof in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/typeof |
| Uppercase strings with ucase in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/ucase |
| Create user-defined functions (UDFs) in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/udf |
| Create user-defined table functions (UDTFs) in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/udtf |
| Decode BASE64 strings with unbase64 in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/unbase64 |
| Convert hex strings to bytes with unhex | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/unhex |
| Generate uniform random values with uniform in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/uniform |
| Get days since epoch with unix_date in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/unix_date |
| Get microseconds since epoch with unix_micros | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/unix_micros |
| Get milliseconds since epoch with unix_millis | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/unix_millis |
| Get seconds since epoch with unix_seconds | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/unix_seconds |
| Convert time strings to Unix timestamps in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/unix_timestamp |
| Unwrap UDT columns to underlying types in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/unwrap_udt |
| Convert strings to uppercase with upper in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/upper |
| Decode URL-encoded strings with url_decode in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/url_decode |
| Encode strings as URLs with url_encode in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/url_encode |
| Get current database with user function in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/user |
| Generate UUID strings with uuid in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/uuid |
| Validate UTF-8 strings with validate_utf8 in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/validate_utf8 |
| Compute population variance with var_pop in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/var_pop |
| Compute sample variance with var_samp in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/var_samp |
| Use variance alias for var_samp in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/variance |
| Extract and cast sub-variants with variant_get | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/variant_get |
| Compute element-wise vector averages with vector_avg | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/vector_avg |
| Compute cosine similarity with vector_cosine_similarity | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/vector_cosine_similarity |
| Compute inner products with vector_inner_product | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/vector_inner_product |
| Compute Euclidean distance with vector_l2_distance | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/vector_l2_distance |
| Compute vector norms with vector_norm in PySpark | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/vector_norm |
| Use PySpark years partition transform in Databricks | https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/years |
| Configure Lakehouse Federation for Google BigQuery | https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery |
| Configure Lakehouse Federation for MySQL | https://learn.microsoft.com/en-us/azure/databricks/query-federation/mysql |
| Configure Lakehouse Federation for Oracle databases | https://learn.microsoft.com/en-us/azure/databricks/query-federation/oracle |
| Configure Lakehouse Federation for PostgreSQL | https://learn.microsoft.com/en-us/azure/databricks/query-federation/postgresql |
| Configure Lakehouse Federation for Amazon Redshift | https://learn.microsoft.com/en-us/azure/databricks/query-federation/redshift |
| Use remote_query to run SQL on external databases | https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries |
| Configure Lakehouse Federation for Salesforce Data 360 | https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud |
| Configure Databricks Lakehouse Federation to Snowflake | https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-basic-auth |
| Enable Snowflake Managed Iceberg catalog federation in Databricks | https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation |
| Configure Lakehouse Federation for SQL Server | https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server |
| Configure Lakehouse Federation for Azure Synapse | https://learn.microsoft.com/en-us/azure/databricks/query-federation/sqldw |
| Configure Lakehouse Federation for Teradata | https://learn.microsoft.com/en-us/azure/databricks/query-federation/teradata |
| Use Avro format with Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/query/formats/avro |
| Read binary files with Databricks binaryFile source | https://learn.microsoft.com/en-us/azure/databricks/query/formats/binary |
| Use CSV read/write options in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/query/formats/csv |
| Read and stream Excel files in Databricks | https://learn.microsoft.com/en-us/azure/databricks/query/formats/excel |
| Load image files using Databricks image source | https://learn.microsoft.com/en-us/azure/databricks/query/formats/image |
| Load MLflow experiment runs via DataFrameReader | https://learn.microsoft.com/en-us/azure/databricks/query/formats/mlflow-experiment |
| Query OpenSharing shared tables with Spark DataFrames | https://learn.microsoft.com/en-us/azure/databricks/query/formats/opensharing |
| Read and write ORC files in Databricks | https://learn.microsoft.com/en-us/azure/databricks/query/formats/orc |
| Read and write text files in Databricks | https://learn.microsoft.com/en-us/azure/databricks/query/formats/text |
| Use XML data with Azure Databricks and Spark | https://learn.microsoft.com/en-us/azure/databricks/query/formats/xml |
| Use Databricks Account SCIM v2.1 API | https://learn.microsoft.com/en-us/azure/databricks/reference/scim-2-1 |
| Manage Databricks Git folders with Terraform | https://learn.microsoft.com/en-us/azure/databricks/repos/automate-with-terraform |
| Set up Git provider credentials for Databricks | https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider |
| Manage Databricks Git folders and repository operations | https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos |
| Migrate from List Repos to Workspace APIs | https://learn.microsoft.com/en-us/azure/databricks/repos/migrate-list-repos |
| Transform complex and nested types in Databricks | https://learn.microsoft.com/en-us/azure/databricks/semi-structured/complex-types |
| Use higher-order array functions in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/semi-structured/higher-order-functions |
| Query and extract JSON string fields in Azure Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/semi-structured/json |
| Run Shiny R apps with Spark on Databricks | https://learn.microsoft.com/en-us/azure/databricks/sparkr/shiny |
| Use sparklyr with Azure Databricks from R | https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparklyr |
| Map SparkR APIs to sparklyr in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-migration |
| Migrate to latest Databricks SQL REST API | https://learn.microsoft.com/en-us/azure/databricks/sql/dbsql-api-latest |
| Use Databricks-specific SQL syntax and features | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/ |
| Use BEGIN END compound blocks in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/control-flow/compound-stmt |
| Fetch cursor rows with Databricks SQL FETCH | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/control-flow/fetch-stmt |
| Iterate query results with Databricks SQL FOR | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/control-flow/for-stmt |
| Control loop iterations with Databricks SQL ITERATE | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/control-flow/iterate-stmt |
| Exit loops and blocks with Databricks SQL LEAVE | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/control-flow/leave-stmt |
| Open and use cursors with Databricks SQL OPEN | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/control-flow/open-stmt |
| Use DELETE FROM on Delta tables in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-delete-from |
| Merge data into Delta tables using Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-merge-into |
| Update rows in Delta tables with Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-update |
| Use abs numeric function in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/abs |
| Use acos inverse cosine in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/acos |
| Use acosh inverse hyperbolic cosine in SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/acosh |
| Use add_months date function in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/add_months |
| Use agg metric view aggregate in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/agg |
| Aggregate arrays with custom reducer in SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/aggregate |
| Use ai_analyze_sentiment in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_analyze_sentiment |
| Use ai_classify SQL function for text labeling | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_classify |
| Use ai_decide SQL function in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_decide |
| Detect time series anomalies with ai_detect_anomalies | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_detect_anomalies |
| Use ai_embed for Databricks SQL embeddings | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_embed |
| Enrich data rows using ai_enrich SQL function | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_enrich |
| Extract structured data with ai_extract SQL function | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_extract |
| Invoke ai_fix_grammar SQL function in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_fix_grammar |
| Forecast time series using ai_forecast function | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_forecast |
| Invoke ai_gen SQL function for text generation | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_gen |
| Generate text with deprecated ai_generate_text | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_generate_text |
| Apply ai_mask SQL function for text redaction | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_mask |
| Parse documents with ai_parse_document in SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document |
| Train and use ai_predict_class in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_predict_class |
| Train and use ai_predict_value in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_predict_value |
| Prepare content for RAG using ai_prep_search | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_prep_search |
| Call model endpoints with ai_query in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query |
| Query knowledge sources with ai_search in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_search |
| Use ai_similarity SQL function for semantic scoring | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_similarity |
| Invoke ai_summarize SQL function for text summaries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_summarize |
| Run contribution analysis with ai_top_drivers | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_top_drivers |
| Transcribe audio using ai_transcribe in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_transcribe |
| Use ai_translate SQL function for language translation | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_translate |
| Use bitwise AND operator in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ampersandsign |
| Use logical AND predicate in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/and |
| Use any boolean aggregate in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/any |
| Return arbitrary group value with any_value | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/any_value |
| Compute approximate percentiles in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/approx_percentile |
| Find approximate top-k frequent items in SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/approx_top_k |
| Use approx_top_k_accumulate for DataSketches in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/approx_top_k_accumulate |
| Merge top-K sketches with approx_top_k_combine | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/approx_top_k_combine |
| Estimate top-k items from sketches in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/approx_top_k_estimate |
| Aggregate values into arrays with array_agg | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/array_agg |
| Append elements to arrays with array_append | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/array_append |
| Remove NULLs from arrays with array_compact | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/array_compact |
| Use copy_file in Databricks SQL for file handling | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/copy_file |
| Apply counter_diff window function in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/counter_diff |
| Create files with create_file in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/create_file |
| Use current_snapshot_version in AUTO CDC flows | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/current_snapshot_version |
| Use data_skipping_summary in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/data_skipping_summary |
| Use from_avro to parse Avro in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/from_avro |
| Use from_protobuf to decode Protobuf in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/from_protobuf |
| Use from_unixtime in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/from_unixtime |
| Convert UTC timestamps with from_utc_timestamp | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/from_utc_timestamp |
| Parse XML to structs with from_xml in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/from_xml |
| Extract JSON fields with get_json_object in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/get_json_object |
| Compute maximum values with greatest in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/greatest |
| Use grouping function for rollups in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/grouping |
| Determine aggregation levels with grouping_id in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/grouping_id |
| Use greater-than-or-equal operator in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/gteqsign |
| Use unsigned right shift operator in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/gtgtgtsign |
| Use signed right shift operator in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/gtgtsign |
| Use h3_boundaryasgeojson in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_boundaryasgeojson |
| Use h3_boundaryaswkb in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_boundaryaswkb |
| Use h3_boundaryaswkt in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_boundaryaswkt |
| Use h3_centerasgeojson in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_centerasgeojson |
| Use h3_centeraswkb in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_centeraswkb |
| Use h3_centeraswkt in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_centeraswkt |
| Compact H3 cell sets with h3_compact | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_compact |
| Cover geography with H3 cells using h3_coverash3 | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_coverash3 |
| Cover geography with H3 strings using h3_coverash3string | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_coverash3string |
| Compute H3 grid distance with h3_distance | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_distance |
| Convert H3 IDs to strings with h3_h3tostring | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_h3tostring |
| Generate H3 hex rings with h3_hexring | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_hexring |
| Check H3 parent-child with h3_ischildof | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_ischildof |
| Detect pentagon H3 cells with h3_ispentagon | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_ispentagon |
| Validate H3 cell IDs with h3_isvalid | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_isvalid |
| Get H3 k-ring neighbors with h3_kring | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_kring |
| Get H3 k-ring with distances using h3_kringdistances | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_kringdistances |
| Map longitude/latitude to H3 with h3_longlatash3 | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_longlatash3 |
| Map longitude/latitude to H3 strings with h3_longlatash3string | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_longlatash3string |
| Get max child H3 cell with h3_maxchild | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_maxchild |
| Get min child H3 cell with h3_minchild | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_minchild |
| Convert geometry point to H3 with h3_pointash3 | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_pointash3 |
| Convert geometry point to H3 string with h3_pointash3string | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_pointash3string |
| Polyfill areas with H3 BIGINT IDs using h3_polyfillash3 | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_polyfillash3 |
| Polyfill areas with H3 strings using h3_polyfillash3string | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_polyfillash3string |
| Get H3 cell resolution with h3_resolution | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_resolution |
| Convert H3 strings to BIGINT with h3_stringtoh3 | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_stringtoh3 |
| Tessellate geography with H3 WKB using h3_tessellateaswkb | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_tessellateaswkb |
| List child H3 cells with h3_tochildren | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_tochildren |
| Get parent H3 cell with h3_toparent | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_toparent |
| Safely cover geography with H3 using h3_try_coverash3 | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_try_coverash3 |
| Safely cover geography with H3 strings using h3_try_coverash3string | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_try_coverash3string |
| Use h3_try_distance in Databricks SQL safely | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_try_distance |
| Safely polyfill areas with H3 BIGINT using h3_try_polyfillash3 | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_try_polyfillash3 |
| Safely polyfill areas with H3 strings using h3_try_polyfillash3string | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_try_polyfillash3string |
| Handle H3 tessellation failures with h3_try_tessellateaswkb | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/h3_try_tessellateaswkb |
| Use Databricks SQL isearch and replacement functions | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/isearch |
| Invoke Java methods from Databricks SQL with java_method | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/java_method |
| Use kll_merge_agg_bigint in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/kll_merge_agg_bigint |
| Use kll_sketch_to_string_float in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/kll_sketch_to_string_float |
| Compute kurtosis with Databricks SQL aggregate | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/kurtosis |
| Use lag analytic window function in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lag |
| Use last aggregate function in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/last |
| Get month end dates with last_day in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/last_day |
| Use last_snapshot_version in AUTO CDC flows | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/last_snapshot_version |
| Use last_value aggregate function in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/last_value |
| Convert strings to lowercase with lcase in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lcase |
| Use lead analytic window function in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lead |
| Find minimum values with least in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/least |
| Extract left substrings with left in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/left |
| Measure string length with len in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/len |
| Measure string length with length in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/length |
| Compute Levenshtein distance in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/levenshtein |
| Use list_files table-valued function in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/list_files |
| Compute natural logarithms with ln in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ln |
| Find substring positions with locate in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/locate |
| Compute logarithms with custom base in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/log |
| Compute base-10 logs with log10 in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/log10 |
| Compute base-2 logs with log2 in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/log2 |
| Convert strings to lowercase with lower in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lower |
| Left-pad strings with lpad in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lpad |
| Use null-safe equality <=> operator in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lteqgtsign |
| Use <= comparison operator in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lteqsign |
| Use <> inequality operator in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ltgtsign |
| Trim leading characters with ltrim in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ltrim |
| Use < less-than operator in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ltsign |
| Validate numbers with luhn_check in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/luhn_check |
| Use make_date in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/make_date |
| Create day-time intervals with make_dt_interval | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/make_dt_interval |
| Sanitize UTF-8 strings with make_valid_utf8 in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/make_valid_utf8 |
| Create year-month intervals with make_ym_interval | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/make_ym_interval |
| Build map literals with map function in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/map |
| Merge maps with map_concat in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/map_concat |
| Use map_contains_key in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/map_contains_key |
| Apply mask function for data in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/mask |
| Use match_number in Databricks SQL MATCH_RECOGNIZE | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/match_number |
| Use first navigation function in MATCH_RECOGNIZE | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/match_recognize_first |
| Use last navigation function in MATCH_RECOGNIZE | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/match_recognize_last |
| Use next navigation function in MATCH_RECOGNIZE | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/match_recognize_next |
| Use prev navigation function in MATCH_RECOGNIZE | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/match_recognize_prev |
| Use max aggregate in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/max |
| Use mean aggregate in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/mean |
| Use min aggregate in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/min |
| Use next_day date function in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/next_day |
| Use parse_timestamp in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/parse_timestamp |
| Extract URL components with parse_url in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/parse_url |
| Generate row positions with posexplode in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/posexplode |
| Apply posexplode_outer with Databricks named parameters | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/posexplode_outer |
| Format strings with printf using Java Formatter in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/printf |
| Use read_files table function in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_files |
| Ingest Kafka data using read_kafka in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_kafka |
| Use read_kinesis in Databricks SQL for Kinesis streams | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_kinesis |
| Use read_pubsub to stream from Google Pub/Sub | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_pubsub |
| Use read_pulsar to stream from Pulsar in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_pulsar |
| Read streaming state metadata with read_state_metadata | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_state_metadata |
| Query streaming state with read_statestore in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_statestore |
| Aggregate arrays with reduce in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/reduce |
| Call JVM methods with reflect in Databricks Runtime | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/reflect |
| Use regexp operator (rlike synonym) in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp |
| Count regex matches with regexp_count in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp_count |
| Extract substrings with regexp_extract in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp_extract |
| Extract all matches with regexp_extract_all in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp_extract_all |
| Find regex positions with regexp_instr in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp_instr |
| Match patterns with regexp_like in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp_like |
| Replace substrings using regexp_replace in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp_replace |
| Return regex substrings with regexp_substr in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp_substr |
| Compute regression mean X with regr_avgx in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regr_avgx |
| Compute regression mean Y with regr_avgy in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regr_avgy |
| Count regression pairs with regr_count in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regr_count |
| Get regression intercept with regr_intercept in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regr_intercept |
| Compute R-squared with regr_r2 in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regr_r2 |
| Get regression slope with regr_slope in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regr_slope |
| Compute sum of products with regr_sxy in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regr_sxy |
| Compute sum of squares Y with regr_syy in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regr_syy |
| Query remote databases with remote_query in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/remote_query |
| Repeat strings or expressions with repeat in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/repeat |
| Replace substrings with replace in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/replace |
| Reverse strings or arrays with reverse in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/reverse |
| Get rightmost characters with right in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/right |
| Round to whole numbers with rint in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/rint |
| Round values with HALF_UP mode in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/round |
| Assign row numbers with row_number window function | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/row_number |
| Right-pad strings with rpad in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/rpad |
| Trim trailing characters with rtrim in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/rtrim |
| Use schema_of_avro in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/schema_of_avro |
| Infer CSV schema with schema_of_csv in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/schema_of_csv |
| Infer JSON schema with schema_of_json in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/schema_of_json |
| Aggregate JSON schemas with schema_of_json_agg | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/schema_of_json_agg |
| Infer VARIANT schema with schema_of_variant in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/schema_of_variant |
| Aggregate VARIANT schemas with schema_of_variant_agg | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/schema_of_variant_agg |
| Use schema_of_xml in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/schema_of_xml |
| Use deprecated search function in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/search |
| Find IPs in CIDR blocks with search_ip | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/search_ip |
| Use Databricks SQL secret() to access stored secrets | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/secret |
| Get current Databricks user with session_user | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/session_user |
| Modify linestrings with st_addpoint in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_addpoint |
| Compute geometry area with st_area in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_area |
| Export geometries as WKB using st_asbinary | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_asbinary |
| Use st_asewkt to output EWKT geography/geometry | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_asewkt |
| Convert geography/geometry to GeoJSON with st_asgeojson | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_asgeojson |
| Convert geography/geometry to WKT with st_astext | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_astext |
| Use st_aswkb for WKB output with endianness control | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_aswkb |
| Convert geography/geometry to WKT with st_aswkt | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_aswkt |
| Compute north-based azimuth with st_azimuth | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_azimuth |
| Get geometry boundary using st_boundary | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_boundary |
| Create geometry buffers with st_buffer | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_buffer |
| Compute geometry centroid with st_centroid | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_centroid |
| Find closest point on geometry with st_closestpoint | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_closestpoint |
| Collect multiple geometries into one with st_collect | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_collect |
| Aggregate geometries into collections using st_collect_agg | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_collect_agg |
| Compute concave hull of geometry with st_concavehull | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_concavehull |
| Test geometry containment with st_contains | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_contains |
| Compute convex hull of geometry with st_convexhull | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_convexhull |
| Check if geometry covers another with st_covers | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_covers |
| Determine if geometries cross using st_crosses | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_crosses |
| Compute geometry difference with st_difference | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_difference |
| Get geometry topological dimension with st_dimension | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_dimension |
| Check if geometries are disjoint with st_disjoint | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_disjoint |
| Compute 2D Cartesian distance with st_distance | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_distance |
| Compute spherical distance on WGS84 with st_distancesphere | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_distancesphere |
| Compute geodesic distance on WGS84 with st_distancespheroid | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_distancespheroid |
| Split geometry into single parts with st_dump | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_dump |
| Test distance threshold with st_dwithin | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_dwithin |
| Get endpoint of linestring with st_endpoint | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_endpoint |
| Compute minimum bounding box with st_envelope | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_envelope |
| Aggregate geometry envelopes with st_envelope_agg | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_envelope_agg |
| Check geometric equality with st_equals | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_equals |
| Estimate best projected SRID with st_estimatesrid | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_estimatesrid |
| Swap X/Y coordinates of geometry with st_flipcoordinates | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_flipcoordinates |
| Force geography/geometry to 2D with st_force2d | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_force2d |
| Parse EWKT geography (SRID 4326) with st_geogfromewkt | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geogfromewkt |
| Parse GeoJSON to geography (SRID 4326) with st_geogfromgeojson | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geogfromgeojson |
| Parse WKT to geography (SRID 4326) with st_geogfromtext | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geogfromtext |
| Parse WKB to geography (SRID 4326) with st_geogfromwkb | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geogfromwkb |
| Parse WKT to geography (SRID 4326) with st_geogfromwkt | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geogfromwkt |
| Generate geohash for geometry with st_geohash | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geohash |
| Access n-th geometry with st_geometryn | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geometryn |
| Get geometry type with st_geometrytype | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geometrytype |
| Use st_geomfromewkb in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geomfromewkb |
| Use st_geomfromewkt in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geomfromewkt |
| Convert geohash to geometry with st_geomfromgeohash | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geomfromgeohash |
| Use st_geomfromgeojson in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geomfromgeojson |
| Parse WKT to geometry with st_geomfromtext | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geomfromtext |
| Parse WKB to geometry with st_geomfromwkb | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geomfromwkb |
| Parse WKT to geometry with st_geomfromwkt | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_geomfromwkt |
| Get interior ring by index with st_interiorringn | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_interiorringn |
| Compute geometry intersection with st_intersection | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_intersection |
| Test geometry intersection with st_intersects | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_intersects |
| Check empty geography/geometry with st_isempty | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_isempty |
| Validate geometry with st_isvalid | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_isvalid |
| Measure length of geography/geometry with st_length | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_length |
| Access M coordinate with st_m | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_m |
| Create bounding box geometry with st_makeenvelope | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_makeenvelope |
| Build linestring from geometries with st_makeline | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_makeline |
| Create point geometry with st_makepoint | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_makepoint |
| Construct polygon geometry with st_makepolygon | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_makepolygon |
| Fix invalid geometry with st_makevalid | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_makevalid |
| Convert to multi-geometry with st_multi | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_multi |
| Get coordinate dimension with st_ndims | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_ndims |
| Count points in geography/geometry with st_npoints | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_npoints |
| Count rings in polygons with st_nrings | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_nrings |
| Count geometries in collection with st_numgeometries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_numgeometries |
| Count interior rings with st_numinteriorrings | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_numinteriorrings |
| Count points in geography/geometry with st_numpoints | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_numpoints |
| Test geometry overlap with st_overlaps | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_overlaps |
| Measure perimeter of geography/geometry with st_perimeter | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_perimeter |
| Create point with SRID using st_point | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_point |
| Convert geohash to point with st_pointfromgeohash | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_pointfromgeohash |
| Access n-th point in linestring with st_pointn | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_pointn |
| Find interior point with st_pointonsurface | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_pointonsurface |
| Remove point from linestring with st_removepoint | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_removepoint |
| Reverse geography/geometry with st_reverse | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_reverse |
| Rotate geometry around Z axis with st_rotate | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_rotate |
| Scale geometry coordinates with st_scale | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_scale |
| Set point in linestring with st_setpoint | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_setpoint |
| Set SRID on geography/geometry with st_setsrid | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_setsrid |
| Use st_simplify for geospatial geometry in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_simplify |
| Snap geometry coordinates to grid with st_snaptogrid | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_snaptogrid |
| Retrieve SRID from geospatial values with st_srid | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_srid |
| Get linestring start point using st_startpoint | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_startpoint |
| Test geometry adjacency with st_touches in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_touches |
| Transform geometry coordinate systems with st_transform | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_transform |
| Compute geometry unions with st_union in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_union |
| Aggregate geometry unions using st_union_agg | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_union_agg |
| Check spatial containment with st_within in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_within |
| Access point X coordinate using st_x | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_x |
| Get maximum X extent of geometry with st_xmax | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_xmax |
| Get minimum X extent of geometry with st_xmin | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_xmin |
| Access point Y coordinate using st_y | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_y |
| Get maximum Y extent of geometry with st_ymax | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_ymax |
| Get minimum Y extent of geometry with st_ymin | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_ymin |
| Access point Z coordinate using st_z | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_z |
| Get maximum Z extent of geometry with st_zmax | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_zmax |
| Get minimum Z extent of geometry with st_zmin | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_zmin |
| Use streaming_batch_id in Databricks SQL streaming | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/streaming_batch_id |
| Use table_changes for Delta Lake change data feed in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/table_changes |
| Use time_bucket in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/time_bucket |
| Convert microseconds since epoch to Databricks timestamp | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/timestamp_micros |
| Convert milliseconds since epoch to Databricks timestamp | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/timestamp_millis |
| Convert seconds since epoch to Databricks timestamp | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/timestamp_seconds |
| Use Databricks SQL to_date for date casting | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_date |
| Use to_file function in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_file |
| Convert structs to Protobuf with Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_protobuf |
| Cast expressions to TIME in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_time |
| Cast expressions to TIMESTAMP in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_timestamp |
| Use timestamp with local time zone in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_timestamp_ltz |
| Use timestamp without time zone in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_timestamp_ntz |
| Safely cast values with try_cast in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_cast |
| Use try_copy_file in Databricks SQL for file BLOB handling | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_copy_file |
| Handle division safely with try_divide in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_divide |
| Safely access array and map elements with try_element_at | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_element_at |
| Convert IP addresses to binary with try_ip_as_binary | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_ip_as_binary |
| Convert IP addresses to strings with try_ip_as_string | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_ip_as_string |
| Normalize CIDR blocks with try_ip_cidr in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_ip_cidr |
| Normalize IP addresses with try_ip_host in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_ip_host |
| Create intervals safely with try_make_interval | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_make_interval |
| Build timestamps safely with try_make_timestamp | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_make_timestamp |
| Create local time zone timestamps with try_make | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_make_timestamp_ltz |
| Create no-time-zone timestamps with try_make | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_make_timestamp_ntz |
| Compute safe remainders with try_mod in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_mod |
| Parse JSON safely to VARIANT with try_parse_json | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_parse_json |
| Parse timestamps safely with try_parse_timestamp | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_parse_timestamp |
| Invoke Java methods safely with try_reflect in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_reflect |
| Retrieve Databricks secrets safely with try_secret | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_secret |
| Perform overflow-safe subtraction with try_subtract | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_subtract |
| Cast values to BINARY safely with try_to_binary | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_to_binary |
| Use try_to_date for safe date casting in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_to_date |
| Use try_to_file in Databricks SQL for file references | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_to_file |
| Parse geographies safely with try_to_geography in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_to_geography |
| Parse geometries safely with try_to_geometry in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_to_geometry |
| Cast formatted strings to DECIMAL with try_to_number | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_to_number |
| Use try_to_time for safe time casting in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_to_time |
| Use try_to_timestamp for safe timestamp casting in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_to_timestamp |
| Validate UTF-8 strings with try_validate_utf8 in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_validate_utf8 |
| Decompress Zstandard data safely with try_zstd_decompress | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_zstd_decompress |
| Compute tuple sketch difference with double summaries in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_difference_double |
| Compute tuple sketch difference with integer summaries in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_difference_integer |
| Compute difference between TupleSketch and Theta Sketch in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_difference_theta_double |
| Compute integer TupleSketch and Theta Sketch difference in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_difference_theta_integer |
| Aggregate TupleSketch intersections with double summaries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_intersection_agg_double |
| Aggregate TupleSketch intersections with integer summaries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_intersection_agg_integer |
| Compute intersection of double TupleSketches in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_intersection_double |
| Compute intersection of integer TupleSketches in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_intersection_integer |
| Intersect TupleSketch and Theta Sketch with double summaries in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_intersection_theta_double |
| Intersect integer TupleSketch and Theta Sketch in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_intersection_theta_integer |
| Build TupleSketch aggregates with double summaries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_sketch_agg_double |
| Build TupleSketch aggregates with integer summaries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_sketch_agg_integer |
| Estimate unique keys from TupleSketch with double summaries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_sketch_estimate_double |
| Estimate unique keys from TupleSketch with integer summaries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_sketch_estimate_integer |
| Aggregate TupleSketch double summaries by mode | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_sketch_summary_double |
| Use tuple_sketch_summary_integer in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_sketch_summary_integer |
| Retrieve theta (sampling rate) from TupleSketch double summaries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_sketch_theta_double |
| Retrieve theta (sampling rate) from TupleSketch integer summaries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_sketch_theta_integer |
| Union TupleSketches with double summaries in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_union_agg_double |
| Union double TupleSketches in Databricks Runtime | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_union_double |
| Use tuple_union_integer in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_union_integer |
| Use tuple_union_theta_double in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_union_theta_double |
| Use tuple_union_theta_integer in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tuple_union_theta_integer |
| Call unix_micros for timestamps in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/unix_micros |
| Use unix_millis in Databricks SQL and Runtime | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/unix_millis |
| Use unix_nanos for nanosecond timestamps in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/unix_nanos |
| Call unix_seconds in Databricks SQL and Runtime | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/unix_seconds |
| Decode URL-encoded strings in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/url_decode |
| Encode strings as URLs in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/url_encode |
| Manipulate VARIANT arrays with variant_array_append | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/variant_array_append |
| Remove fields using variant_delete in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/variant_delete |
| Insert fields with variant_insert in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/variant_insert |
| Select VARIANT elements using variant_pick | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/variant_pick |
| Set VARIANT values with variant_set in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/variant_set |
| Strip nulls from VARIANT data with variant_strip_nulls | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/variant_strip_nulls |
| Use vector_norm SQL function in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/vector_norm |
| Query AI Search indexes using vector_search in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/vector_search |
| Define hopping sliding windows in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/window |
| Use xpath_boolean in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/xpath_boolean |
| Use xpath_double in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/xpath_double |
| Use xpath_float in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/xpath_float |
| Use xpath_int in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/xpath_int |
| Use xpath_long in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/xpath_long |
| Use xpath_number in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/xpath_number |
| Use xpath_short SQL function in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/xpath_short |
| Use xpath_string in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/xpath_string |
| Compute xxhash64 hashes in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/xxhash64 |
| Extract year values in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/year |
| Use zeroifnull for NULL handling in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/zeroifnull |
| Merge arrays with zip_with in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/zip_with |
| Compress data with zstd_compress in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/zstd_compress |
| Decompress data with zstd_decompress in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/zstd_decompress |
| Use Databricks SQL FILE functions for unstructured data | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-file-functions-quickstart |
| Browse Databricks SQL built-in functions alphabetically | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin-alpha |
| Create user-defined aggregate functions in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-udf-aggregate |
| Integrate Hive UDFs, UDAFs, and UDTFs with Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-udf-hive |
| Implement external scalar UDFs in Databricks Runtime | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-udf-scalar |
| Apply H3 geospatial functions in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-h3-geospatial-functions |
| Browse H3 geospatial functions in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-h3-geospatial-functions-alpha |
| Analyze flight data with H3 functions in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-h3-geospatial-functions-examples |
| Get started with H3 geospatial functions in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-h3-geospatial-functions-quickstart |
| Use Apache Hive-compatible features in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-hive-compatibility |
| Work with IP address functions in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-ip-functions |
| Write and use lambda functions in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-lambda-functions |
| Write SQL scripts with procedural logic in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-scripting |
| Use ST geospatial functions in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-st-geospatial-functions |
| Alphabetical reference of Databricks ST geospatial APIs | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-st-geospatial-functions-alpha |
| Compute Delta table storage metrics with ANALYZE | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-analyze-compute-storage-metrics |
| Drop optimizer statistics on Databricks tables | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-analyze-drop-statistics |
| Cache tables and queries with Databricks CACHE TABLE | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-cache-cache-table |
| Clear Apache Spark cache with CLEAR CACHE in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-cache-clear-cache |
| Refresh cached user-defined functions with REFRESH FUNCTION | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-cache-refresh-function |
| Refresh cached tables and views with REFRESH TABLE | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-cache-refresh-table |
| Uncache tables and views with UNCACHE TABLE in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-cache-uncache-table |
| Describe Unity Catalog catalogs in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-catalog |
| Describe connections in Databricks Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-connection |
| Describe credentials in Databricks Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-credential |
| Describe schemas using DATABASE alias in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-database |
| Describe functions in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-function |
| Describe governed tags in Databricks Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-governed-tag |
| Describe external locations in Databricks Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-location |
| Describe stored procedures in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-procedure |
| Describe Delta Sharing providers in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-provider |
| Use DESCRIBE QUERY in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-query |
| Describe Delta Sharing recipients in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-recipient |
| Describe schemas in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-schema |
| Describe Delta Sharing shares in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-share |
| Use DESCRIBE TABLE in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-table |
| Use DESCRIBE VOLUME with Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-volume |
| Show all objects in a Databricks share | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-all-in-share |
| Show catalogs in Databricks Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-catalogs |
| Show table columns in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-columns |
| Show connections in Databricks Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-connections |
| Show schemas using DATABASE alias in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-databases |
| List and filter functions with SHOW FUNCTIONS | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-functions |
| Show external locations in Databricks Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-locations |
| Show table partitions in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-partitions |
| Retrieve optimizer stats with SHOW STATISTICS | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-statistics |
| List accessible volumes with SHOW VOLUMES | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-volumes |
| Implement Unity Catalog stored procedures | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-procedure |
| Drop Unity Catalog stored procedures | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-procedure |
| Insert data into Databricks tables with SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-dml-insert-into |
| Inspect query plans with EXPLAIN in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-explain |
| Check materialized view incrementalization with EXPLAIN CREATE MATERIALIZED VIEW | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-explain-materialized-view |
| Compose queries with SQL pipeline syntax in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-pipeline |
| Use BIN BY for time-range binning in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-bin-by |
| Select columns and expressions with SELECT clause in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-column-list |
| Use Databricks SQL query hints for optimization | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-hints |
| Perform JOIN operations in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-join |
| Use LATERAL VIEW with generator functions in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-lateral-view |
| Apply LIMIT clause in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-limit |
| Apply MATCH_RECOGNIZE patterns in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-match-recognize |
| Define pattern variables with MATCH_RECOGNIZE | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-match-recognize-define |
| Specify MATCH_RECOGNIZE MEASURES in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-match-recognize-measures |
| Define MATCH_RECOGNIZE PATTERN in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-match-recognize-pattern |
| Define reusable WINDOW specifications in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-named-window |
| Use NEAREST BY clause for similarity joins in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-nearest-by |
| Use ORDER BY in Databricks SQL queries | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-orderby |
| Transform rows to columns with PIVOT in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-pivot |
| Filter window function results with QUALIFY in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-qualify |
| Sample tables with TABLESAMPLE in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-sampling |
| Use SORT BY and partition ordering in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-sortby |
| Invoke table-valued functions in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-tvf |
| Create inline tables with VALUES clause in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-values |
| Configure WATERMARK clause for streaming queries in Databricks | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-watermark |
| Filter rows with WHERE clause in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-where |
| Run BEGIN ATOMIC transactions in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin-atomic |
| Use ROLLBACK for Databricks SQL transactions | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-rollback |
| Define window frame clauses in Databricks SQL | https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-window-functions-frame |
| Use Python to manage Databricks standalone pipelines | https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/using-python |
| Consume Databricks SQL alert webhook payloads | https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/webhook-payload |
| Build custom stateful apps with transformWithState | https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/ |
| Use async transformWithState for higher throughput | https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async |
| Example Databricks transformWithState stateful applications | https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/examples |
| Use legacy mapGroupsWithState stateful operators | https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/legacy |
| Use Avro with Kafka and Schema Registry in Databricks | https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/avro-dataframe |
| Stream to and from Delta Lake tables with Structured Streaming | https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake |
| Use Databricks Structured Streaming with external systems | https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/examples |
| Use foreachBatch to write custom streaming sinks | https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/foreach |
| Write Structured Streaming data to Lakebase/PostgreSQL | https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/lakebase |
| Process protobuf data with Databricks Structured Streaming | https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/protocol-buffers |
| Implement Databricks real-time mode with Kafka and Lakebase | https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/examples |
| Use streaming_batch_id() for per-micro-batch operations | https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/streaming-batch-id |
| Drop and replace tables in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/tables/operations/drop-table |
| Implement advanced Databricks metric view measures | https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques |
| Model joins inside Databricks metric views | https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/joins |
| Use LOD expressions in Databricks metric views | https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/level-of-detail |
| Query Unity Catalog metric views with MEASURE | https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/query |
| Build a joined sales metric view on TPC-H | https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example |
| Join Databricks metric views correctly in SQL | https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/user-joins |
| Implement Scala user-defined aggregate functions in Databricks | https://learn.microsoft.com/en-us/azure/databricks/udf/aggregate-scala |
| Create and use pandas UDFs in Databricks | https://learn.microsoft.com/en-us/azure/databricks/udf/pandas |
| Implement batch Python UDFs with Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/udf/python-batch-udf |
| Implement Python user-defined table functions in Databricks | https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf |
| Register and govern Scala/Java UDFs in Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc |
| Create and manage SQL/Python UDFs in Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog |
| Send first model request via Unity Gateway endpoints | https://learn.microsoft.com/en-us/azure/databricks/unity-gateway/quickstart |
| Connect Workday as Genie One people source | https://learn.microsoft.com/en-us/azure/databricks/unity-ontology/connect-people-source |
| Integrate external BI knowledge sources into Unity Ontology | https://learn.microsoft.com/en-us/azure/databricks/unity-ontology/external-knowledge-sources/ |
| Connect Power BI semantic models as Unity Ontology source | https://learn.microsoft.com/en-us/azure/databricks/unity-ontology/external-knowledge-sources/power-bi |
| Process FILE columns with Python/Scala/SQL UDFs | https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs |
| Use Azure Databricks Files API with volumes | https://learn.microsoft.com/en-us/azure/databricks/volumes/files-api |
| Manage and access files in Unity Catalog volumes | https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files |
