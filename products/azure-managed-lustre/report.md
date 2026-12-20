---
generated_at: '2026-12-20'
category_descriptions:
  security: 'Securing Azure Managed Lustre: image signature verification, Secure Boot,
    firewall/NSG config, CMK encryption, root squash access control, and virtual network
    encryption.'
  deployment: Deploying, upgrading, and uninstalling the Azure Managed Lustre CSI
    driver on AKS clusters, including setup steps, configuration, and lifecycle management.
  configuration: 'Configuring Azure Managed Lustre: prerequisites, Linux client install/upgrade,
    fstab auto-mounts, ARM templates, scaling capacity/throughput, and monitoring/alerts
    with Azure Monitor.'
  architecture-patterns: 'Architectural patterns for Azure Managed Lustre: regional
    redundancy/failover, tiered checkpoint design, and AKS networking/CSI driver integration.'
  integrations: 'Using Azure Managed Lustre with Blob and Linux: mounting clients,
    Terraform provisioning, importing/exporting/migrating POSIX data via Blob/AzCopy,
    and restoring data with Lustre HSM commands.'
  limits-quotas: Configuring and managing user, group, and project storage quotas
    in Azure Managed Lustre, including setup steps, commands, and best practices for
    capacity control.
  decision-making: Guidance on using MLPerf Storage benchmarks to estimate performance
    needs and choose appropriate Azure Managed Lustre configurations and capacity.
  best-practices: Guidance on tuning Azure Managed Lustre performance via optimal
    file/directory layout, client striping, and network setup (NICs, throughput, latency,
    and scaling).
  troubleshooting: Diagnosing deployment and performance issues for Azure Managed
    Lustre, including provisioning failures, configuration problems, throughput/latency
    bottlenecks, and tuning for optimal IO.
skill_description: Expert knowledge for Azure Managed Lustre development including
  troubleshooting, best practices, decision making, architecture & design patterns,
  limits & quotas, security, configuration, integrations & coding patterns, and deployment.
  Use when deploying AML CSI on AKS, tuning Lustre perf, using Blob/AzCopy HSM, setting
  quotas, or planning failover, and other Azure Managed Lustre related development
  tasks. Not for Azure NetApp Files (use azure-netapp-files), Azure Elastic SAN (use
  azure-elastic-san), Azure Blob Storage (use azure-blob-storage), Azure Virtual Machines
  (use azure-virtual-machines).
use_when: Use when deploying AML CSI on AKS, tuning Lustre perf, using Blob/AzCopy
  HSM, setting quotas, or planning failover, and other Azure Managed Lustre related
  development tasks.
confusable_not_for: Not for Azure NetApp Files (use azure-netapp-files), Azure Elastic
  SAN (use azure-elastic-san), Azure Blob Storage (use azure-blob-storage), Azure
  Virtual Machines (use azure-virtual-machines).
---
# Azure Managed Lustre Crawl Report

## Summary

- **Total Pages**: 35
- **Fetched**: 35
- **Fetch Failed**: 0
- **Classified**: 32
- **Unclassified**: 3

### Incremental Update
- **New Pages**: 4
- **Updated Pages**: 5
- **Unchanged**: 26
- **Deleted Pages**: 7
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-managed-lustre/azure-managed-lustre.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 2 | 5.7% |
| best-practices | 2 | 5.7% |
| configuration | 8 | 22.9% |
| decision-making | 1 | 2.9% |
| deployment | 2 | 5.7% |
| integrations | 7 | 20.0% |
| limits-quotas | 1 | 2.9% |
| security | 7 | 20.0% |
| troubleshooting | 2 | 5.7% |
| *(Unclassified)* | 3 | 8.6% |

## Changes

### New Pages

