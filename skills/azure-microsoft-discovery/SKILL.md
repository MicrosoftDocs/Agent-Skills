---
name: azure-microsoft-discovery
description: Expert knowledge for Azure Microsoft Discovery development including troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. Use when configuring Discovery workspaces, shared sessions, supercomputers, REST/SDK job runs, or observability logs, and other Azure Microsoft Discovery related development tasks. Not for Azure Portal (use azure-portal), Azure Resource Graph (use azure-resource-graph), Azure Monitor (use azure-monitor), Azure Cost Management (use azure-cost-management).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-20"
  generator: "docs2skills/1.0.0"
---
# Azure Microsoft Discovery Skill

This skill provides expert guidance for Azure Microsoft Discovery. Covers troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Troubleshooting | L37-L46 | Diagnosing and fixing Discovery Engine task, deployment, onboarding, and activity log issues, including known problems, error codes/messages, and correlation ID-based troubleshooting. |
| Best Practices | L47-L54 | Safe and effective Discovery usage: project/session setup, responsible AI guidelines, and NSG/UDR network planning for supercomputer access. |
| Decision Making | L55-L66 | Guidance on Discovery architecture, deployment paths, agent/model types, regions, networking, BCDR, and billing to choose the right setup and costs for your scenario. |
| Architecture & Design Patterns | L67-L72 | Designing and implementing shared session patterns in Discovery Engine, including trust models, basic vs advanced session sharing, and how to structure multi-user or multi-app Discovery sessions |
| Limits & Quotas | L73-L80 | Discovery limits on files, jobs, naming, and required Azure quotas/reservations, including size/count caps, onboarding bounds, and resource naming rules. |
| Security | L81-L101 | Security, encryption, identities, RBAC, networking, audit logging, and threat mapping for Discovery projects, workspaces, and supercomputers, including keys, private endpoints, and provenance. |
| Configuration | L102-L127 | Configuring Discovery tools, workspaces, networking, storage, bookshelves, supercomputers, data handling, and observability/logging (Log Analytics, activity logs, onboarding reports). |
| Integrations & Coding Patterns | L128-L137 | Using REST APIs and SDKs (.NET, Java, JavaScript) to provision Discovery supercomputers, run/monitor jobs, and implement tool action scripts and I/O integration. |
| Deployment | L138-L147 | Guides for preparing Azure environments and deploying Discovery: AKS upgrades, multi-region setups, hardened networks, core platform onboarding, tool registration, and readiness validation. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Troubleshoot task execution issues in Discovery Engine | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-debug-task-execution |
| Find Activity Log correlation IDs for Discovery operations | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-get-correlation-id |
| Resolve known issues in Microsoft Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/known-issues |
| Resolve Microsoft Discovery onboarding tool failures | https://learn.microsoft.com/en-us/azure/microsoft-discovery/troubleshoot-deployment-tool |
| Troubleshoot common Microsoft Discovery deployment issues | https://learn.microsoft.com/en-us/azure/microsoft-discovery/troubleshoot-microsoft-discovery |
| Resolve Microsoft Discovery error codes and messages | https://learn.microsoft.com/en-us/azure/microsoft-discovery/troubleshooting-error-code |

### Best Practices
| Topic | URL |
|-------|-----|
| Use Microsoft Discovery safely and effectively | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-platform-card |
| Apply project and shared session best practices in Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-projects-investigations |
| Apply responsible AI practices in Microsoft Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-responsible-ai |
| Plan NSG rules for Discovery supercomputers with UDR | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-plan-supercomputer-network-security-groups |

### Decision Making
| Topic | URL |
|-------|-----|
| Make architecture and deployment decisions for Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-deployment-decisions |
| Plan Microsoft Discovery deployment paths and prerequisites | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-deployment-planning |
| Choose appropriate agent types in Microsoft Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-discovery-agent-types |
| Understand Microsoft Discovery billing and charges | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-discovery-billing |
| Plan BCDR strategy for Microsoft Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-discovery-business-continuity-disaster-recovery |
| Choose model deployment types and regions for Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-model-deployment-data-residency |
| Plan networking and routing for Discovery onboarding | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-plan-deployment-network |
| Select optimal models for Microsoft Discovery agents | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-select-models-for-agents |

### Architecture & Design Patterns
| Topic | URL |
|-------|-----|
| Use advanced shared session patterns with Discovery Engine | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-advanced-investigation-patterns |
| Apply trust and basic shared session patterns in Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-trust-basic-investigation-patterns |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Understand Discovery file handling and limitations | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-files-storage-assets |
| Plan Azure quotas and reservations for Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-quota-reservation |
| Reference Discovery job limits and onboarding bounds | https://learn.microsoft.com/en-us/azure/microsoft-discovery/reference-limits-quotas |
| Apply Discovery resource naming rules and limits | https://learn.microsoft.com/en-us/azure/microsoft-discovery/reference-resource-naming |

