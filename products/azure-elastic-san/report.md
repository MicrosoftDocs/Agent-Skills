---
generated_at: '2026-12-15'
category_descriptions:
  integrations: How to connect Linux/Windows clients and Azure VMs to Elastic SAN
    volumes, batch-create volumes, run performance benchmarks, and integrate backup
    tools like Commvault and Druva.
  best-practices: Performance tuning, monitoring, and snapshot best practices for
    Azure Elastic SAN and AVS datastores, including metrics usage and Next Generation
    performance optimization.
  security: Configuring encryption (platform and customer-managed keys) and secure
    access to Elastic SAN using private endpoints, service endpoints, and other network
    security options.
  configuration: Deploying, resizing, deleting, and safely managing Azure Elastic
    SAN and Next Generation instances, volumes, capacity, performance, snapshots,
    metrics, and IQN naming configuration.
  deployment: Guides for migrating Azure VMware Solution (AVS) datastores to Azure
    Elastic SAN, including configuring and using multiple private endpoints for secure
    connectivity.
  limits-quotas: 'Performance and scaling limits for Azure Elastic SAN and its Next
    Generation: capacity, IOPS, throughput, and how VM characteristics constrain or
    affect SAN performance.'
  decision-making: Planning Elastic SAN and Next Gen capacity, QoS, and configuration,
    plus how Next Gen snapshots work, their lifecycle, and retention behavior.
  architecture-patterns: Guidance on using Elastic SAN with clustered/shared-volume
    apps and designing network architecture, connectivity, and QoS tier choices for
    Elastic SAN deployments.
  troubleshooting: Diagnosing and fixing Elastic SAN and Elastic SAN Next Generation
    issues, including connectivity, performance, provisioning failures, and common
    error patterns.
skill_description: Expert knowledge for Azure Elastic SAN development including troubleshooting,
  best practices, decision making, architecture & design patterns, limits & quotas,
  security, configuration, integrations & coding patterns, and deployment. Use when
  connecting VMs/AVS datastores, tuning Next Gen performance, managing snapshots,
  or securing private endpoints, and other Azure Elastic SAN related development tasks.
  Not for Azure Blob Storage (use azure-blob-storage), Azure Files (use azure-files),
  Azure NetApp Files (use azure-netapp-files), Azure Managed Lustre (use azure-managed-lustre).
use_when: Use when connecting VMs/AVS datastores, tuning Next Gen performance, managing
  snapshots, or securing private endpoints, and other Azure Elastic SAN related development
  tasks.
confusable_not_for: Not for Azure Blob Storage (use azure-blob-storage), Azure Files
  (use azure-files), Azure NetApp Files (use azure-netapp-files), Azure Managed Lustre
  (use azure-managed-lustre).
---
# Azure Elastic SAN Crawl Report

## Summary

- **Total Pages**: 39
- **Fetched**: 39
- **Fetch Failed**: 0
- **Classified**: 37
- **Unclassified**: 2

### Incremental Update
- **New Pages**: 14
- **Updated Pages**: 1
- **Unchanged**: 24
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-elastic-san/azure-elastic-san.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 2 | 5.1% |
| best-practices | 5 | 12.8% |
| configuration | 8 | 20.5% |
| decision-making | 3 | 7.7% |
| deployment | 1 | 2.6% |
| integrations | 6 | 15.4% |
| limits-quotas | 4 | 10.3% |
| security | 6 | 15.4% |
| troubleshooting | 2 | 5.1% |
| *(Unclassified)* | 2 | 5.1% |

## Changes

### New Pages

- [What is Azure Elastic SAN Next Generation?](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-introduction)
- [Create an Azure Elastic SAN Next Generation](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-create)
- [Manage your Azure Elastic SAN Next Generation and its resources](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-manage)
- [Attach and Detach experience](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-attach-volume-portal)
- [Create and manage snapshots](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-manage-snapshots)
- [Snapshots backup and recovery](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-backup-solutions)
- [Troubleshoot Azure Elastic SAN Next Generation](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-troubleshoot)
- [Plan for an Azure Elastic SAN Next Generation deployment](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-planning)
- [Overview](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-networking)
- [Scale targets](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-scale-targets)
- [Performance](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-performance)
- [Best practices](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-best-practices)
- [Metrics](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-metrics)
- [Snapshots overview](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-snapshots-overview)

