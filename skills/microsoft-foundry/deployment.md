# Microsoft Foundry — Deployment

> This is a reference file for the main [SKILL.md](SKILL.md). This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

### Deployment
| Topic | URL |
|-------|-----|
| Use Azure Developer CLI for Foundry agent deployment | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/cli-agent-development |
| Deploy GPT Live voice agents with Azure Developer CLI | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-gpt-live-agent |
| Deploy containerized agents to Foundry using SDKs and REST | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-agent |
| Deploy hosted agents from source code in Foundry | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-agent-code |
| Use private Azure Container Registry for Foundry agent images | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-agent-private-azure-container-registry |
| Promote Foundry hosted agents across dev, test, and prod | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-agent-production |
| Deploy Foundry hosted agents using Terraform and AzAPI | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-agent-terraform |
| Deploy hosted voice agents in Foundry with azd | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-voice-agent-cli |
| Deploy crash-resilient long-running Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-resilient-agent |
| Set up azd-based CI/CD pipelines for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/set-up-ci-cd-cli |
| Deploy private networking for Foundry Agent Service | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/virtual-networks |
| Publish and share Foundry voice-based agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/voice-agent-channels-publish |
| Set up GitHub Actions CI/CD for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/set-up-cicd-hosted-agent |
| Set up GitHub Actions CI/CD for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/set-up-cicd-prompt-agent |
| Migrate Foundry custom agents to external agents | https://learn.microsoft.com/en-us/azure/foundry/control-plane/migrate-custom-to-external-agent |
| Manage and migrate custom agents in Foundry | https://learn.microsoft.com/en-us/azure/foundry/control-plane/register-custom-agent |
| Deploy fine-tuned models with Foundry compute | https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/deploy-fine-tuned-models |
| Select partner Foundry models by region and type | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-from-partners |
| Plan Foundry Azure-sold model deployments by region | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability |
| Deploy Foundry model endpoints with CLI and Bicep | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/create-model-deployments |
| Recover Foundry Agent Service resource and data loss | https://learn.microsoft.com/en-us/azure/foundry/how-to/agent-service-operator-disaster-recovery |
| Recover Foundry Agent Service from platform outages | https://learn.microsoft.com/en-us/azure/foundry/how-to/agent-service-platform-disaster-recovery |
| Deploy Microsoft Foundry resources using Bicep templates | https://learn.microsoft.com/en-us/azure/foundry/how-to/create-resource-template |
| Provision Microsoft Foundry resources using Terraform | https://learn.microsoft.com/en-us/azure/foundry/how-to/create-resource-terraform |
| Deploy and operate open-source models on Foundry managed compute | https://learn.microsoft.com/en-us/azure/foundry/how-to/deploy-models-managed |
| Host LangGraph agents as Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/langchain-hosted-agents |
| Run AI Red Teaming Agent scans in cloud | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/run-ai-red-teaming-cloud |
| Build and deploy hosted agents with VS Code Toolkit | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/vs-code-agents-workflow-pro-code |
| Run Foundry agent evaluations in Azure DevOps | https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluation-azure-devops |
| Run Foundry agent evaluations via GitHub Actions | https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluation-github-action |
| Import and deploy custom Fireworks models in Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/fireworks/import-custom-models |
| Gate Foundry agent builds with azd eval CLI | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/azure-developer-cli-evaluation |
| Plan migrations using Foundry model retirement dates | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule |
| Check supported models, regions, and versions for router | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router-models |
