---
name: azure-reliability
description: Expert knowledge for Azure Reliability development including best practices, decision making, architecture & design patterns, and limits & quotas. Use when designing region-paired HA, zone-resilient networks/storage, Key Vault/HSM, ARM deployments, or Web PubSub apps, and other Azure Reliability related development tasks. Not for Azure Resiliency (use azure-resiliency), Azure Monitor (use azure-monitor), Azure Service Health (use azure-service-health), Azure Site Recovery (use azure-site-recovery).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-20"
  generator: "docs2skills/1.0.0"
---
# Azure Reliability Skill

This skill provides expert guidance for Azure Reliability. Covers best practices, decision making, architecture & design patterns, and limits & quotas. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Best Practices | L32-L72 | Patterns and guidance to design, configure, and harden Azure services for high availability, fault tolerance, and recovery across compute, data, networking, and monitoring workloads. |
| Decision Making | L73-L82 | Guidance on choosing Azure regions/services for resilience, using region pairs and multiregion features, and designing highly available Key Vault and Managed HSM deployments. |
| Architecture & Design Patterns | L83-L96 | Patterns and guidance for designing highly available, zone-resilient Azure architectures (network, storage, DNS, IoT, automation, migrations) and robust ARM deployment strategies. |
| Limits & Quotas | L97-L101 | Guidance on Azure Queue Storage message size limits and designing reliable, scalable Azure Web PubSub apps under service quotas and constraints |

### Best Practices
| Topic | URL |
|-------|-----|
| Design resilient solutions with Azure AI Bot Service | https://learn.microsoft.com/en-us/azure/reliability/reliability-ai-bot-service |
| Apply resiliency practices to Azure Kubernetes Service | https://learn.microsoft.com/en-us/azure/reliability/reliability-aks |
| Ensure Azure API Center remains reliable for API discovery | https://learn.microsoft.com/en-us/azure/reliability/reliability-api-center |
| Build resilient configurations with Azure App Configuration | https://learn.microsoft.com/en-us/azure/reliability/reliability-app-configuration |
| Improve reliability of Azure App Service Environment | https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service-environment |
| Build resilient Application Gateway for Containers | https://learn.microsoft.com/en-us/azure/reliability/reliability-application-gateway-containers |
| Architect highly available Azure Application Gateway v2 | https://learn.microsoft.com/en-us/azure/reliability/reliability-application-gateway-v2 |
| Design resilient backup strategies with Azure Backup | https://learn.microsoft.com/en-us/azure/reliability/reliability-backup |
| Design resilient Azure Batch workloads | https://learn.microsoft.com/en-us/azure/reliability/reliability-batch |
| Harden Azure Chaos Studio against outages | https://learn.microsoft.com/en-us/azure/reliability/reliability-chaos-studio |
| Increase resilience of Azure Container Registry deployments | https://learn.microsoft.com/en-us/azure/reliability/reliability-container-registry |
| Design resilient Azure Cosmos DB deployments | https://learn.microsoft.com/en-us/azure/reliability/reliability-cosmos-db |
| Design resilient Azure Data Explorer deployments | https://learn.microsoft.com/en-us/azure/reliability/reliability-data-explorer |
| Harden Azure Data Factory for outages | https://learn.microsoft.com/en-us/azure/reliability/reliability-data-factory |
| Design resilient Azure Database for MySQL deployments | https://learn.microsoft.com/en-us/azure/reliability/reliability-database-mysql |
| Implement resiliency for Azure Database for PostgreSQL | https://learn.microsoft.com/en-us/azure/reliability/reliability-database-postgresql |
| Implement resilient architectures in Azure Databricks | https://learn.microsoft.com/en-us/azure/reliability/reliability-databricks |
| Design resilient architectures for Azure DNS Private Resolver | https://learn.microsoft.com/en-us/azure/reliability/reliability-dns-private-resolver |
| Configure high availability for Azure DocumentDB | https://learn.microsoft.com/en-us/azure/reliability/reliability-documentdb |
| Implement resilient event routing with Azure Event Grid | https://learn.microsoft.com/en-us/azure/reliability/reliability-event-grid |
| Design resilient event ingestion with Azure Event Hubs | https://learn.microsoft.com/en-us/azure/reliability/reliability-event-hubs |
| Design reliable and resilient Azure Functions workloads | https://learn.microsoft.com/en-us/azure/reliability/reliability-functions |
| Design resilient deployments on Azure HorizonDB | https://learn.microsoft.com/en-us/azure/reliability/reliability-horizondb |
| Design resilient architectures with Azure Load Balancer | https://learn.microsoft.com/en-us/azure/reliability/reliability-load-balancer |
| Design resilient workflows with Azure Logic Apps | https://learn.microsoft.com/en-us/azure/reliability/reliability-logic-apps |
| Improve reliability of Azure Managed Grafana workspaces | https://learn.microsoft.com/en-us/azure/reliability/reliability-managed-grafana |
| Increase reliability of Azure Managed Redis caches | https://learn.microsoft.com/en-us/azure/reliability/reliability-managed-redis |
| Design resilient Azure Monitor health models | https://learn.microsoft.com/en-us/azure/reliability/reliability-monitor-health-models |
| Design resilient Azure Monitor Logs workspaces | https://learn.microsoft.com/en-us/azure/reliability/reliability-monitor-logs |
| Design resilient Azure Notification Hubs deployments | https://learn.microsoft.com/en-us/azure/reliability/reliability-notification-hubs |
| Harden Azure Private Link Service for high reliability | https://learn.microsoft.com/en-us/azure/reliability/reliability-private-link-service |
| Plan reliability and backups for Azure SQL Managed Instance | https://learn.microsoft.com/en-us/azure/reliability/reliability-sql-managed-instance |
| Increase reliability of Azure Stream Analytics jobs | https://learn.microsoft.com/en-us/azure/reliability/reliability-stream-analytics |
| Design resilient architectures with Azure Traffic Manager | https://learn.microsoft.com/en-us/azure/reliability/reliability-traffic-manager |
| Build highly available workloads on Azure Virtual Machines | https://learn.microsoft.com/en-us/azure/reliability/reliability-virtual-machines |
| Design resilient Azure VM Image Builder workflows | https://learn.microsoft.com/en-us/azure/reliability/reliability-vm-image-builder |
| Design resilient workloads on Azure VMware Solution | https://learn.microsoft.com/en-us/azure/reliability/reliability-vmware-solution |

