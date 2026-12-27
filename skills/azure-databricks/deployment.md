# Azure Databricks — Deployment

> This is a reference file for the main [SKILL.md](SKILL.md). This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

### Deployment
| Topic | URL |
|-------|-----|
| Deploy Azure Databricks workspaces using ARM templates | https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/arm-template |
| Deploy Databricks workspaces using Azure CLI | https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/azure-cli |
| Provision Azure Databricks workspaces with Bicep | https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/bicep |
| Deploy Azure Databricks workspaces with PowerShell | https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/powershell |
| Build and deploy custom agents with Agent Bricks CLI | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli |
| Deploy agents with legacy MLflow AgentServer vs Agent Bricks | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent |
| Set up CI/CD for Databricks Apps agents | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/cicd-agent-app |
| Author Python agents and deploy them on Model Serving | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving |
| Deploy Databricks agents on Model Serving | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent |
| Productionize Databricks Apps agents for scale | https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/productionize-agent |
| Deploy Databricks agents to managed compute | https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/ |
| Deploy custom MCP servers on Databricks Apps | https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/custom-mcp |
| Create, publish, and sync Unity Gateway Skills | https://learn.microsoft.com/en-us/azure/databricks/agents/uc-skills/create-share-uc-skills |
| Roll out coding agent configurations with MDM | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-rollout |
| Migrate legacy AI Gateway endpoints to Unity Gateway | https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/migrate-to-unity-gateway |
| Deploy OSS embedding models for AI Search | https://learn.microsoft.com/en-us/azure/databricks/ai-search/embedding-with-oss-models |
| Load test Databricks AI Search endpoints for production readiness | https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test |
| Deploy Databricks stacks using the legacy Stack CLI | https://learn.microsoft.com/en-us/azure/databricks/archive/dev-tools/cli/stack-cli |
| Deploy MLflow models with legacy Databricks Model Serving | https://learn.microsoft.com/en-us/azure/databricks/archive/legacy-model-serving/model-serving |
| Clone legacy Databricks dashboards to AI/BI dashboards | https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/clone-legacy-to-aibi |
| Get started enabling Unity Catalog in Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/get-started |
| Migrate Hive metastore tables to Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate |
| Deploy Lakeflow Designer visual data prep to production | https://learn.microsoft.com/en-us/azure/databricks/designer/production |
| Run Databricks bundles in air-gapped environments | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/airgapped-environment |
| Deploy Databricks apps using Declarative Bundles | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial |
| Use deployment history for Databricks bundles | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/deployments |
| Migrate Databricks bundles to direct deployment engine | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/direct |
| Create and deploy a Databricks bundle from scratch | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle |
| Create and deploy Databricks MLOps Stacks with Bundles | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/mlops-stacks |
| Deploy and manage Lakeflow pipelines with Bundles | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial |
| Build and deploy Scala JARs with Bundles | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/scala-jar |
| Deploy Databricks bundles from the workspace | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-deploy |
| Create and deploy bundles in Databricks workspace | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-tutorial |
| Implement CI/CD pipelines for Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/ |
| Set up Azure DevOps CI/CD for Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops |
| Design CI/CD workflows for Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows |
| Use GitHub Actions for Azure Databricks CI/CD | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/github |
| Set up Jenkins-based CI/CD for Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins |
| Automate Databricks Apps deployment with GitHub Actions | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions |
| Deploy Databricks Apps via UI and CLI | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy |
| Configure horizontal scaling for Databricks Apps | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/horizontal-scaling |
| Configure zero-downtime deployments for Databricks Apps | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/zero-downtime-deployments |
| Automate Unity Catalog deployment with Terraform | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/automate-uc |
| Manage Databricks workspace resources with Terraform | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/workspace-management |
| Define and deploy Declarative Automation Bundles | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/bundles |
| Run files and notebooks as Databricks jobs from VS Code | https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/run |
| Configure Genie One Chrome extension as new tab | https://learn.microsoft.com/en-us/azure/databricks/genie-one/chrome-extension |
| Install and use the Genie One desktop app | https://learn.microsoft.com/en-us/azure/databricks/genie-one/desktop |
| Deploy and use the Genie mobile app for business users | https://learn.microsoft.com/en-us/azure/databricks/genie-one/mobile |
| Deploy and secure the Genie mobile app | https://learn.microsoft.com/en-us/azure/databricks/genie-one/mobile-admin |
| Deploy SQL Server CDC pipeline with Databricks bundles | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/access-your-data/managed-connectors/dabs-definition |
| Deploy dev, staging, and prod Databricks workspaces | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/infra-setup/create-workspaces/ |
| Deploy classic Azure Databricks workspace with VNet | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/infra-setup/create-workspaces/azure/manual |
| Create an Azure Databricks serverless workspace | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/infra-setup/create-workspaces/azure/serverless |
| Provision Azure Databricks workspace using Terraform | https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/infra-setup/create-workspaces/azure/terraform |
| Migrate existing Auto Loader streams to file events | https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/migrating-to-file-events |
| Manage gateway-based MySQL ingestion pipelines | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/mysql-pipeline |
| Create integrated CDC pipelines for PostgreSQL | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/postgresql-integrated-pipeline |
| Deploy PostgreSQL ingestion pipelines with Lakeflow | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/postgresql-pipeline |
| Deploy Snyk Audit Logs ingestion pipelines | https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/snyk-audit-logs-pipeline |
| Install and migrate to Databricks OSS ODBC | https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc-oss/ |
| Automate Lakeflow Jobs management with CLI, SDK, and REST | https://learn.microsoft.com/en-us/azure/databricks/jobs/automate |
| Choose Lakewatch deployment and isolation models | https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/access-control/recommended-config |
| Clone Hive metastore pipelines to Unity Catalog | https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc |
| Convert Lakeflow pipelines to Declarative Automation Bundles | https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab |
| Develop and deploy Lakeflow pipelines from local IDE | https://learn.microsoft.com/en-us/azure/databricks/ldp/develop-locally |
| Run Lakeflow pipeline tests via Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing-cli |
| Orchestrate Lakeflow pipelines with jobs and ADF | https://learn.microsoft.com/en-us/azure/databricks/ldp/workflows |
| Run distributed two-tower recommender on AI Runtime | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-recommender-system-lightning |
| Deploy scheduled GPU workloads with bundles | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/monitor-deploy/productionizing-training-workloads |
| Set up GitHub Actions CI/CD for Feature Views | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/bundles-cicd |
| Deploy Foundation Model APIs with on-demand provisioned throughput | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/deploy-prov-throughput-foundation-model-apis |
| Implement CI/CD pipelines for Databricks ML | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/mlops/ci-cd-for-ml |
| Automate Databricks ML projects with MLOps Stacks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/mlops/mlops-stacks |
| Create foundation model serving endpoints | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-foundation-model-endpoints |
| Create custom model endpoints on Databricks Model Serving | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-manage-serving-endpoints |
| Deploy custom models on Databricks Model Serving | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models |
| Use express deployments for faster Model Serving rollout | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/express-deployments |
| Deploy Model Serving endpoints with Declarative Automation Bundles | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-bundles |
| Manage Model Serving endpoints with Databricks CLI | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-cli-bundles |
| Promote Databricks model versions to production endpoints | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-promote-endpoints |
| Deploy GPU endpoints with NVIDIA Triton on Databricks | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-triton |
| Start Ray clusters using Databricks Spark jobs | https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/start-ray |
| Use MLflow deployment jobs on Azure Databricks | https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job |
| Run mlflow.genai.evaluate() in CI pipelines | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-in-ci |
| Monitor production agents with MLflow scorers | https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/monitor-in-production |
| Deploy a production Lakebase project with Bundles | https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/dabs-typical-project |
| Use Databricks Git folders in CI/CD pipelines | https://learn.microsoft.com/en-us/azure/databricks/repos/ci-cd |
| Check Azure Databricks feature support by region | https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support |
| Understand Azure Databricks platform release windows | https://learn.microsoft.com/en-us/azure/databricks/resources/platform-release |
| Deploy Azure Databricks workspaces with VNet injection | https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject |
| Check Unity Gateway model availability by region | https://learn.microsoft.com/en-us/azure/databricks/unity-gateway/model-region-availability |
| Migrate legacy line charts to new Databricks chart types | https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-charts |
