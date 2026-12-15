---
name: azure-resiliency
description: Expert knowledge for Azure Resiliency development including limits & quotas, security, configuration, and deployment. Use when running AZ down drills, Recovery Orchestration Plans, backup/replication policies, RBAC, or IRM billing, and other Azure Resiliency related development tasks. Not for Azure Reliability (use azure-reliability), Azure Site Recovery (use azure-site-recovery), Azure Backup (use azure-backup), Azure Service Health (use azure-service-health).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-15"
  generator: "docs2skills/1.0.0"
---
# Azure Resiliency Skill

This skill provides expert guidance for Azure Resiliency. Covers limits & quotas, security, configuration, and deployment. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Limits & Quotas | L32-L36 | Details on how Infrastructure Resiliency Manager billing works, what usage charges apply, and how limits or quotas affect cost and resource consumption. |
| Security | L37-L44 | RBAC roles, identity and scope for recovery plans, and how to use and tune Azure Resiliency security levels to protect workloads and meet resiliency requirements. |
| Configuration | L45-L53 | Configuring backup/replication policies, managing vault lifecycle, and setting up/executing Recovery Orchestration Plans for app failover and reprotection. |
| Deployment | L54-L62 | Designing, running, and analyzing Availability Zone Down Drills, configuring zone failover with Recovery Orchestration Plans, and using the resiliency support matrix for workload coverage. |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Understand billing and usage charges for Infrastructure Resiliency Manager | https://learn.microsoft.com/en-us/azure/resiliency/infrastructure-resiliency-manager-pricing |

### Security
| Topic | URL |
|-------|-----|
| RBAC roles and limitations for resiliency goals and recommendations | https://learn.microsoft.com/en-us/azure/resiliency/goals-recommendations-support-matrix |
| Recovery Orchestration Plan scope, roles, and identity requirements | https://learn.microsoft.com/en-us/azure/resiliency/recovery-orchestration-plan-support-matrix |
| Use security levels in Resiliency for protection | https://learn.microsoft.com/en-us/azure/resiliency/security-levels-concept |
| Review and adjust Resiliency in Azure security levels | https://learn.microsoft.com/en-us/azure/resiliency/tutorial-review-security-posture |

### Configuration
| Topic | URL |
|-------|-----|
| Create backup and replication protection policies in Resiliency | https://learn.microsoft.com/en-us/azure/resiliency/backup-protection-policy |
| Manage backup and replication protection policies in Resiliency | https://learn.microsoft.com/en-us/azure/resiliency/manage-protection-policy |
| Manage lifecycle of Azure Backup and Site Recovery vaults | https://learn.microsoft.com/en-us/azure/resiliency/manage-vault |
| Configure Recovery Orchestration Plans for application failover | https://learn.microsoft.com/en-us/azure/resiliency/recovery-orchestration-plan-create-configure |
| Execute failover and reprotect operations in Recovery Orchestration Plan | https://learn.microsoft.com/en-us/azure/resiliency/recovery-orchestration-plan-execute |

### Deployment
| Topic | URL |
|-------|-----|
| Define and configure Zone Down Drills with Chaos Studio | https://learn.microsoft.com/en-us/azure/resiliency/availability-zone-down-drill-define |
| Run and analyze Zone Down Drill executions | https://learn.microsoft.com/en-us/azure/resiliency/availability-zone-down-drill-execute |
| Use Availability Zone Down Drills for resilience validation | https://learn.microsoft.com/en-us/azure/resiliency/availability-zone-down-drills-about |
| Availability Zone Down Drills regional support and limitations | https://learn.microsoft.com/en-us/azure/resiliency/availability-zone-down-drills-support-matrix |
| Configure Azure Recovery Orchestration Plan for zone failover | https://learn.microsoft.com/en-us/azure/resiliency/recovery-orchestration-plan-about |
| Use Resiliency support matrix for workload coverage | https://learn.microsoft.com/en-us/azure/resiliency/resiliency-support-matrix |