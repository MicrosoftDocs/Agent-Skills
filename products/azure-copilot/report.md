---
generated_at: '2026-12-15'
category_descriptions:
  decision-making: 'Using Copilot to compare options and make cost‑efficient Azure
    decisions: VM sizing, workload templates, Marketplace offers, storage estate insights,
    and Load Balancer SKU selection.'
  integrations: 'Using Azure Copilot to generate and refine infra-as-code and automation:
    APIM policies, Azure CLI/PowerShell scripts, Kubernetes YAML for AKS, and Terraform/Bicep
    templates.'
  configuration: Setting up Cosmos DB as storage for Azure Copilot conversations,
    including configuration steps, required settings, and best practices for data
    persistence.
  architecture-patterns: Using Copilot to design, validate, and troubleshoot Azure
    network architectures, including connectivity, routing, security, and performance
    issues across VNets and hybrid setups.
  security: Using Copilot for secure storage modernization, managing access via Entra
    roles, querying Defender EASM attack surface data, and understanding responsible
    AI and data handling in Azure Copilot
  troubleshooting: Using Copilot to diagnose and resolve Azure App Service/Functions
    issues and analyze Azure VM disk performance problems, including slow I/O and
    bottlenecks.
skill_description: Expert knowledge for Azure Copilot development including troubleshooting,
  decision making, architecture & design patterns, security, configuration, and integrations
  & coding patterns. Use when sizing VMs, generating Bicep/Terraform, configuring
  Cosmos DB chat storage, or designing Azure networks, and other Azure Copilot related
  development tasks. Not for Azure Portal (use azure-portal), Azure Machine Learning
  (use azure-machine-learning), Azure DevOps (use azure-devops), Microsoft Foundry
  (use microsoft-foundry).
use_when: Use when sizing VMs, generating Bicep/Terraform, configuring Cosmos DB chat
  storage, or designing Azure networks, and other Azure Copilot related development
  tasks.
confusable_not_for: Not for Azure Portal (use azure-portal), Azure Machine Learning
  (use azure-machine-learning), Azure DevOps (use azure-devops), Microsoft Foundry
  (use microsoft-foundry).
---
# Azure Copilot Crawl Report

## Summary

- **Total Pages**: 37
- **Fetched**: 37
- **Fetch Failed**: 0
- **Classified**: 16
- **Unclassified**: 21

### Incremental Update
- **New Pages**: 1
- **Updated Pages**: 5
- **Unchanged**: 31
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-copilot/azure-copilot.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 1 | 2.7% |
| configuration | 1 | 2.7% |
| decision-making | 5 | 13.5% |
| integrations | 3 | 8.1% |
| security | 4 | 10.8% |
| troubleshooting | 2 | 5.4% |
| *(Unclassified)* | 21 | 56.8% |

## Changes

### New Pages

