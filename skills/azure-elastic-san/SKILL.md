---
name: azure-elastic-san
description: Expert knowledge for Azure Elastic SAN development including troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. Use when connecting VMs/AVS datastores, tuning Next Gen performance, managing snapshots, or securing private endpoints, and other Azure Elastic SAN related development tasks. Not for Azure Blob Storage (use azure-blob-storage), Azure Files (use azure-files), Azure NetApp Files (use azure-netapp-files), Azure Managed Lustre (use azure-managed-lustre).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-15"
  generator: "docs2skills/1.0.0"
---
# Azure Elastic SAN Skill

This skill provides expert guidance for Azure Elastic SAN. Covers troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Troubleshooting | L37-L42 | Diagnosing and fixing Elastic SAN and Elastic SAN Next Generation issues, including connectivity, performance, provisioning failures, and common error patterns. |
| Best Practices | L43-L51 | Performance tuning, monitoring, and snapshot best practices for Azure Elastic SAN and AVS datastores, including metrics usage and Next Generation performance optimization. |
| Decision Making | L52-L58 | Planning Elastic SAN and Next Gen capacity, QoS, and configuration, plus how Next Gen snapshots work, their lifecycle, and retention behavior. |
| Architecture & Design Patterns | L59-L64 | Guidance on using Elastic SAN with clustered/shared-volume apps and designing network architecture, connectivity, and QoS tier choices for Elastic SAN deployments. |
| Limits & Quotas | L65-L72 | Performance and scaling limits for Azure Elastic SAN and its Next Generation: capacity, IOPS, throughput, and how VM characteristics constrain or affect SAN performance. |
| Security | L73-L82 | Configuring encryption (platform and customer-managed keys) and secure access to Elastic SAN using private endpoints, service endpoints, and other network security options. |
| Configuration | L83-L94 | Deploying, resizing, deleting, and safely managing Azure Elastic SAN and Next Generation instances, volumes, capacity, performance, snapshots, metrics, and IQN naming configuration. |
| Integrations & Coding Patterns | L95-L104 | How to connect Linux/Windows clients and Azure VMs to Elastic SAN volumes, batch-create volumes, run performance benchmarks, and integrate backup tools like Commvault and Druva. |
| Deployment | L105-L108 | Guides for migrating Azure VMware Solution (AVS) datastores to Azure Elastic SAN, including configuring and using multiple private endpoints for secure connectivity. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Diagnose and resolve Azure Elastic SAN issues | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-troubleshoot |
| Troubleshoot Azure Elastic SAN Next Generation issues | https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-troubleshoot |

### Best Practices
| Topic | URL |
|-------|-----|
| Optimize Azure Elastic SAN configuration and performance | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-best-practices |
| Use Azure Elastic SAN metrics for performance monitoring | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-metrics |
| Optimize Elastic SAN datastore performance on AVS | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-performance-on-azure-vmware-solutions |
| Use and manage Azure Elastic SAN snapshots | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-snapshots |
| Apply Elastic SAN Next Generation performance best practices | https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-best-practices |

### Decision Making
| Topic | URL |
|-------|-----|
| Plan Azure Elastic SAN capacity and configuration | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-planning |
| Plan Azure Elastic SAN Next Generation capacity and QoS | https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-planning |
| Understand Elastic SAN Next Generation snapshot behavior and retention | https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-snapshots-overview |

### Architecture & Design Patterns
| Topic | URL |
|-------|-----|
| Use clustered applications with shared Azure Elastic SAN volumes | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-shared-volumes |
| Design networking for Elastic SAN Next Generation QoS tiers | https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-networking |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Understand Azure Elastic SAN and VM performance limits | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-performance |
| Azure Elastic SAN capacity, IOPS, and throughput limits | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-scale-targets |
| Analyze Elastic SAN Next Generation and VM performance constraints | https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-performance |
| Understand Elastic SAN Next Generation scale and performance limits | https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-scale-targets |

### Security
| Topic | URL |
|-------|-----|
| Configure customer-managed keys for Azure Elastic SAN | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-configure-customer-managed-keys |
| Configure private endpoints for Azure Elastic SAN volume groups | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-configure-private-endpoints |
| Configure service endpoints for Azure Elastic SAN access | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-configure-service-endpoints |
| Manage customer-managed encryption keys in Elastic SAN | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-encryption-manage-customer-keys |
| Configure encryption options for Azure Elastic SAN | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-encryption-overview |
| Configure secure networking for Azure Elastic SAN | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-networking |

### Configuration
| Topic | URL |
|-------|-----|
| Deploy and configure Azure Elastic SAN resources | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-create |
| Delete Azure Elastic SAN resources correctly | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-delete |
| Resize Azure Elastic SAN resources and volumes safely | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-expand |
| Transition Elastic SAN IQN naming authority | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-transition-iqn-naming-authority |
| Deploy and configure Azure Elastic SAN Next Generation | https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-create |
| Manage Azure Elastic SAN Next Generation capacity and performance | https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-manage |
| Configure and manage Elastic SAN Next Generation snapshots | https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-manage-snapshots |
| Use Elastic SAN Next Generation metrics for capacity and performance | https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-metrics |

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Batch-create Azure Elastic SAN volumes with PowerShell | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-batch-create-sample |
| Benchmark Azure Elastic SAN with DiskSpd and fio | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-benchmarking |
| Connect Linux clients to Azure Elastic SAN volumes | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-connect-linux |
| Connect Windows clients to Azure Elastic SAN volumes | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-connect-windows |
| Attach Elastic SAN Next Generation volumes to Azure VMs | https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-attach-volume-portal |
| Use Commvault and Druva with Elastic SAN Next Generation | https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-backup-solutions |

### Deployment
| Topic | URL |
|-------|-----|
| Migrate AVS datastores to Elastic SAN with more private endpoints | https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-increase-private-endpoints-azure-vmware-solutions |