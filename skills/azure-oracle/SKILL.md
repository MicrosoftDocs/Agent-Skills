---
name: azure-oracle
description: Expert knowledge for Azure Oracle development including troubleshooting, best practices, limits & quotas, security, configuration, and integrations & coding patterns. Use when configuring Oracle workload views, TDE with Key Vault, DB@Azure drift checks, or Exadata logs to Azure Monitor/Sentinel, and other Azure Oracle related development tasks. Not for Azure SQL Database (use azure-sql-database), Azure SQL Managed Instance (use azure-sql-managed-instance), SQL Server on Azure Virtual Machines (use azure-sql-virtual-machines), SAP HANA on Azure Large Instances (use azure-sap).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-15"
  generator: "docs2skills/1.0.0"
---
# Azure Oracle Skill

This skill provides expert guidance for Azure Oracle. Covers troubleshooting, best practices, limits & quotas, security, configuration, and integrations & coding patterns. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Troubleshooting | L34-L41 | Diagnosing and fixing Oracle Database@Azure issues: VM impact analysis, config drift via Run Oracle Agent, common DB@Azure errors, and proximity placement group troubleshooting. |
| Best Practices | L42-L47 | Validating and managing configuration checks for Oracle workloads on Azure, including how to apply, review, and maintain best-practice compliance for Oracle deployments. |
| Limits & Quotas | L48-L52 | FAQs and constraints for Azure Workload Center for Oracle, including supported scenarios, limitations, quotas, and configuration boundaries for Oracle on Azure. |
| Security | L53-L58 | Setting up security for Oracle on Azure: required permissions/prereqs for enrollment and configuring Oracle TDE encryption keys with Azure Key Vault. |
| Configuration | L59-L67 | Configuring Oracle workload views in Azure: advisor recommendations, deviation alerts, health signals/thresholds, resource-to-component mapping, and observability setup. |
| Integrations & Coding Patterns | L68-L71 | Configuring Oracle Exadata log export to Azure Monitor and Microsoft Sentinel, including pipelines, data formats, and setup for monitoring and security analytics. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Perform impact analysis on Oracle workloads after Azure VM issues | https://learn.microsoft.com/en-us/azure/oracle/impact-analysis |
| Investigate configuration deviations using Run Oracle Agent | https://learn.microsoft.com/en-us/azure/oracle/investigate-configuration-deviations |
| Resolve common Oracle Database@Azure known issues | https://learn.microsoft.com/en-us/azure/oracle/oracle-db/oracle-database-known-issues |
| Use proximity placement groups with Oracle AI Database@Azure | https://learn.microsoft.com/en-us/azure/oracle/oracle-db/proximity-placement-groups-with-oracle |

### Best Practices
| Topic | URL |
|-------|-----|
| Apply configuration validation checks for Oracle workloads | https://learn.microsoft.com/en-us/azure/oracle/configuration-validation |
| Review and manage configuration checks for Oracle workloads | https://learn.microsoft.com/en-us/azure/oracle/review-configuration-findings |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Review Azure Workload Center for Oracle FAQs and constraints | https://learn.microsoft.com/en-us/azure/oracle/faq |

### Security
| Topic | URL |
|-------|-----|
| Set permissions and prerequisites for Oracle workload enrollment | https://learn.microsoft.com/en-us/azure/oracle/get-started-prerequisites-permissions |
| Configure Oracle TDE keys with Azure Key Vault | https://learn.microsoft.com/en-us/azure/oracle/oracle-db/manage-oracle-transparent-data-encryption-azure-key-vault |

### Configuration
| Topic | URL |
|-------|-----|
| View Azure Advisor recommendations in Oracle workload view | https://learn.microsoft.com/en-us/azure/oracle/advisor-recommendations |
| Configure deviation notifications for Oracle workloads | https://learn.microsoft.com/en-us/azure/oracle/configuration-deviation-notifications |
| Customize workload health signals and thresholds for Oracle | https://learn.microsoft.com/en-us/azure/oracle/manage-workload-health |
| Map supported Azure resources to Oracle workload components | https://learn.microsoft.com/en-us/azure/oracle/supported-resources |
| Configure workload health observability for Oracle on Azure | https://learn.microsoft.com/en-us/azure/oracle/workload-health-observability |

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Integrate Oracle Exadata logs with Azure Monitor and Sentinel | https://learn.microsoft.com/en-us/azure/oracle/oracle-db/oracle-exadata-database-dedicated-infrastructure-logs |