### Security
| Topic | URL |
|-------|-----|
| Understand Microsoft Discovery code of conduct and acceptable use | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-code-of-conduct |
| Manage data encryption at rest in Microsoft Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-data-encryption-at-rest |
| Map Microsoft Discovery data flows to threats | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-data-flows-threat-model |
| Understand managed identity usage in Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-managed-identities |
| Understand Discovery network security and perimeters | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-network-security |
| Use project-level RBAC isolation in Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-project-rbac |
| Configure provenance and watermarking in Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-provenance-and-watermarking |
| Configure RBAC role assignments for Microsoft Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-role-assignments |
| Assign Discovery persona roles via PowerShell script | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-assign-persona-roles |
| Create and attach UAMIs for Discovery resources | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-configure-managed-identity |
| Configure private endpoints and DNS for Discovery workspaces | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-configure-network-security |
| Configure project-level access and least privilege | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-configure-project-rbac |
| Configure secure project storage for Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-configure-project-storage |
| Configure secure networking for Discovery supercomputers | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-configure-supercomputer-network-security |
| Enable audit logging for Microsoft Discovery resources | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-enable-audit-logging |
| Configure customer-managed encryption keys in Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/howto-data-encryption-at-rest |
| Assign Microsoft Discovery onboarding permissions by stage | https://learn.microsoft.com/en-us/azure/microsoft-discovery/reference-deployment-permissions |

### Configuration
| Topic | URL |
|-------|-----|
| Configure and connect tools in Microsoft Discovery app | https://learn.microsoft.com/en-us/azure/microsoft-discovery/app/how-to-create-tools |
| Configure bookshelves and document indexing in Discovery app | https://learn.microsoft.com/en-us/azure/microsoft-discovery/app/how-to-index-documents |
| Configure observability for Microsoft Discovery resources | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-observability |
| Access Discovery application logs in managed workspaces | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-access-resource-logs |
| Configure Azure Container Registry for Discovery tools | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-configure-container-registry |
| Create and manage Microsoft Discovery onboarding config.json | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-create-deployment-configuration |
| Author Discovery tool definition YAML configuration | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-create-tool-definition |
| Configure data handling for tools and agents in Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-data-handling-with-tools-agents |
| Delete Microsoft Discovery resources safely | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-delete-discovery-resources |
| Create and index Discovery Bookshelf knowledge bases | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-index-bookshelf-knowledgebase |
| Manage Discovery storage containers and assets | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-manage-storage-containers |
| Create and manage Discovery supercomputers and node pools | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-manage-supercomputers |
| Manage Discovery workspaces and networking configuration | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-manage-workspaces |
| Preview Microsoft Discovery onboarding stages with DryRun | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-preview-deployment-changes |
| Query bookshelf indexing logs in Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-query-bookshelf-indexing-logs |
| Query bookshelf knowledgebase query logs in Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-query-bookshelf-logs |
| Query CogLoop orchestration logs in Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-query-cognitive-loop-logs |
| Analyze supercomputer logs for Microsoft Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-query-supercomputer-logs |
| Query Discovery workspace logs with Log Analytics | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-query-workspace-logs |
| Register Discovery and dependent Azure resource providers | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-register-resource-providers |
| View Azure activity logs for Discovery control plane | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-view-activity-logs |
| Understand Microsoft Discovery onboarding reports and artifacts | https://learn.microsoft.com/en-us/azure/microsoft-discovery/reference-deployment-reports |

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Provision Discovery supercomputers via REST APIs | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-manage-supercomputers-rest-api |
| Run and monitor Discovery jobs using REST APIs | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-run-jobs-supercomputer-rest-api |
| Implement Discovery tool action scripts and I/O | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-write-tool-action-scripts |
| Use .NET SDK packages for Microsoft Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/reference-dotnet-sdks |
| Use Java SDK artifacts for Microsoft Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/reference-java-sdks |
| Use JavaScript SDK packages for Microsoft Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/reference-javascript-sdks |

### Deployment
| Topic | URL |
|-------|-----|
| Understand AKS upgrade behavior for Discovery Supercomputer | https://learn.microsoft.com/en-us/azure/microsoft-discovery/concept-supercomputer-aks-upgrades |
| Deploy Microsoft Discovery across Azure regions | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-deploy-across-regions |
| Deploy a fully network-hardened Discovery stack | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-deploy-network-hardened-stack |
| Deploy core Microsoft Discovery platform with onboarding tool | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-deploy-platform |
| Deploy and register tools as Discovery resources | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-deploy-tool-to-discovery |
| Prepare Azure landing zone for Microsoft Discovery | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-prepare-landing-zone |
| Validate Microsoft Discovery deployment readiness with Stage 3 | https://learn.microsoft.com/en-us/azure/microsoft-discovery/how-to-validate-deployment-readiness |