- [Use Azure Kubernetes Service with Azure Managed Lustre](https://learn.microsoft.com/en-us/azure/aks/azure-managed-lustre-introduction)
- [Install the CSI driver](https://learn.microsoft.com/en-us/azure/aks/azure-managed-lustre-install)
- [Upgrade or uninstall the CSI driver](https://learn.microsoft.com/en-us/azure/aks/azure-managed-lustre-uninstall)
- [Driver image verification](https://learn.microsoft.com/en-us/azure/aks/azure-managed-lustre-image-security)

### Updated Pages

- [Prerequisites](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/amlfs-prerequisites)
  - Updated: 2026-10-16T08:00:00.000Z → 2026-12-17T18:04:00.000Z
- [Create file system using Azure Resource Manager](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/create-file-system-resource-manager)
  - Updated: 2026-09-01T22:13:00.000Z → 2026-12-17T18:04:00.000Z
- [Azure Blob Storage integration overview](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/blob-integration)
  - Updated: 2026-10-16T22:03:00.000Z → 2026-12-17T18:04:00.000Z
- [Restore data from Blob Storage](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/restore-data)
  - Updated: 2026-10-16T22:03:00.000Z → 2026-12-15T18:04:00.000Z
- [Troubleshoot cluster deployment failures](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/troubleshoot-deployment)
  - Updated: 2024-11-01T17:02:00.000Z → 2026-12-17T18:04:00.000Z

### Deleted Pages

- ~~Use dynamic provisioning~~ (https://learn.microsoft.com/en-us/azure/azure-managed-lustre/use-container-storage-interface-driver-dynamic-provisioning)
- ~~Validate CSI driver image security~~ (https://learn.microsoft.com/en-us/azure/azure-managed-lustre/use-container-storage-interface-driver-image-security)
- ~~Install the CSI driver~~ (https://learn.microsoft.com/en-us/azure/azure-managed-lustre/use-container-storage-interface-driver-install)
- ~~Plan network architecture for AKS~~ (https://learn.microsoft.com/en-us/azure/azure-managed-lustre/use-container-storage-interface-driver-network-planning)
- ~~Use static provisioning~~ (https://learn.microsoft.com/en-us/azure/azure-managed-lustre/use-container-storage-interface-driver-static-provisioning)
- ~~Upgrade or uninstall the CSI driver~~ (https://learn.microsoft.com/en-us/azure/azure-managed-lustre/use-container-storage-interface-driver-upgrade)
- ~~Azure Lustre CSI driver overview~~ (https://learn.microsoft.com/en-us/azure/azure-managed-lustre/use-csi-driver-kubernetes)

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Troubleshoot cluster performance issues](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/troubleshoot-performance) | troubleshooting | 0.86 | The page is explicitly a troubleshooting guide for Azure Managed Lustre performance, organized around common performance symptoms and how to diagnose and resolve them. It contains product-specific troubleshooting steps and likely maps symptoms to causes and resolutions, which qualifies as expert troubleshooting knowledge beyond generic debugging advice. |
| [Optimize Azure Managed Lustre performance](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/optimize-performance) | best-practices | 0.80 | Provides product-specific performance tuning guidance (e.g., VM sizes, accelerated networking, AZ placement, routing) with concrete configuration recommendations. |
| [Set and configure Lustre quotas](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/lustre-quotas) | limits-quotas | 0.80 | Quota article will include specific quota types, commands, and likely numeric examples/constraints for storage limits, which are detailed quota configurations. |
| [Troubleshoot cluster deployment failures](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/troubleshoot-deployment) | troubleshooting | 0.80 | A deployment troubleshooting guide for Azure Managed Lustre clusters will contain specific error messages/codes, diagnostic steps, and cause→solution mappings unique to this service. That aligns directly with the troubleshooting sub-skill definition. |
| [Use Azure Managed Lustre with Secure Boot](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/client-secure-boot) | security | 0.80 | Details how Lustre client kernel modules behave under Secure Boot and when/how to customize UEFI Secure Boot keys so modules load; includes product-specific security configuration behavior. |
| [Use customer-managed encryption keys](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/customer-managed-encryption-keys) | security | 0.80 | Explains how to integrate Key Vault CMKs with Managed Lustre, including key scopes and configuration parameters, which are product-specific security settings. |
| [Configure a network security group](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/configure-network-security-group) | security | 0.78 | The page describes how to configure Network Security Group rules specifically for Azure Managed Lustre, which likely includes product-specific ports, protocols, and IP/endpoint requirements that must be allowed or blocked. These are concrete security configuration details (NSG rule settings) unique to this service, fitting the security sub-skill type. |
| [Monitoring reference for metrics and logs](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/monitor-file-system-reference) | configuration | 0.78 | Monitoring reference pages for Azure services typically list all available metrics, dimensions, and log categories with exact names, units, and sometimes default/aggregation behavior. These are product-specific configuration details that LLMs are unlikely to know from training and are needed to correctly configure monitoring, alerts, and dashboards. The content is not about limits/quotas or troubleshooting, but rather a catalog of monitoring configuration options (metric names, log categories, dimensions) for Azure Managed Lustre. |
| [Enable VNet encryption](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/vnet-encryption) | security | 0.75 | Covers enabling and testing VNet encryption for this service, including specific configuration steps and validation commands/logs. |
| [Install Lustre client](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/client-install) | configuration | 0.72 | Page contains OS-specific package names, repository URLs, and command sequences for installing Lustre client software (including distinctions between kmod and DKMS methods). These are product- and version-specific configuration details that go beyond generic knowledge. |
| [Automount Lustre clients with fstab](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/automount-clients-fstab) | configuration | 0.70 | Provides specific fstab entry formats and options for Lustre mounts, which are concrete configuration details. |
| [Azure Blob Storage integration overview](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/blob-integration) | integrations | 0.70 | The page describes how Azure Managed Lustre integrates with Blob Storage, including required roles (Storage Account Contributor, Storage Blob Data Contributor) and configuration of a compatible container. These are product-specific integration and permission details, matching the integrations sub-skill. |
| [Configure root squash settings](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/root-squash-configure-settings) | security | 0.70 | Describes nodemap-based root squash options and how to set them via REST or other APIs; these are product-specific security configuration details. |
| [Driver image verification](https://learn.microsoft.com/en-us/azure/aks/azure-managed-lustre-image-security) | security | 0.70 | The page explains how to validate container image integrity using Notation CLI and AKS Image Integrity for the Azure Lustre CSI driver. It likely includes specific commands, signature details, and configuration steps unique to this product, which are security-focused expert configurations. |
| [Expand a file system](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/expand-file-system-portal) | configuration | 0.70 | Explains in-place expansion behavior and likely includes specific expansion options and parameters for AML file systems; these are product-specific configuration operations. |
| [Export data to Blob Storage](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/export-data) | integrations | 0.70 | Describes manual and auto-export jobs with AML–Blob specifics; includes constraints like requirement for integration at creation time, which are product-specific integration details. |
| [Import data from Blob Storage](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/import-data) | integrations | 0.70 | Covers concrete mechanisms (manual jobs, auto-import) and likely specific parameters/behaviors for importing from Blob; these are detailed integration patterns unique to AML + Blob. |
| [Migrate data from on-premises POSIX file systems](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/migrate-data-from-linux) | integrations | 0.70 | The migration article describes a concrete integration pattern between on-premises POSIX file systems, Azure Blob Storage, and Azure Managed Lustre using AzCopy. Such guidance typically includes AzCopy command parameters, flags to preserve POSIX properties, container and path conventions, and service-specific options, which are product-specific integration and coding patterns rather than generic tutorial content. |
| [Monitor a file system](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/monitor-file-system) | configuration | 0.70 | Describes which metrics/logs are emitted and how to configure collection and alerts; includes product-specific monitoring configuration steps. |
| [Optimize file and directory layouts](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/optimize-file-layouts) | best-practices | 0.70 | Focuses on scaling file/directory layouts for performance; likely includes concrete recommendations (stripe counts, directory structures) specific to this product. |
| [Prerequisites](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/amlfs-prerequisites) | configuration | 0.70 | A prerequisites page for a storage service typically includes product-specific network and storage configuration requirements (subnet types, NSG rules, required service endpoints, supported regions/SKUs, minimum capacity values). These are detailed settings unique to Azure Managed Lustre that an LLM wouldn't reliably know from training, fitting the configuration sub-skill. |
| [Restore data from Blob Storage](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/restore-data) | integrations | 0.70 | The article focuses on using Lustre-specific HSM restore commands (like `lfs hsm_restore`) to prefetch blob contents. These are concrete, product-specific command patterns and behaviors for the Azure Managed Lustre–Blob integration, which fits integrations & coding patterns. |
| [Tiered checkpoints for AI training](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/tiered-checkpoints) | architecture-patterns | 0.70 | The article explains when to use a tiered checkpointing architecture for large-scale AI training, how Azure Managed Lustre and Azure Blob Storage are combined into Accelerator and Core Storage layers, and what performance characteristics to expect. This is product-specific architectural guidance for AI training workloads rather than a generic overview, matching the architecture-patterns sub-skill. |
| [Use Azure Firewall with Azure Managed Lustre](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/configure-firewall) | security | 0.70 | Provides firewall rule and topology guidance specific to Managed Lustre traffic patterns, which are product-specific security/network configuration practices. |
| [Upgrade Lustre client](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/client-upgrade) | configuration | 0.68 | Describes concrete steps and commands to upgrade existing Lustre client packages to the current version, including package names and sequencing. These upgrade instructions are specific to Azure Managed Lustre clients and constitute expert configuration knowledge. |
| [Connect client to the file system](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/connect-clients) | integrations | 0.65 | Explains how to prepare Linux clients and mount the Azure Managed Lustre file system, likely including mount options and parameters specific to this service, which are integration patterns between clients and AML. |
| [Create file system using Azure Resource Manager](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/create-file-system-resource-manager) | configuration | 0.65 | ARM template how-to articles usually include resource type names, properties, and allowed values specific to the service (JSON/Bicep schema, required fields, example parameter values). Those are product-specific configuration parameters rather than generic ARM usage, so this fits configuration. |
| [Create file system using Terraform](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/create-aml-file-system-terraform) | integrations | 0.65 | Terraform article will define resource blocks and parameters specific to Azure Managed Lustre, including required/optional fields and defaults, which are product-specific integration patterns. |
| [Install the CSI driver](https://learn.microsoft.com/en-us/azure/aks/azure-managed-lustre-install) | deployment | 0.65 | The page covers preparing an AKS cluster and installing the CSI driver via Helm, script, or AKS CLI extension, with guidance to use only one method. This is product-specific deployment guidance for a storage driver on AKS, including method constraints, so it fits deployment. |
| [MLPerf Storage v3.0 results](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/mlperf-storage-v3-results) | decision-making | 0.65 | Benchmark result pages usually contain quantified performance metrics (IOPS, throughput, latency) and workload-specific outcomes that help decide whether the service meets training/checkpointing requirements. These numeric results and their interpretation support capacity and technology selection decisions, matching the decision-making sub-skill. |
| [Recover from a regional outage](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/amlfs-region-recovery) | architecture-patterns | 0.65 | Describes a specific DR pattern using multi-region Blob and clusters; includes product-specific architectural guidance and trade-offs for failover. |
| [Upgrade or uninstall the CSI driver](https://learn.microsoft.com/en-us/azure/aks/azure-managed-lustre-uninstall) | deployment | 0.65 | The article provides lifecycle guidance for the CSI driver, distinguishing Helm/script installations from AKS CLI extension installations and warning against mixing procedures. These are product-specific deployment and upgrade constraints, matching the deployment sub-skill. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Create file system in Azure portal](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/create-file-system-portal) | 0.30 | Portal creation tutorial; likely step-by-step UI guidance without detailed config tables or limits; primarily procedural, not expert reference content. |
| [Introduction to Azure Managed Lustre](https://learn.microsoft.com/en-us/azure/azure-managed-lustre/amlfs-overview) | 0.20 | High-level product overview describing what Azure Managed Lustre is and its benefits; no concrete limits, configs, or detailed patterns. |
| [Use Azure Kubernetes Service with Azure Managed Lustre](https://learn.microsoft.com/en-us/azure/aks/azure-managed-lustre-introduction) | 0.20 | An introduction/"What is" page describing Azure Managed Lustre on AKS, scale targets, and benchmark results is primarily conceptual and marketing-style. Without clear configuration tables, limits, or decision matrices, it doesn't meet the expert-knowledge criteria. |
