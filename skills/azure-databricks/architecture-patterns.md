# Azure Databricks — Architecture & Design Patterns

> This is a reference file for the main [SKILL.md](SKILL.md). This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

### Architecture & Design Patterns
| Topic | URL |
|-------|-----|
| Design cross-region disaster recovery architecture for Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery |
| Understand managed disaster recovery behavior and limitations in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery |
| Build an intelligent document processing pipeline with AI Functions | https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/idp-pipeline-tutorial |
| Choose Databricks intelligent document processing approaches | https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/intelligent-document-processing |
| Design multi-agent systems with Supervisor Agent on Databricks | https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor |
| Design multi-agent orchestrators on Databricks Apps | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/multi-agent-apps |
| Use packaged clean rooms for provider-consumer collaboration | https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/packaged-clean-rooms |
| Choose data modeling options in AI/BI dashboards | https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/ |
| Design dashboard relationships for multi-fact AI/BI models | https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/ |
| Implement fan-in and fan-out in Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/data-engineering/fan-in-fan-out |
| Design schema evolution for Databricks pipelines | https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution |
| Model CDC and snapshots in Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc |
| Design data quality monitoring with Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/ |
| Use data profiling for table and model monitoring | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/ |
| Implement horizontal scaling patterns for Databricks Apps | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/horizontal-scaling |
| Use Genie for Industries context engines for domain AI | https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-for-industries |
| Use Unity Catalog naming and access pattern for large organizations | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/data-governance-strategy/medium-large-organizations |
| Apply Unity Catalog pattern for small Databricks organizations | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/data-governance-strategy/small-organizations |
| Understand Lakeflow Connect connector architecture | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/ |
| Apply common patterns for Lakeflow managed ingestion | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/common-patterns |
| Choose and configure continuous mode for CDC pipelines | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/continuous-integrated-cdc |
| Understand Oracle integrated CDC connector concepts | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/oracle-concepts |
| Configure SCD type 1 and 2 history in Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/scd |
| Design Zerobus Ingest schemas for validation and evolution | https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-schema-management |
| Use metadata-driven For each jobs with control tables | https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial |
| Apply data and AI governance architecture in Databricks | https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/data-governance/ |
| Design HA and disaster recovery for Databricks | https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/ha-dr |
| Design interoperability and usability for Databricks platforms | https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/interoperability-and-usability/ |
| Design operational excellence architecture for Databricks | https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/ |
| Apply performance efficiency principles to Databricks | https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/ |
| Apply reliability architecture principles to Databricks | https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reliability/ |
| Apply dimensional modeling with Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/dimensional-modeling |
| Design bitemporal AUTO CDC tables in Lakeflow | https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-bitemporal |
| Apply Lakeflow pipeline patterns across lifecycle stages | https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/how-to-use-pipelines |
| Replicate external RDBMS tables with AUTO CDC | https://learn.microsoft.com/en-us/azure/databricks/ldp/database-replication |
| Design Lakeflow flows for streaming and backfill | https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples |
| Backfill historical data in Lakeflow pipelines | https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-backfill |
| Use REPLACE USING flows for partial snapshots | https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using |
| Use REPLACE WHERE flows for batch recomputes | https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-where |
| Design online workflows with Databricks Feature Serving | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-workflows |
| Choose Databricks model deployment patterns | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/mlops/deployment-patterns |
| Use Triton backend for high-throughput GPU serving | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-triton |
| Choose between single-node and distributed training on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/ |
| Choose and train deep learning recommenders on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-recommender-models |
| Design Lakebase high availability compute topology | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability |
| Use point-in-time branches to query historical Lakebase data | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/point-in-time-branching |
| Compose and govern agents using Omnigent on Databricks | https://learn.microsoft.com/en-us/azure/databricks/omnigent/ |
| Connect Databricks Serverless Private Git to on-prem Git | https://learn.microsoft.com/en-us/azure/databricks/repos/connect-on-prem-git-server |
| Design serverless private Git connectivity in Databricks | https://learn.microsoft.com/en-us/azure/databricks/repos/serverless-private-git |
| Connect Databricks workspaces to on-premises via hub-and-spoke | https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/on-prem-network |
| Apply data exfiltration protection reference architectures | https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture |
| Choose Azure Databricks network reference architectures | https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/ |
| Use hardened connectivity architecture for Databricks | https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/hardened-connectivity |
| Design isolated environment architecture for Databricks | https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/isolated-environment |
| Implement managed security network architecture for Databricks | https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/managed-security |
| Understand serverless connectivity options to on-premises networks | https://learn.microsoft.com/en-us/azure/databricks/security/network/onprem/ |
| Connect serverless to on-premises HTTP(S) via Azure Application Gateway | https://learn.microsoft.com/en-us/azure/databricks/security/network/onprem/azure-app-gateway |
| Use serverless outbound IP ranges to reach public endpoints | https://learn.microsoft.com/en-us/azure/databricks/security/network/onprem/outbound-ips |
| Design private network gateways for on-premises connectivity | https://learn.microsoft.com/en-us/azure/databricks/security/network/onprem/private-gateway |
| Use Private Link service to connect serverless to on-premises | https://learn.microsoft.com/en-us/azure/databricks/security/network/onprem/private-link-service |
| Connect serverless to on-premises via SSH reverse tunnels | https://learn.microsoft.com/en-us/azure/databricks/security/network/onprem/reverse-ssh |
| Choose storage patterns for semi-structured data in Databricks | https://learn.microsoft.com/en-us/azure/databricks/semi-structured/ |
| Use real-time mode for low-latency streaming on Databricks | https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/concepts |
| Use catalog commits for Databricks transactions | https://learn.microsoft.com/en-us/azure/databricks/tables/features/catalog-commits |
| Select aggregation strategies in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/transform/aggregation |