- [Use the agentic chat experience](https://learn.microsoft.com/en-us/azure/copilot/use-agentic-chat)

### Updated Pages

- [Overview](https://learn.microsoft.com/en-us/azure/copilot/agents)
  - Updated: 2026-08-10T21:58:00.000Z → 2026-11-17T19:56:00.000Z
- [Deployment](https://learn.microsoft.com/en-us/azure/copilot/deployment-agent)
  - Updated: 2026-10-15T22:12:00.000Z → 2026-11-01T08:00:00.000Z
- [Migration](https://learn.microsoft.com/en-us/azure/copilot/migration-agent)
  - Updated: 2026-08-10T21:58:00.000Z → 2026-11-17T19:56:00.000Z
- [Resiliency](https://learn.microsoft.com/en-us/azure/copilot/resiliency-agent)
  - Updated: 2026-11-03T23:09:00.000Z → 2026-11-11T08:00:00.000Z
- [Work with AKS clusters](https://learn.microsoft.com/en-us/azure/copilot/work-aks-clusters)
  - Updated: 2025-11-18T16:11:00.000Z → 2026-11-26T08:00:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Troubleshoot deployed apps](https://learn.microsoft.com/en-us/azure/copilot/troubleshoot-app-service) | troubleshooting | 0.80 | Focuses on diagnosing issues like high CPU and networking for App Service/Functions, mapping problems to appropriate diagnostic tools and solutions. |
| [Troubleshoot disk performance](https://learn.microsoft.com/en-us/azure/copilot/troubleshoot-disk-performance) | troubleshooting | 0.80 | Explicitly about troubleshooting disk performance; likely maps symptoms (slow disks) to causes and solutions, referencing VM/disk performance characteristics. |
| [Generate Terraform and Bicep configurations](https://learn.microsoft.com/en-us/azure/copilot/generate-terraform-bicep) | integrations | 0.75 | Describes generating Terraform/Bicep using AzureRM provider and dependent resources; this is a concrete integration pattern with IaC tools. |
| [Work with Azure Load Balancer](https://learn.microsoft.com/en-us/azure/copilot/work-load-balancer) | decision-making | 0.75 | Helps choose the right load balancer type and upgrade from Basic to Standard; directly supports SKU selection and migration decisions. |
| [Author API Management policies](https://learn.microsoft.com/en-us/azure/copilot/author-api-management-policies) | integrations | 0.70 | Shows how to generate APIM policies from requirements; involves product-specific policy syntax and configuration patterns. |
| [Deploy and manage VMs](https://learn.microsoft.com/en-us/azure/copilot/deploy-vms-effectively) | decision-making | 0.70 | Focuses on selecting right VM sizes and cost-saving options; likely includes product-specific recommendations and trade-offs for VM deployment decisions. |
| [Discover Azure Marketplace solutions](https://learn.microsoft.com/en-us/azure/copilot/discover-marketplace) | decision-making | 0.70 | Guides users to select Marketplace offers based on described needs; supports technology selection decisions using product-specific search behavior. |
| [Generate Kubernetes YAML files](https://learn.microsoft.com/en-us/azure/copilot/generate-kubernetes-yaml) | integrations | 0.70 | Covers generating and editing Kubernetes YAML for AKS with best practices; represents a concrete coding/config pattern for AKS integration. |
| [Manage access](https://learn.microsoft.com/en-us/azure/copilot/manage-access) | security | 0.70 | Describes how Global Administrators manage access, including default availability behavior and role-based control for users and groups; this is product-specific security and access configuration guidance. |
| [Manage and migrate storage accounts](https://learn.microsoft.com/en-us/azure/copilot/improve-storage-accounts) | security | 0.70 | Focuses on hardening security posture, data resiliency, and migration solutions for storage accounts; includes product-specific security and migration guidance. |
| [Manage conversation storage](https://learn.microsoft.com/en-us/azure/copilot/bring-your-own-storage) | configuration | 0.70 | Explains the 'bring your own storage' option for conversation history, including selecting and managing a Cosmos DB instance; this is product-specific configuration of storage behavior and audit trails. |
| [Query attack surface](https://learn.microsoft.com/en-us/azure/copilot/query-attack-surface) | security | 0.70 | Security-focused integration with Defender EASM and SCUs; includes product-specific security compute unit requirements and usage context. |
| [Responsible AI FAQ](https://learn.microsoft.com/en-us/azure/copilot/responsible-ai-faq) | security | 0.70 | Responsible AI FAQ for a specific product typically includes product-specific data handling, retention, and access details that map to security/compliance configuration. |
| [Analyze costs](https://learn.microsoft.com/en-us/azure/copilot/analyze-cost-management) | decision-making | 0.65 | Uses Cost Management and mentions simulations for token-based models; likely includes product-specific cost estimation behavior and guidance for cost decisions, fitting decision-making. |
| [Discover workloads](https://learn.microsoft.com/en-us/azure/copilot/deploy-workload-templates) | decision-making | 0.65 | Helps select appropriate workload templates based on best practices; supports deployment choice and trade-off decisions. |
| [Design, troubleshoot, and secure networks](https://learn.microsoft.com/en-us/azure/copilot/copilot-networking) | architecture-patterns | 0.60 | Covers design, migration, monitoring, optimization, and troubleshooting of Azure networking; likely includes product-specific networking patterns and guidance. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Get monitoring information](https://learn.microsoft.com/en-us/azure/copilot/get-monitoring-information) | 0.30 | Describes getting metrics/logs info; appears scenario-based without detailed configuration or numeric constraints. |
| [Visualize network topology](https://learn.microsoft.com/en-us/azure/copilot/visualize-network-topology) | 0.30 | Explains how Copilot visualizes network topology; primarily scenario guidance without detailed configuration or numeric constraints. |
| [Work smarter with Azure Local](https://learn.microsoft.com/en-us/azure/copilot/work-smarter-edge) | 0.30 | Hybrid/edge scenarios overview; no explicit expert-level configuration or limits indicated. |
| [Get resource information](https://learn.microsoft.com/en-us/azure/copilot/get-information-resource-graph) | 0.25 | Describes scenarios where Copilot helps with Azure Resource Graph; appears scenario-focused without detailed config tables or limits. |
| [Understand service health](https://learn.microsoft.com/en-us/azure/copilot/understand-service-health) | 0.25 | Service health usage scenarios; no indication of specific configuration parameters, limits, or troubleshooting mappings. |
| [Execute commands](https://learn.microsoft.com/en-us/azure/copilot/execute-commands) | 0.20 | Scenario/overview page describing how Azure Copilot can execute commands via natural language; no detailed limits, configuration tables, error codes, or product-specific parameters. |
| [Generate Azure CLI scripts](https://learn.microsoft.com/en-us/azure/copilot/generate-cli-scripts) | 0.20 | High-level description of using Azure Copilot to generate Azure CLI scripts with sample prompts; lacks numeric limits, configuration matrices, or detailed troubleshooting or security content. |
| [Generate PowerShell scripts](https://learn.microsoft.com/en-us/azure/copilot/generate-powershell-scripts) | 0.20 | Similar to the CLI page but for PowerShell; focuses on scenarios and sample prompts without expert-level configuration details, limits, or diagnostic guidance. |
| [Optimization](https://learn.microsoft.com/en-us/azure/copilot/optimization-agent) | 0.20 | Optimization Agent description is high-level (cost, carbon, performance recommendations) without specific quotas, configuration values, or detailed best-practice parameters. |
| [Troubleshooting](https://learn.microsoft.com/en-us/azure/copilot/troubleshooting-agent) | 0.20 | Page describes what the Azure Copilot Troubleshooting Agent does at a high level (diagnosing issues, root cause analysis, one-click fixes) but the provided summary does not include specific error codes, diagnostic commands, or symptom→cause→solution mappings. It reads as an overview/description of the tool rather than a detailed troubleshooting guide with expert-only technical content. |
| [Use the agentic chat experience](https://learn.microsoft.com/en-us/azure/copilot/use-agentic-chat) | 0.20 | Explains how to start and use agentic chat in Azure Copilot, with mention of scenarios, limitations, and troubleshooting at a high level; summary does not show specific limits, error codes, or configuration tables. |
| [Work with AKS clusters](https://learn.microsoft.com/en-us/azure/copilot/work-aks-clusters) | 0.20 | Describes how Azure Copilot helps with AKS cluster management and configurations, but only at a conceptual level with sample tasks/prompts; no detailed product-specific settings, limits, or troubleshooting mappings in the summary. |
| [Write effective prompts](https://learn.microsoft.com/en-us/azure/copilot/write-effective-prompts) | 0.15 | Prompt engineering guidance is conceptual and broadly known; not specific to Azure Copilot configuration or limits. |
| [Capabilities](https://learn.microsoft.com/en-us/azure/copilot/capabilities) | 0.10 | Capabilities page is a general feature overview and entry point; no detailed limits, configuration parameters, or decision matrices are indicated. |
| [Deployment](https://learn.microsoft.com/en-us/azure/copilot/deployment-agent) | 0.10 | Describes what the Azure Copilot Deployment Agent does conceptually and how it helps; lacks concrete configuration parameters, limits, error codes, or decision matrices. |
| [Discover storage insights](https://learn.microsoft.com/en-us/azure/copilot/discover-storage-estate-insights) | 0.10 | Page appears to be a conceptual/marketing-style overview of Azure Storage Discovery with Copilot, describing visibility, cost optimization, and security posture at a high level. The summary does not indicate presence of numeric limits, configuration parameter tables, error codes, or detailed decision matrices. It focuses on what the service does, not specific expert configuration, limits, or troubleshooting details. |
| [Example prompts](https://learn.microsoft.com/en-us/azure/copilot/example-prompts) | 0.10 | Example prompts are usage samples, not product-specific configuration, limits, or troubleshooting knowledge. |
| [Migration](https://learn.microsoft.com/en-us/azure/copilot/migration-agent) | 0.10 | Conceptual description of Azure Catalyst (Migration) Agent capabilities (planning, assessments, landing zones); no detailed quotas, config tables, or troubleshooting mappings. |
| [Overview](https://learn.microsoft.com/en-us/azure/copilot/agents) | 0.10 | High-level overview of Azure Copilot agents and their purpose; no product-specific limits, configuration tables, error codes, or detailed patterns. |
| [Overview](https://learn.microsoft.com/en-us/azure/copilot/overview) | 0.10 | High-level overview of Azure Copilot capabilities and positioning without numeric limits, configuration tables, or product-specific error/role details. |
| [Resiliency](https://learn.microsoft.com/en-us/azure/copilot/resiliency-agent) | 0.10 | Overview of Azure Copilot Resiliency Agent and its role in assessing resiliency; does not include specific thresholds, configuration values, or error-resolution details. |
