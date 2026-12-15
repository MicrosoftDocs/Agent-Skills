---
name: azure-data-share
description: Expert knowledge for Azure Data Share development including troubleshooting, best practices, decision making, security, configuration, integrations & coding patterns, and deployment. Use when sharing SQL/Synapse or Blob/Data Lake datasets, managing recipients, monitoring shares, or automating via PowerShell, and other Azure Data Share related development tasks. Not for Azure Data Box (use azure-data-box-family), Azure Data Explorer (use azure-data-explorer), Azure Data Factory (use azure-data-factory), Azure Open Datasets (use azure-open-datasets).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-15"
  generator: "docs2skills/1.0.0"
---
# Azure Data Share Skill

This skill provides expert guidance for Azure Data Share. Covers troubleshooting, best practices, decision making, security, configuration, integrations & coding patterns, and deployment. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Troubleshooting | L35-L39 | Diagnosing and resolving common Azure Data Share issues, including invite, snapshot, and data movement errors, permission problems, and troubleshooting failed shares. |
| Best Practices | L40-L44 | Guidance on designing and implementing disaster recovery, failover, and resilience strategies specifically for Azure Data Share workloads. |
| Decision Making | L45-L50 | Guidance on estimating snapshot sharing costs and planning migration/alternatives as Azure Data Share approaches retirement. |
| Security | L51-L56 | Configuring Data Share access control (roles, permissions) and managing recipients (adding, updating, removing, and controlling who can receive shared data). |
| Configuration | L57-L65 | Configuring Azure Data Share: dataset mappings, sharing from SQL/Synapse and Blob/Data Lake, plus setting up monitoring, metrics, and logs with Azure Monitor. |
| Integrations & Coding Patterns | L66-L70 | Managing Azure Data Share via PowerShell: creating shares, invitations, datasets, snapshots, automation scripts, and access control through command-line operations. |
| Deployment | L71-L76 | ARM/Bicep templates for deploying Azure Data Share accounts and moving them between regions, including resource definitions and deployment steps. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Diagnose and fix common Azure Data Share errors | https://learn.microsoft.com/en-us/azure/data-share/data-share-troubleshoot |

### Best Practices
| Topic | URL |
|-------|-----|
| Implement disaster recovery for Azure Data Share workloads | https://learn.microsoft.com/en-us/azure/data-share/disaster-recovery |

### Decision Making
| Topic | URL |
|-------|-----|
| Estimate Azure Data Share snapshot pricing | https://learn.microsoft.com/en-us/azure/data-share/concepts-pricing |
| Plan transition from Azure Data Share before retirement | https://learn.microsoft.com/en-us/azure/data-share/retirement |

### Security
| Topic | URL |
|-------|-----|
| Configure roles and permissions for Azure Data Share | https://learn.microsoft.com/en-us/azure/data-share/concepts-roles-permissions |
| Add and manage recipients in Azure Data Share | https://learn.microsoft.com/en-us/azure/data-share/how-to-add-recipients |

### Configuration
| Topic | URL |
|-------|-----|
| Configure dataset mappings for received Data Shares | https://learn.microsoft.com/en-us/azure/data-share/how-to-configure-mapping |
| Configure sharing from Azure SQL and Synapse via Data Share | https://learn.microsoft.com/en-us/azure/data-share/how-to-share-from-sql |
| Configure sharing from Blob and Data Lake via Data Share | https://learn.microsoft.com/en-us/azure/data-share/how-to-share-from-storage |
| Configure monitoring for Azure Data Share with Azure Monitor | https://learn.microsoft.com/en-us/azure/data-share/monitor-data-share |
| Reference metrics and logs for Azure Data Share monitoring | https://learn.microsoft.com/en-us/azure/data-share/monitor-data-share-reference |

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Use Azure PowerShell scripts to manage Data Share | https://learn.microsoft.com/en-us/azure/data-share/samples-powershell |

### Deployment
| Topic | URL |
|-------|-----|
| Move Azure Data Share accounts to another region via ARM | https://learn.microsoft.com/en-us/azure/data-share/move-to-new-region |
| Deploy Azure Data Share using ARM templates | https://learn.microsoft.com/en-us/azure/data-share/share-your-data-arm |
| Deploy Azure Data Share via Bicep templates | https://learn.microsoft.com/en-us/azure/data-share/share-your-data-bicep |