### Decision Making
| Topic | URL |
|-------|-----|
| Choose Azure services by region type and category | https://learn.microsoft.com/en-us/azure/reliability/availability-service-by-category |
| Choose Azure regions by geography and availability zones | https://learn.microsoft.com/en-us/azure/reliability/regions-list |
| Choose Azure services with built-in multiregion support | https://learn.microsoft.com/en-us/azure/reliability/regions-multiregion-support |
| Use Azure region pairs for geo-redundancy and DR | https://learn.microsoft.com/en-us/azure/reliability/regions-paired |
| Design resilient deployments for Azure Key Vault | https://learn.microsoft.com/en-us/azure/reliability/reliability-key-vault |
| Plan resilient architecture for Key Vault Managed HSM | https://learn.microsoft.com/en-us/azure/reliability/reliability-managed-hsm |

### Architecture & Design Patterns
| Topic | URL |
|-------|-----|
| Design Azure workloads for zone resiliency | https://learn.microsoft.com/en-us/azure/reliability/availability-zones-enable-zone-resiliency |
| Architect resilient Azure Automation runbooks | https://learn.microsoft.com/en-us/azure/reliability/reliability-automation |
| Design highly available Azure Bastion connectivity | https://learn.microsoft.com/en-us/azure/reliability/reliability-bastion |
| Plan resilient Azure DNS private zone deployments | https://learn.microsoft.com/en-us/azure/reliability/reliability-dns-private |
| Architect resilient Azure Front Door configurations | https://learn.microsoft.com/en-us/azure/reliability/reliability-front-door |
| Design resilient architectures for Azure IoT Hub | https://learn.microsoft.com/en-us/azure/reliability/reliability-iot-hub |
| Implement resilient deployments with Azure Resource Manager | https://learn.microsoft.com/en-us/azure/reliability/reliability-resource-manager |
| Design resilient storage with Azure managed disks | https://learn.microsoft.com/en-us/azure/reliability/reliability-storage-disk |
| Build resilient migrations using Azure Storage Mover | https://learn.microsoft.com/en-us/azure/reliability/reliability-storage-mover |
| Design resilient data solutions with Azure Table Storage | https://learn.microsoft.com/en-us/azure/reliability/reliability-storage-table |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Understand Azure Queue Storage message size limits | https://learn.microsoft.com/en-us/azure/reliability/reliability-storage-queue |
| Plan reliability and scale for Azure Web PubSub | https://learn.microsoft.com/en-us/azure/reliability/reliability-web-pubsub |