---
name: azure-managed-lustre
description: Expert knowledge for Azure Managed Lustre development including troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. Use when deploying AML CSI on AKS, tuning Lustre perf, using Blob/AzCopy HSM, setting quotas, or planning failover, and other Azure Managed Lustre related development tasks. Not for Azure NetApp Files (use azure-netapp-files), Azure Elastic SAN (use azure-elastic-san), Azure Blob Storage (use azure-blob-storage), Azure Virtual Machines (use azure-virtual-machines).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-20"
  generator: "docs2skills/1.0.0"
---
# Azure Managed Lustre Skill

This skill provides expert guidance for Azure Managed Lustre. Covers troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Troubleshooting | L37-L42 | Diagnosing deployment and performance issues for Azure Managed Lustre, including provisioning failures, configuration problems, throughput/latency bottlenecks, and tuning for optimal IO. |
| Best Practices | L43-L48 | Guidance on tuning Azure Managed Lustre performance via optimal file/directory layout, client striping, and network setup (NICs, throughput, latency, and scaling). |
| Decision Making | L49-L53 | Guidance on using MLPerf Storage benchmarks to estimate performance needs and choose appropriate Azure Managed Lustre configurations and capacity. |
| Architecture & Design Patterns | L54-L59 | Architectural patterns for Azure Managed Lustre: regional redundancy/failover, tiered checkpoint design, and AKS networking/CSI driver integration. |
| Limits & Quotas | L60-L64 | Configuring and managing user, group, and project storage quotas in Azure Managed Lustre, including setup steps, commands, and best practices for capacity control. |
| Security | L65-L75 | Securing Azure Managed Lustre: image signature verification, Secure Boot, firewall/NSG config, CMK encryption, root squash access control, and virtual network encryption. |
| Configuration | L76-L87 | Configuring Azure Managed Lustre: prerequisites, Linux client install/upgrade, fstab auto-mounts, ARM templates, scaling capacity/throughput, and monitoring/alerts with Azure Monitor. |
| Integrations & Coding Patterns | L88-L98 | Using Azure Managed Lustre with Blob and Linux: mounting clients, Terraform provisioning, importing/exporting/migrating POSIX data via Blob/AzCopy, and restoring data with Lustre HSM commands. |
| Deployment | L99-L103 | Deploying, upgrading, and uninstalling the Azure Managed Lustre CSI driver on AKS clusters, including setup steps, configuration, and lifecycle management. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Troubleshoot Azure Managed Lustre deployment issues | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/troubleshoot-deployment |
| Diagnose and fix Azure Managed Lustre performance issues | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/troubleshoot-performance |

### Best Practices
| Topic | URL |
|-------|-----|
| Optimize file and directory layouts for Azure Managed Lustre performance | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/optimize-file-layouts |
| Optimize Azure Managed Lustre performance with network configuration | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/optimize-performance |

### Decision Making
| Topic | URL |
|-------|-----|
| Use MLPerf Storage benchmarks to size Azure Managed Lustre | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/mlperf-storage-v3-results |

### Architecture & Design Patterns
| Topic | URL |
|-------|-----|
| Design regional redundancy and failover recovery for Azure Managed Lustre | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/amlfs-region-recovery |
| Design tiered checkpoint architecture with Azure Managed Lustre | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/tiered-checkpoints |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Configure user, group, and project quotas in Azure Managed Lustre | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/lustre-quotas |

### Security
| Topic | URL |
|-------|-----|
| Verify Azure Lustre CSI image signatures | https://learn.microsoft.com/en-us/azure/aks/azure-managed-lustre-image-security |
| Configure Secure Boot for Azure Managed Lustre clients | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/client-secure-boot |
| Use Azure Firewall with Azure Managed Lustre in hub-spoke networks | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/configure-firewall |
| Configure NSG rules for Azure Managed Lustre | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/configure-network-security-group |
| Use customer-managed keys to encrypt Azure Managed Lustre data | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/customer-managed-encryption-keys |
| Configure root squash security settings for Azure Managed Lustre | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/root-squash-configure-settings |
| Enable and validate virtual network encryption for Azure Managed Lustre | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/vnet-encryption |

### Configuration
| Topic | URL |
|-------|-----|
| Configure prerequisites for Azure Managed Lustre | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/amlfs-prerequisites |
| Configure fstab for automatic Azure Managed Lustre mounts | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/automount-clients-fstab |
| Install Azure Managed Lustre client packages on Linux | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/client-install |
| Upgrade Azure Managed Lustre client software safely | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/client-upgrade |
| Define ARM templates for Azure Managed Lustre | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/create-file-system-resource-manager |
| Expand Azure Managed Lustre capacity and throughput | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/expand-file-system-portal |
| Configure monitoring and alerts for Azure Managed Lustre with Azure Monitor | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/monitor-file-system |
| Reference metrics and logs for Azure Managed Lustre monitoring | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/monitor-file-system-reference |

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Integrate Azure Managed Lustre with Blob Storage | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/blob-integration |
| Connect Linux clients to Azure Managed Lustre | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/connect-clients |
| Provision Azure Managed Lustre with Terraform configuration | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/create-aml-file-system-terraform |
| Export Azure Managed Lustre data to Blob Storage | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/export-data |
| Import data from Blob to Azure Managed Lustre | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/import-data |
| Migrate POSIX data to Azure Managed Lustre via AzCopy and Blob | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/migrate-data-from-linux |
| Restore Blob data with Lustre HSM commands | https://learn.microsoft.com/en-us/azure/azure-managed-lustre/restore-data |

### Deployment
| Topic | URL |
|-------|-----|
| Deploy Azure Managed Lustre CSI driver on AKS | https://learn.microsoft.com/en-us/azure/aks/azure-managed-lustre-install |
| Upgrade or uninstall Azure Lustre CSI driver | https://learn.microsoft.com/en-us/azure/aks/azure-managed-lustre-uninstall |