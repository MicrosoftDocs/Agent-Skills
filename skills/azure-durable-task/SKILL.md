---
name: azure-durable-task
description: Expert knowledge for Azure Durable Task development including troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, configuration, integrations & coding patterns, and deployment. Use when building Durable orchestrations with fan-out/fan-in, eternal workflows, external events, human approvals, or instance APIs, and other Azure Durable Task related development tasks. Not for Azure Functions (use azure-functions), Azure Logic Apps (use azure-logic-apps), Azure App Service (use azure-app-service).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-15"
  generator: "docs2skills/1.0.0"
---
# Azure Durable Task Skill

This skill provides expert guidance for Azure Durable Task. Covers troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, configuration, integrations & coding patterns, and deployment. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Troubleshooting | L36-L40 | Diagnosing workflow performance and reliability issues using Durable Task Scheduler metrics, including identifying bottlenecks, stuck orchestrations, and misconfigured workers. |
| Best Practices | L41-L47 | Guidance on orchestrator coding rules, robust error handling and retry patterns, and designing singleton orchestrators for Durable Functions/Durable Task. |
| Decision Making | L48-L53 | Guidance on choosing Durable Functions vs Durable Task SDK hosting models and selecting/configuring appropriate storage providers for Durable Task workflows. |
| Architecture & Design Patterns | L54-L61 | Patterns for orchestrating complex workflows in Durable Task: long-running/eternal orchestrations, external events, fan-out/fan-in, human approvals, monitoring loops, and function chaining. |
| Limits & Quotas | L62-L66 | Configuring limits for custom orchestration status data, querying status payloads, and monitoring Durable Task Scheduler action metrics, usage, and billing. |
| Configuration | L67-L71 | Configuring Durable Task hubs storage (connection, scaling, reliability) and using instance management APIs to query, control, and manage orchestration instances. |
| Integrations & Coding Patterns | L72-L76 | Using Durable Task instance management APIs to query, control, terminate, purge, and monitor orchestration instances, including status, lifecycle, and administrative operations. |
| Deployment | L77-L80 | Guidance on safely rolling out new Durable orchestrator code, handling breaking changes, and using versioning strategies to avoid disrupting in-flight workflows. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Use Durable Task Scheduler metrics to diagnose workflow issues | https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-metrics |

### Best Practices
| Topic | URL |
|-------|-----|
| Apply orchestrator code constraints in Durable Task | https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-code-constraints |
| Implement error handling and retries in Durable Functions | https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-error-handling |
| Implement singleton orchestrators in Durable Functions | https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-singletons |

### Decision Making
| Topic | URL |
|-------|-----|
| Choose Durable Functions vs Durable Task SDK hosting | https://learn.microsoft.com/en-us/azure/durable-task/common/choose-orchestration-framework |
| Select storage providers for Durable Task workflows | https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-storage-providers |

### Architecture & Design Patterns
| Topic | URL |
|-------|-----|
| Implement eternal orchestrations with continue-as-new | https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-eternal-orchestrations |
| Handle external events in Durable orchestrations | https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-external-events |
| Implement human interaction workflows in Durable Task | https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-human-interaction |
| Build monitor pattern workflows with Durable Task | https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-monitor |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Configure and query custom orchestration status limits | https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-custom-orchestration-status |

### Configuration
| Topic | URL |
|-------|-----|
| Configure and manage Durable Task hubs storage | https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-hubs |

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Use instance management APIs for Durable orchestrations | https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-instance-management |

### Deployment
| Topic | URL |
|-------|-----|
| Safely deploy updated Durable orchestrations with versioning | https://learn.microsoft.com/en-us/azure/durable-task/common/durable-orchestration-versioning |