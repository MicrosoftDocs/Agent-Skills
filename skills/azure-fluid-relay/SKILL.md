---
name: azure-fluid-relay
description: Expert knowledge for Azure Fluid Relay development including troubleshooting, limits & quotas, security, configuration, integrations & coding patterns, and deployment. Use when using AzureClient, JWT token providers, audience-based auth, SWA-hosted Fluid apps, or CLI container deletion, and other Azure Fluid Relay related development tasks. Not for Azure Relay (use azure-relay), Azure Web PubSub (use azure-web-pubsub), Azure Service Bus (use azure-service-bus), Azure SignalR Service (use azure-signalr-service).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-20"
  generator: "docs2skills/1.0.0"
---
# Azure Fluid Relay Skill

This skill provides expert guidance for Azure Fluid Relay. Covers troubleshooting, limits & quotas, security, configuration, integrations & coding patterns, and deployment. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Troubleshooting | L34-L38 | Recovering or restoring corrupted Azure Fluid Relay container data, including detection steps, mitigation options, and data recovery strategies. |
| Limits & Quotas | L39-L43 | Service-imposed limits, quotas, and throttling rules for Azure Fluid Relay, including max containers, operations, request rates, and guidance on handling rate limits. |
| Security | L44-L53 | Implementing auth with JWT, key rotation, customer-managed keys, and data encryption for Azure Fluid Relay, including token contracts and validating container creator identity. |
| Configuration | L54-L60 | Configuring and managing Azure Fluid Relay: provisioning the service in the portal, setting up AzureClient local testing mode, and deleting Fluid containers via Azure CLI. |
| Integrations & Coding Patterns | L61-L67 | Patterns for connecting apps to Azure Fluid Relay with AzureClient, implementing token providers (e.g. via Azure Functions), and using audience/identity features in React-based Fluid apps. |
| Deployment | L68-L71 | Guidance on hosting Fluid apps with Azure Static Web Apps, including setup, configuration, deployment steps, and integration with Azure Fluid Relay services. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Recover corrupted Azure Fluid Relay container data | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/how-tos/container-recovery |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Reference Azure Fluid Relay service limits and throttles | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/reference/service-limits |

### Security
| Topic | URL |
|-------|-----|
| Implement authentication and authorization in Fluid apps | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/concepts/authentication-authorization |
| Use customer-managed keys with Azure Fluid Relay | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/concepts/customer-managed-keys |
| Configure data encryption for Azure Fluid Relay | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/concepts/data-encryption |
| Define and use Azure Fluid Relay JWT token contract | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/how-tos/fluid-json-web-token |
| Rotate Azure Fluid Relay tenant access keys securely | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/how-tos/rotate-fluid-relay-access-keys |
| Validate Fluid container creator identity with JWT | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/how-tos/validate-document-creator |

### Configuration
| Topic | URL |
|-------|-----|
| Delete Azure Fluid Relay containers using Azure CLI | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/how-tos/container-deletion |
| Configure AzureClient local mode for Fluid testing | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/how-tos/local-mode-with-azure-client |
| Provision Azure Fluid Relay service in Azure portal | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/how-tos/provision-fluid-azure-portal |

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Implement Fluid TokenProvider using Azure Functions | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/how-tos/azure-function-token-provider |
| Connect applications to Azure Fluid Relay with AzureClient | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/how-tos/connect-fluid-azure-service |
| Use Fluid Framework audience features with React and AzureClient | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/how-tos/use-audience-in-fluid |

### Deployment
| Topic | URL |
|-------|-----|
| Deploy Fluid applications with Azure Static Web Apps | https://learn.microsoft.com/en-us/azure/azure-fluid-relay/how-tos/deploy-fluid-static-web-apps |