### Updated Pages

- [Best practices](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-best-practices)
  - Updated: 2026-04-24T06:15:00.000Z → 2026-12-03T23:27:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Scale targets](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-scale-targets) | limits-quotas | 0.90 | A scalability and performance targets page for Elastic SAN will list concrete capacity, IOPS, and throughput numbers, often by region or SKU. These numeric targets and constraints are classic limits/quotas information that an LLM wouldn't reliably know from training. |
| [Scale targets](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-scale-targets) | limits-quotas | 0.90 | Scale targets article explicitly about capacity, IOPS, throughput, and per-volume performance limits. These pages typically contain detailed tables of numeric limits and quotas per SAN, volume group, volume size, QoS tier, and connection type—information that qualifies as expert limits/quotas knowledge. |
| [Troubleshoot your Elastic SAN](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-troubleshoot) | troubleshooting | 0.90 | Explicitly described as listing common Azure Elastic SAN issues with causes and resolutions. This matches a symptom → cause → solution troubleshooting guide, containing product-specific diagnostic and resolution steps that an LLM wouldn’t reliably know from training. |
| [Troubleshoot Azure Elastic SAN Next Generation](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-troubleshoot) | troubleshooting | 0.86 | Explicit troubleshooting article listing common issues and causes for provisioning, Direct Attach connectivity, performance, autoscale, and snapshots. It likely maps specific symptoms and error messages to causes and resolutions unique to Elastic SAN Next Generation. |
| [Best practices](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-best-practices) | best-practices | 0.83 | Configuration best practices for Next Generation Elastic SAN, including reserved performance for Business Critical volume groups and client configuration for General Purpose iSCSI. This is actionable, product-specific guidance with concrete recommendations and likely specific configuration values. |
| [Configure customer-managed keys with Key Vault](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-configure-customer-managed-keys) | security | 0.80 | Customer-managed keys setup for Elastic SAN involves specific security configurations: Key Vault integration, key URIs/versions, required permissions/RBAC roles, and encryption settings on volume groups via CLI/PowerShell. These are product-specific security parameters and procedures that qualify as expert security configuration knowledge. |
| [Configure private endpoints](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-configure-private-endpoints) | security | 0.80 | Shows how to configure private endpoints for Elastic SAN, including behavior (automatic subnet access, network isolation). This is product-specific secure networking configuration, matching security. |
| [Connect to Linux](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-connect-linux) | integrations | 0.80 | Linux iSCSI connection article that will include specific package requirements, daemon settings, iSCSI discovery/login commands, and tuning options for optimal performance when using Elastic SAN. These are detailed integration and coding/command patterns unique to this product. |
| [Manage customer keys](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-encryption-manage-customer-keys) | security | 0.80 | Managing CMKs for Elastic SAN covers detailed security operations: rotating keys, updating key versions, handling key revocation, and required access controls in Key Vault and Elastic SAN. It includes product-specific security settings and role/permission requirements, which are expert-level security configuration details. |
| [Performance](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-performance) | limits-quotas | 0.80 | Explains how Elastic SAN limits and VM limits interact, including IOPS, throughput allocation, and throttling. Such content typically includes specific numeric limits and allocation rules, fitting limits-quotas. |
| [Best practices](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-best-practices) | best-practices | 0.78 | A 'configuration best practices' article for Elastic SAN that likely includes product-specific recommendations (MPIO settings, iSCSI initiator options, client-side tuning, deployment sizing) and concrete configuration values unique to Azure Elastic SAN. This goes beyond generic storage advice and provides actionable, service-specific guidance. |
| [Performance](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-performance) | limits-quotas | 0.78 | Explains how Elastic SAN performance limits interact with Azure VM limits. Such articles usually include specific numeric thresholds, caps, and interactions (IOPS/throughput ceilings per VM and per SAN/volume), which are detailed, product-specific performance limits. |
| [Metrics](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-metrics) | configuration | 0.76 | Metrics article defining specific Elastic SAN Next Generation metrics, how to view them, and how to calculate IOPS and throughput. It likely includes metric names, units, and calculation formulas that are configuration/monitoring details unique to this product. |
| [Configure service endpoints](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-configure-service-endpoints) | security | 0.75 | Explains configuring service endpoints and virtual network rules for Elastic SAN volume groups. These are specific access control and network security settings, fitting security. |
| [Plan for an Azure Elastic SAN Next Generation deployment](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-planning) | decision-making | 0.74 | Planning guide for capacity, performance, QoS tiers, connectivity, resiliency, and data protection. This kind of article typically includes decision criteria, trade-offs between QoS tiers, and recommendations for different workload scenarios, helping choose configurations and deployment approaches. |
| [Manage your Azure Elastic SAN Next Generation and its resources](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-manage) | configuration | 0.72 | Management article focused on resizing SAN capacity and performance, configuring autoscaling, expanding volumes, and deleting resources. It likely contains concrete resource settings, parameter names, and constraints specific to Elastic SAN Next Generation. |
| [Connect to Windows](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-connect-windows) | integrations | 0.70 | Windows connection guide for Elastic SAN volumes that is likely to include VM extension settings, iSCSI target/initiator parameters, and OS-specific commands/flags unique to this integration. This is concrete, product-specific connection/config detail rather than generic how-to or conceptual content. |
| [Create an Azure Elastic SAN Next Generation](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-create) | configuration | 0.70 | Deployment article that explains how to configure SAN capacity, IOPS, throughput, autoscaling, volume groups, and volumes via portal/CLI/PowerShell. This likely includes specific configuration parameters, options, and allowed values for Next Generation Elastic SAN resources. |
| [Create an Elastic SAN](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-create) | configuration | 0.70 | A create/deploy article for Elastic SAN typically includes product-specific configuration parameters (SAN, volume groups, volumes), required property names, allowed values, and CLI/PowerShell arguments unique to Elastic SAN. These concrete settings and parameter combinations are configuration-focused expert knowledge beyond generic deployment concepts. |
| [Create elastic SAN volumes in a batch](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-batch-create-sample) | integrations | 0.70 | Provides a PowerShell script and CSV schema (specific column names and usage) to create multiple volumes. This is a concrete automation/integration pattern with product-specific parameters, fitting integrations. |
| [Metrics](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-metrics) | best-practices | 0.70 | The page defines specific Elastic SAN metrics, explains recommended usage, and shows how to calculate IOPS and throughput for this service. These are product-specific monitoring and usage recommendations rather than generic concepts, fitting best-practices. It doesn’t focus on numeric limits/quotas or configuration tables, but on how to correctly interpret and use the metrics for this particular Azure storage offering. |
| [Overview of encryption for Elastic SAN](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-encryption-overview) | security | 0.70 | Encryption overview for Elastic SAN that discusses platform-managed vs customer-managed keys, including how SSE is applied and how to use your own keys. This is product-specific security configuration/behavior (key types, where applied, compliance context) rather than generic encryption concepts. |
| [Performance on Azure VMware Solution](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-performance-on-azure-vmware-solutions) | best-practices | 0.70 | The page provides benchmark-based, product-specific performance guidance for Azure Elastic SAN used as datastores with Azure VMware Solution, including concrete workload patterns, configuration details, and how to interpret/compare results. This is actionable, service-specific tuning and usage guidance rather than generic performance theory, fitting best under best-practices. |
| [Planning](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-planning) | decision-making | 0.70 | Planning article that discusses storage capacity, performance, redundancy, and encryption choices for SAN, volume groups, and volumes. Likely includes concrete thresholds and configuration guidance to choose sizes and redundancy options, which supports deployment decision-making. |
| [Resize an Elastic SAN](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-expand) | configuration | 0.70 | Describes how to increase/decrease SAN and volume sizes. Such docs typically include constraints (e.g., expansion vs shrink rules, allowed ranges), which are product-specific configuration details. |
| [Snapshots backup and recovery](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-backup-solutions) | integrations | 0.70 | Describes backup and recovery integrations with Commvault and Druva, including preview availability and recovery considerations. This likely includes product-specific integration patterns, configuration options, and constraints for using these third-party solutions with Elastic SAN Next Generation. |
| [Transition IQN Naming Authority on Connected Volumes](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-transition-iqn-naming-authority) | configuration | 0.70 | Describes a product-specific, time-bound change to IQN naming authority for Azure Elastic SAN volumes and prescribes concrete steps to reconfigure existing connections. This is detailed, service-specific operational guidance (how to update IQNs, what authorities are used, and by when), which an LLM is unlikely to infer from general training data. It centers on reconfiguration of existing deployments rather than generic concepts. |
| [Using volume snapshots](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-snapshots) | best-practices | 0.70 | The page goes beyond conceptual backup description and provides product-specific guidance on how Elastic SAN snapshots differ from managed disk snapshots, when to use them, and how to use them to create new volumes or export to managed disks. These are concrete, service-specific usage recommendations and gotchas that qualify as best practices rather than generic backup theory. |
| [Create and manage snapshots](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-manage-snapshots) | configuration | 0.69 | Snapshot management article (create, restore, export to managed disk, delete) that likely includes snapshot-related parameters, options, and constraints specific to Elastic SAN Next Generation, beyond generic snapshot concepts. |
| [Attach and Detach experience](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-attach-volume-portal) | integrations | 0.68 | How-to guide for connecting Direct Attach or iSCSI volumes to Linux/Windows VMs. This typically includes product-specific connection parameters (target portal, IQNs, LUN IDs, initiator settings) and OS-level configuration steps unique to Elastic SAN Next Generation integration with VMs. |
| [Improve performance and reliability of Azure VMware Solution Datastore connections](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-increase-private-endpoints-azure-vmware-solutions) | deployment | 0.68 | The article describes a product-specific, zero-downtime migration pattern for Azure VMware Solution datastores on Elastic SAN when increasing private endpoints. It includes a recommended endpoint configuration and a concrete sequence (create new datastore with recommended endpoints, migrate VMs/templates via vSphere, cut over), which is a deployment/migration pattern specific to AVS + Elastic SAN rather than a generic tutorial. |
| [Benchmarking performance](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-benchmarking) | integrations | 0.65 | Provides concrete, product-specific benchmarking procedures for Azure Elastic SAN using DiskSpd and fio on Windows and Linux VMs, including exact command patterns, parameter combinations, and how to drive Elastic SAN volumes to measure IOPS and throughput. These are detailed integration/usage patterns between Elastic SAN and specific benchmarking tools, beyond generic performance testing knowledge. |
| [Clustered applications](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-shared-volumes) | architecture-patterns | 0.65 | Covers pattern of sharing Elastic SAN volumes across multiple clients using cluster managers (WSFC, Pacemaker) and explains constraints (no managed SMB/NFS). This is a product-specific deployment/architecture pattern for clustered workloads. |
| [Networking](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-networking) | security | 0.65 | The page details Elastic SAN networking options (service endpoints, private endpoints, iSCSI) and how to restrict access via specific endpoints and subnets. This is product-specific security and access configuration guidance for Elastic SAN volumes, not just generic networking theory. |
| [Snapshots overview](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-snapshots-overview) | decision-making | 0.65 | Snapshots overview that covers instant access, background copy, capacity, billing, retention, and deletion behavior. These topics typically include product-specific rules, thresholds, and lifecycle behavior that inform decisions about snapshot usage and data protection strategies. |
| [Overview](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-networking) | architecture-patterns | 0.63 | Networking overview tied directly to QoS tiers and connection types (Direct Attach vs iSCSI) and when network configuration is required. This is a product-specific connectivity pattern that guides when to use each approach for different volume groups, which is architectural guidance unique to this service. |
| [Delete an Elastic SAN](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-delete) | configuration | 0.60 | Covers ordered deletion of connections, volumes, volume groups, and SAN. While procedural, it encodes product-specific dependencies and required steps to avoid issues, which are configuration/management details. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [What is Azure Elastic SAN?](https://learn.microsoft.com/en-us/azure/storage/elastic-san/elastic-san-introduction) | 0.20 | High-level introduction/overview of Azure Elastic SAN without detailed limits, configs, or error mappings. |
| [What is Azure Elastic SAN Next Generation?](https://learn.microsoft.com/en-us/azure/storage/elastic-san/next-generation-introduction) | - | Introduction/overview of Azure Elastic SAN Next Generation. Describes capabilities and high-level concepts without indicating specific limits, configuration parameters, or decision matrices. |
