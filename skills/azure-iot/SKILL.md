---
name: azure-iot
description: Expert knowledge for Azure IoT development including best practices, decision making, limits & quotas, security, and configuration. Use when managing ADR device certs, namespaces, billing metrics, unified IoT SDK choices, or ADR–IoT Hub/DPS config, and other Azure IoT related development tasks. Not for Azure IoT Hub (use azure-iot-hub), Azure IoT Central (use azure-iot-central), Azure IoT Edge (use azure-iot-edge), Azure Defender For Iot (use azure-defender-for-iot).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-15"
  generator: "docs2skills/1.0.0"
---
# Azure IoT Skill

This skill provides expert guidance for Azure IoT. Covers best practices, decision making, limits & quotas, security, and configuration. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Best Practices | L33-L38 | Designing scalable Azure Device Registry namespaces and schema registries, including governance, partitioning, and data modeling for large IoT Operations deployments |
| Decision Making | L39-L43 | Guidance on selecting and using unified Azure IoT SDKs and features for Azure Device Registry (ADR) and IoT Hub, including capability mapping and integration choices. |
| Limits & Quotas | L44-L48 | Explains ADR billing metrics for IoT devices and certificates, how usage is measured, and how those metrics affect costs and quota management. |
| Security | L49-L61 | Managing IoT device certificates with Azure Device Registry and ADR: issuance flows, renewal, trust hierarchy, revocation, policy configuration, and using Microsoft or external CAs. |
| Configuration | L62-L71 | Configuring Azure Device Registry with IoT Hub/DPS, managing ADR jobs, software updates, device access, imports, and syncing device twins with ADR resources. |

### Best Practices
| Topic | URL |
|-------|-----|
| Design Azure Device Registry namespaces for scale and governance | https://learn.microsoft.com/en-us/azure/iot/device-registry/best-practices-namespaces |
| Plan Azure Device Registry schema registries for IoT Operations | https://learn.microsoft.com/en-us/azure/iot/device-registry/best-practices-schema-registries |

### Decision Making
| Topic | URL |
|-------|-----|
| Choose unified Azure IoT SDKs and capabilities for ADR and IoT Hub | https://learn.microsoft.com/en-us/azure/iot/device-registry/concept-unified-iot-sdks |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Understand ADR billing metrics for devices and certificates | https://learn.microsoft.com/en-us/azure/iot/device-registry/concept-billing |

### Security
| Topic | URL |
|-------|-----|
| Understand ADR certificate issuance flow for IoT Hub devices | https://learn.microsoft.com/en-us/azure/iot/concept-certificate-issuance |
| Manage certificate renewal for IoT Hub devices with ADR | https://learn.microsoft.com/en-us/azure/iot/concept-certificate-renewal |
| Understand ADR managed CA hierarchy for device certificate trust | https://learn.microsoft.com/en-us/azure/iot/concept-managed-ca-hierarchy |
| Revoke ADR certificates and manage revocation policies | https://learn.microsoft.com/en-us/azure/iot/concepts-certificate-policy-management |
| Create and manage ADR certificate policies for IoT devices | https://learn.microsoft.com/en-us/azure/iot/how-to-create-edit-certificate-policy |
| Provision Microsoft-managed root and intermediate CAs in ADR | https://learn.microsoft.com/en-us/azure/iot/how-to-create-policy |
| Configure external CA policies for ADR device certificates | https://learn.microsoft.com/en-us/azure/iot/how-to-create-policy-external-certificate |
| Key concepts for Azure IoT certificate management | https://learn.microsoft.com/en-us/azure/iot/iot-certificate-management-concepts |
| Manage IoT device certificates with Azure Device Registry | https://learn.microsoft.com/en-us/azure/iot/iot-certificate-management-overview |

### Configuration
| Topic | URL |
|-------|-----|
| Configure Azure Device Registry namespace with IoT Hub and DPS | https://learn.microsoft.com/en-us/azure/iot/device-registry/get-started-azure-device-registry |
| Define, run, and monitor ADR jobs for IoT device fleets | https://learn.microsoft.com/en-us/azure/iot/device-registry/how-to-define-run-monitor-jobs |
| Configure ADR onboarding update jobs for new devices | https://learn.microsoft.com/en-us/azure/iot/device-registry/how-to-deploy-onboarding-update-namespace |
| Deploy ADR software updates to IoT Hub device groups | https://learn.microsoft.com/en-us/azure/iot/device-registry/how-to-deploy-software-update-group |
| Disable or enable ADR devices to control IoT Hub access | https://learn.microsoft.com/en-us/azure/iot/device-registry/how-to-disable-enable-device |
| Import ADR software updates and manifests for IoT devices | https://learn.microsoft.com/en-us/azure/iot/device-registry/how-to-import-software-update |
| Reconcile IoT Hub device twin metadata with ADR device resources | https://learn.microsoft.com/en-us/azure/iot/device-registry/how-to-reconcile-iot-hub-twins |