---
generated_at: '2026-12-15'
category_descriptions:
  configuration: 'Configuring VM scale sets: templates, images, networking, zones,
    upgrades, autoscale, instance mix/protection, health/repairs, maintenance, and
    CLI/PowerShell/API management.'
  architecture-patterns: Designing VM scale sets for high availability and low latency
    using automatic zone balancing and proximity placement groups for optimal placement
    and resilience.
  decision-making: 'Guidance on choosing VM scale set architecture: Uniform vs Flexible,
    autoscale, zones, fault domains, upgrade modes, Spot vs standard, instance mix,
    sizing standby pools, and Hybrid Benefit.'
  security: Encrypting VMSS disks with ARM/CLI/PowerShell, configuring Key Vault and
    disk encryption extensions, applying security policies, and setting RBAC for VMSS
    standby pools.
  deployment: Creating VM scale sets from gallery images, migrating flexible sets
    to zonal deployments, and deploying/updating applications on existing scale sets
  troubleshooting: Diagnosing and fixing issues with VMSS instance mix, standby pools
    behavior, and autoscale (rules, scaling delays, capacity mismatches, and common
    error scenarios).
  best-practices: 'Designing resilient VM scale set deployments: handling create/delete
    failures, configuring safe rolling upgrades, and using MaxSurge to maximize uptime
    during updates.'
  limits-quotas: Limits, quotas, and behaviors for VM scale sets, including standby
    pool sizing/states, Spot instance constraints, placement group limits, and supported
    configurations.
  integrations: Using standby pool events with Log Analytics for monitoring, and configuring
    VM Scale Sets with Azure DSC extension for automated configuration management.
skill_description: Expert knowledge for Azure Virtual Machine Scale Sets development
  including troubleshooting, best practices, decision making, architecture & design
  patterns, limits & quotas, security, configuration, integrations & coding patterns,
  and deployment. Use when configuring autoscale, instance mix/standby pools, zone-aware
  placement, disk encryption, or VMSS APIs, and other Azure Virtual Machine Scale
  Sets related development tasks. Not for Azure Virtual Machines (use azure-virtual-machines),
  SQL Server on Azure Virtual Machines (use azure-sql-virtual-machines), Azure Kubernetes
  Service (AKS) (use azure-kubernetes-service), Azure Container Instances (use azure-container-instances).
use_when: Use when configuring autoscale, instance mix/standby pools, zone-aware placement,
  disk encryption, or VMSS APIs, and other Azure Virtual Machine Scale Sets related
  development tasks.
confusable_not_for: Not for Azure Virtual Machines (use azure-virtual-machines), SQL
  Server on Azure Virtual Machines (use azure-sql-virtual-machines), Azure Kubernetes
  Service (AKS) (use azure-kubernetes-service), Azure Container Instances (use azure-container-instances).
---
# Azure Virtual Machine Scale Sets Crawl Report

## Summary

- **Total Pages**: 96
- **Fetched**: 96
- **Fetch Failed**: 0
- **Classified**: 74
- **Unclassified**: 22

### Incremental Update
- **New Pages**: 0
- **Updated Pages**: 30
- **Unchanged**: 66
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-vm-scalesets/azure-vm-scalesets.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 1 | 1.0% |
| best-practices | 3 | 3.1% |
| configuration | 36 | 37.5% |
| decision-making | 14 | 14.6% |
| deployment | 3 | 3.1% |
| integrations | 2 | 2.1% |
| limits-quotas | 5 | 5.2% |
| security | 8 | 8.3% |
| troubleshooting | 2 | 2.1% |
| *(Unclassified)* | 22 | 22.9% |

## Changes

### Updated Pages

- [Use PowerShell](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/disk-encryption-powershell)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-20T23:05:00.000Z
- [Use the Azure CLI](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/disk-encryption-cli)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-20T23:05:00.000Z
- [Use Azure Resource Manager templates](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/disk-encryption-azure-resource-manager)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-20T23:05:00.000Z
- [Extension sequencing](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/disk-encryption-extension-sequencing)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-20T23:05:00.000Z
- [Azure Disk Encryption](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/disk-encryption-overview)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-20T23:05:00.000Z
- [Overview](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-25T08:00:00.000Z
- [API comparison](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/orchestration-modes-api-comparison)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-12-01T08:00:00.000Z
- [Overview](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-overview)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-10T08:00:00.000Z
- [Create a standby pool](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-create)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-11T08:00:00.000Z
- [Update or delete a standby pool](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-update-delete)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-11T23:04:00.000Z
- [Use spot instances (Preview)](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-spot-instances)
  - Updated: 2026-05-26T22:10:00.000Z → 2026-11-09T08:00:00.000Z
- [Get pool and instance details](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-get-details)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-11T23:04:00.000Z
- [Utilize predictive pooling (Preview)](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-prediction-results)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-11T07:03:00.000Z
- [Understand standby pool health](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-health-state)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-11T08:00:00.000Z
- [Configure monitoring and alerts](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-monitor-pool-events)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-11T08:00:00.000Z
- [Frequently asked questions](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-faq)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-11T08:00:00.000Z
- [Working with large uniform scale sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-placement-groups)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-24T08:00:00.000Z
- [Availability zone options](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-use-availability-zones)
  - Updated: 2026-09-09T22:03:00.000Z → 2026-11-11T23:04:00.000Z
- [Customer-selected availability zones](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-configure-customer-selected-zones)
  - Updated: 2026-09-09T22:03:00.000Z → 2026-11-11T23:04:00.000Z
- [Resilient create and delete (Preview)](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/resilient-vm-create-delete)
  - Updated: 2026-05-19T08:00:00.000Z → 2026-11-18T08:00:00.000Z
- *...and 10 more*

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Configure service permissions](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-configure-permissions) | security | 0.90 | Focuses on RBAC roles and permissions required for standby pools; includes specific role names and scope requirements, which are product-specific security settings. |
| [Troubleshoot autoscale](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-troubleshoot) | troubleshooting | 0.90 | Explicit troubleshooting article organized around autoscale not triggering; maps symptoms to causes and resolutions, likely with specific diagnostics and messages. |
| [Networking for scale sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-networking) | configuration | 0.85 | Describes advanced networking properties (load balancer defaults, existing VNet, NIC configs) with ARM/CLI specifics; includes concrete configuration parameters and patterns unique to VMSS networking. |
| [Extension sequencing](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/disk-encryption-extension-sequencing) | security | 0.80 | Focuses on extension sequencing for Azure Disk Encryption with VM Scale Sets, including ordering and interaction of VM extensions. This is a product-specific security and configuration nuance that goes beyond generic encryption knowledge. |
| [Key vault for Azure Disk Encryption](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/disk-encryption-key-vault) | security | 0.80 | Details how to configure Azure Key Vault (access policies, permissions, settings) specifically for ADE with VMSS; includes RBAC/permissions and security configuration parameters. |
| [Scaling Profile](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-scaling-profile) | configuration | 0.80 | Describes the scaling profile/template properties (image, size, network, etc.) used when adding instances; product-specific configuration schema. |
| [Terminate notifications](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-terminate-notification) | configuration | 0.80 | Defines terminate event in Scheduled Events, delay timeout configuration, and behavior; concrete configuration with timing semantics. |
| [Working with large uniform scale sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-placement-groups) | limits-quotas | 0.78 | Summary explicitly mentions capacity up to 1,000 VMs and defines large scale sets (>100 VMs) tied to singlePlacementGroup=False, indicating product-specific numeric limits and configuration-dependent thresholds. |
| [Application Health extension](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-health-extension) | configuration | 0.75 | Details extension settings and how health signals drive rolling upgrades and automatic repairs; product-specific health configuration. |
| [Frequently asked questions](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-faq) | limits-quotas | 0.75 | FAQ pages for a specific Azure feature typically enumerate supported scenarios, regions, VM types, orchestration modes, and explicit constraints (for example, only supported on certain VM Scale Sets types). These are concrete product limits and behaviors that fit the limits-quotas category. |
| [Scale-In Policy](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-scale-in-policy) | configuration | 0.75 | Explains three scale-in configuration options and how they affect which VMs are removed; includes specific policy names and settings. |
| [Spot Priority Mix](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/spot-priority-mix) | decision-making | 0.75 | Guides how and when to mix Spot and standard VMs in one scale set to balance availability and cost; scenario-based recommendations. |
| [Use an existing virtual network](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-mvss-existing-vnet) | configuration | 0.75 | Shows how to modify VMSS ARM templates to reference existing VNets, including specific template properties and structures; this is detailed configuration guidance. |
| [Customer-selected availability zones](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-configure-customer-selected-zones) | configuration | 0.72 | Describes using the zones property for zonal vs zone-spanning deployments, which is a product-specific configuration setting with distinct allowed values and behaviors. |
| [Specialized image version](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/instance-specialized-image-version) | configuration | 0.72 | Describes creating scale sets from specialized image versions, including constraints (e.g., not from images shared by another tenant in Flexible mode) and behavior (VMs retain original computer names), which are product-specific configuration details and edge cases. |
| [Migrate to Flexible Orchestration](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/flexible-virtual-machine-scale-sets-migration-resources) | decision-making | 0.71 | Described as covering migration considerations when switching to Flexible orchestration; this is product-specific guidance on migration paths and trade-offs, fitting decision-making around deployment models. |
| [API comparison](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/orchestration-modes-api-comparison) | decision-making | 0.70 | Provides a detailed comparison of API differences between Uniform and Flexible orchestration modes, guiding users on how each mode behaves and is used. This supports technology selection and migration decisions with product-specific criteria. |
| [Automatic instance repairs](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-instance-repairs) | configuration | 0.70 | Defines automatic repair policy options and actions (delete, reimage, restart) tied to health probes; product-specific configuration behavior. |
| [Automatic zone placement (Preview)](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-zone-placement) | configuration | 0.70 | The page describes how to configure automatic zone placement, including placement requirements and supported orchestration modes. This is detailed, product-specific configuration of a preview feature, aligning with the configuration sub-skill. |
| [Azure Disk Encryption](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/disk-encryption-overview) | security | 0.70 | Provides detailed instructions and prerequisites for enabling Azure Disk Encryption on VM Scale Sets, including Azure-specific configuration steps and resource requirements. These are concrete security configuration details, not just conceptual overview. |
| [Azure Spot Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/use-spot) | decision-making | 0.70 | Covers when to use Spot VMs, eviction behavior, and introduces Spot Plus tier; such pages typically include trade-offs and scenario guidance for cost vs reliability, which is product-specific decision-making rather than generic overview. |
| [Configure rolling upgrade policy](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-configure-rolling-upgrades) | best-practices | 0.70 | Recommends rolling upgrades as safest for production, with batch behavior and availability guarantees; product-specific operational guidance. |
| [Create a scale set with instance mix](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/instance-mix-create) | configuration | 0.70 | Shows how to define multiple VM sizes and allocation strategies; includes specific configuration fields and allowed values for instance mix. |
| [Custom metrics for rolling upgrades](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-rolling-upgrade-custom-metrics) | configuration | 0.70 | Describes specific custom metric signals and how they control upgrade ordering and skipping instances; detailed configuration semantics. |
| [Extension sequencing on scale sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-extension-sequencing) | configuration | 0.70 | Describes extension sequencing order, dependencies, and conflicts; configuration semantics unique to VM extensions on scale sets. |
| [FAQs and troubleshooting](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/instance-mix-faq-troubleshooting) | troubleshooting | 0.70 | FAQ plus troubleshooting for instance mix; likely includes specific error scenarios, causes, and resolutions unique to instance mix behavior. |
| [Instance protection](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-instance-protection) | configuration | 0.70 | Describes product-specific instance protection flags and behaviors for scale-in and upgrade operations; these are concrete configuration semantics unique to VM Scale Sets rather than generic concepts. |
| [Monitor automatic repairs service state](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/alert-rules-automatic-repairs-service-state) | configuration | 0.70 | Shows how to configure Azure Monitor alert rules on a specific property (ServiceState) for automatic repairs; product-specific monitoring configuration. |
| [Orchestration modes](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes) | decision-making | 0.70 | The page explains Azure Virtual Machine Scale Sets Flexible vs Uniform orchestration modes with product-specific guidance on when to use each, trade-offs around instance management, upgrades, and compatibility with features. This is concrete decision guidance rather than a generic overview, helping users select the right mode for their scenario. |
| [Overview](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/instance-mix-overview) | decision-making | 0.70 | Explains instance mix feature, allocation strategies, and when to use multiple VM sizes for cost and provisioning optimization; supports deployment design decisions. |
| [Overview](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-overview) | limits-quotas | 0.70 | Overview of standby pools for VM Scale Sets that likely includes concrete sizing guidance, supported VM states, pricing behaviors, and explicit limitations unique to this feature. These implementation-specific limits and behaviors are not generally known from training and fit the limits-quotas category better than generic concepts. |
| [Overview](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade) | configuration | 0.70 | Describes how to enable and configure automatic OS image upgrades on VM Scale Sets, including feature characteristics and requirements. Contains product-specific configuration behavior and constraints rather than generic update concepts. |
| [Overview](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-upgrade-policy) | decision-making | 0.70 | Compares automatic, manual, and rolling upgrade modes with impact on uptime; helps select the right mode for scenarios. |
| [Policy definitions](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/policy-reference) | security | 0.70 | Lists built-in Azure Policy definitions for VMSS with policy names and links; these are security/compliance controls and configuration artifacts specific to the service. |
| [Rolling upgrades with MaxSurge](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-maxsurge) | best-practices | 0.70 | Explains MaxSurge behavior (creating extra instances before deleting old ones) as a pattern to maximize service availability during upgrades. |
| [Scale Set FAQ](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-faq) | limits-quotas | 0.70 | FAQ pages for Azure VM Scale Sets typically include concrete numeric constraints (for example, maximum number of instances per scale set, limits on placement groups, upgrade batch sizes, or default timeouts) and other precise behavioral details that are not obvious from general training data. These are expert, product-specific details that map best to limits-quotas. |
| [Spot Placement Score](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/spot-placement-score) | decision-making | 0.70 | Provides a product-specific scoring mechanism with categories (High/Medium/Low) to choose regions/sizes for Spot deployments; supports deployment decision-making. |
| [Understand instance IDs](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-instance-ids) | configuration | 0.70 | Explains how instance IDs are assigned and used in APIs and naming; product-specific identity semantics. |
| [Understand standby pool health](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-health-state) | configuration | 0.70 | Describes the Standby Pool runtime view API and how to retrieve health state, instance counts, provisioning state, and health status. This implies specific API endpoints, fields, and status values that are product-specific configuration/metadata details not generally known from training. |
| [Update instance mix settings](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/instance-mix-update) | configuration | 0.70 | Explains how to change VM sizes and allocation strategies; involves specific configuration parameters and their effects. |
| [Use Azure PowerShell](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-manage-powershell) | configuration | 0.70 | Lists PowerShell cmdlets for managing scale sets, including specific operations and parameters unique to this service, which is configuration/management expertise. |
| [Use Azure Resource Manager templates](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/disk-encryption-azure-resource-manager) | security | 0.70 | Shows how to configure Azure Disk Encryption via Azure Resource Manager templates for VM Scale Sets, including template properties and structure specific to this feature. These ARM configuration details are product-specific security settings. |
| [Use PowerShell](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/disk-encryption-powershell) | security | 0.70 | PowerShell-based how-to for Azure Disk Encryption on VM Scale Sets, with product-specific parameters and sequencing details for encrypting OS and data disks. Contains concrete, Azure-specific security configuration steps rather than just conceptual guidance. |
| [Use data disks with scale sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-attached-disks) | configuration | 0.70 | Describes how to attach and configure data disks for VMSS, including ARM/CLI specifics and constraints; these are product-specific configuration patterns beyond generic VM disk concepts. |
| [Use spot instances (Preview)](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-spot-instances) | limits-quotas | 0.70 | Spot Instances with standby pools have specific supported VM states and behavioral constraints. The article explicitly calls out 'specific considerations and limitations' and details about supported VM states and their behavior, which are product-specific limits and operational rules not generally known from training. |
| [Use the Azure CLI](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/disk-encryption-cli) | security | 0.70 | CLI-based how-to for Azure Disk Encryption on VM Scale Sets, including specific command parameters and Azure resource interactions for secure disk encryption. Provides product-specific security configuration details beyond generic encryption concepts. |
| [Use the Azure CLI](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-manage-cli) | configuration | 0.70 | Provides common CLI commands for lifecycle management (start/stop, change capacity), which are product-specific operations and parameters, not generic scripting advice. |
| [Using DSC and scale sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-dsc) | integrations | 0.70 | Shows how to configure the DSC extension with scale sets, including extension settings and behavior; a concrete integration pattern. |
| [Utilize predictive pooling (Preview)](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-prediction-results) | decision-making | 0.70 | Prediction results for standby pools are used to estimate demand and decide pool size. Such content typically includes guidance on interpreting forecasts, thresholds, and how to adjust capacity based on metrics, which supports concrete decision-making about sizing rather than just conceptual description. |
| [Zone balancing in virtual machine scale sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-zone-balancing) | configuration | 0.70 | Explains balanced vs unbalanced modes and rebalancing behavior, which are specific configuration modes and operational semantics for this service. |
| [Manage fault domains](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-manage-fault-domains) | decision-making | 0.69 | Explains choosing the number of fault domains and notes that options vary by orchestration mode; this is product-specific guidance on how to configure fault domains for resiliency, a decision-making aid rather than a generic concept. |
| [Availability zone options](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-use-availability-zones) | decision-making | 0.68 | Content is about choosing between customer-selected zones, automatic placement, and regional deployment; although the summary is truncated, this type of page typically includes scenario-based guidance and criteria for selecting each option, which is product-specific decision-making. |
| [Custom image templates](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-mvss-custom-image) | configuration | 0.68 | Shows how to modify a basic scale set template to deploy from a custom image, implying specific template properties and configuration patterns unique to Azure scale sets. |
| [Migrate from regional to zonal scale sets (Preview)](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/migrate-scale-set-flex-to-availability-zones) | deployment | 0.68 | Page gives a prescriptive, product-specific migration procedure from regional (non-zonal) flexible VM scale sets to zonal scale sets while preserving VM state. This is specialized deployment/migration guidance for Azure VMSS, including constraints tied to preview functionality, and fits best under deployment as a migration/upgrade path rather than generic how-to content. |
| [Deploy your application](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-deploy-app) | deployment | 0.67 | Covers building custom images, running install scripts, and managing app/OS updates across a scale set, which are product-specific deployment and update patterns beyond basic commands. |
| [Proximity placement groups](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/proximity-placement-groups) | configuration | 0.66 | Shows how to create proximity placement groups and deploy scale sets into them using PowerShell, which involves specific configuration properties and commands unique to this Azure feature. |
| [Automatic zone balance](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/auto-zone-balance-overview) | architecture-patterns | 0.65 | Describes a product-specific resiliency/placement pattern (automatic zone balance) for Azure Virtual Machine Scale Sets, including how it behaves, when it should and should not be used (for zone resiliency but not zone-down recovery), and how it mitigates capacity and scaling-related zone imbalance. This is detailed, service-specific behavior that goes beyond generic concepts and helps make architecture decisions about zone-resilient deployments. |
| [Changing the upgrade policy mode](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-change-upgrade-policy) | configuration | 0.65 | Explains how to modify upgrade policy after deployment via portal and APIs; specific configuration operations. |
| [Configure monitoring and alerts](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-monitor-pool-events) | integrations | 0.65 | Explains how to connect standby pools to Log Analytics, track metrics, analyze trends, and set alerts. This likely includes specific diagnostic settings, event schemas, and workspace configuration parameters, which are product-specific integration details beyond generic monitoring concepts. |
| [Create with ARM template](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/flexible-virtual-machine-scale-sets-rest-api) | configuration | 0.65 | ARM template article typically includes schema, property names, and allowed values for VMSS resources, which are product-specific configuration parameters. |
| [Design considerations](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-design-overview) | decision-making | 0.65 | Design considerations article comparing scale set features with standalone VMs to guide architecture choices; likely includes scenario-based recommendations and trade-offs. |
| [Generalized image version](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/instance-generalized-image-version) | deployment | 0.65 | Describes how to deploy scale sets from generalized images in Azure Compute Gallery; product-specific deployment pattern. |
| [Get pool and instance details](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-get-details) | configuration | 0.65 | Focuses on how to get detailed information about standby pools and instances. Likely includes API shapes, property names, and specific fields returned (instance counts, states, IDs), which are product-specific configuration/metadata details rather than generic concepts. |
| [Hybrid benefit for Uniform Scale Sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/azure-hybrid-benefit-linux) | decision-making | 0.65 | Explains when and how to use Hybrid Benefit for RHEL/SLES scale sets to reduce cost; product-specific licensing and pricing behavior. |
| [Overview](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-autoscale-overview) | decision-making | 0.65 | Overview of autoscale modes and metrics with guidance on which metrics/actions to use; helps choose between autoscale approaches for different scenarios. |
| [Overview](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-maintenance-notifications) | configuration | 0.65 | Maintenance behavior for VMSS (pause behavior, self-service maintenance flows, portal/CLI options) is product-specific operational detail not generally known; page likely includes concrete steps and options for configuring and acting on maintenance notifications, which fits configuration better than other categories. |
| [Reimage a virtual machine](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-reimage-virtual-machine) | configuration | 0.65 | Clarifies what changes require reimage and how reimage replaces OS disk while preserving instance; specific operational semantics. |
| [Scale set templates](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-mvss-start) | configuration | 0.65 | Covers template schema and properties specific to scale sets; configuration parameters and structure are product-specific. |
| [Setting the upgrade policy mode](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-set-upgrade-policy) | configuration | 0.65 | Details how to configure the upgradePolicy setting, including default (manual) and portal/CLI options; product-specific configuration. |
| [View instance mix settings](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/instance-mix-view) | configuration | 0.65 | Details how to view instance mix settings, including VM sizes and allocation strategy; focuses on reading product-specific configuration state. |
| [Resilient create and delete (Preview)](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/resilient-vm-create-delete) | best-practices | 0.64 | Explains a feature that retries failed VM create/delete operations and provisioning timeout errors; this is actionable, product-specific guidance on improving reliability with a particular configuration/feature, beyond generic theory. |
| [Modify a scale set](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-upgrade-scale-set) | configuration | 0.63 | Focuses on how to change scale set and application configurations using REST, PowerShell, and CLI, which implies detailed product-specific parameters and operations beyond generic deployment steps. |
| [Autoscale using guest metrics](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-mvss-guest-based-autoscale-linux) | configuration | 0.60 | Describes using guest metrics with diagnostics extension in templates; includes product-specific extension settings and metric configuration parameters. |
| [Performing manual upgrades](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-perform-manual-upgrades) | configuration | 0.60 | Shows how manual upgrade mode works and how to trigger upgrades per instance; product-specific operational steps and behavior. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Azure CLI](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/tutorial-autoscale-cli) | 0.45 | Autoscale tutorial via CLI; shows how to set rules but not a comprehensive limits table or decision matrix; more of a guided example. |
| [Azure CLI](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/tutorial-use-disks-cli) | 0.45 | Disk tutorial via CLI; discusses choosing disk size conceptually and shows commands, but not a structured configuration or limits reference. |
| [Azure PowerShell](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/tutorial-use-disks-powershell) | 0.45 | Disk tutorial via PowerShell; similar to CLI version, focused on example operations rather than exhaustive configuration or quotas. |
| [Configure autoscale](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-autoscale-portal) | 0.45 | Portal how-to for autoscale rules; focuses on UI steps and example thresholds, not a structured reference of limits or patterns. |
| [Using custom script extension - Linux](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/tutorial-install-apps-cli) | 0.45 | Tutorial on installing apps with Custom Script Extension via CLI; mostly example usage, not a full configuration or troubleshooting reference. |
| [Using custom script extension - Windows](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/tutorial-install-apps-powershell) | 0.45 | PowerShell version of installing apps tutorial; similar example-driven content without structured expert knowledge. |
| [Azure CLI](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/tutorial-use-custom-image-cli) | 0.40 | Tutorial on using custom images via CLI; procedural steps, not a configuration catalog or decision matrix. |
| [Azure PowerShell](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/tutorial-use-custom-image-powershell) | 0.40 | Tutorial on using custom images via PowerShell; similar procedural content without expert-only configuration or limits. |
| [Azure CLI](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/tutorial-modify-scale-sets-cli) | 0.35 | CLI article on modifying a scale set; focused on example updates, not exhaustive configuration or expert-only constraints. |
| [Azure PowerShell](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/tutorial-create-and-manage-powershell) | 0.35 | PowerShell tutorial for create/manage; procedural guidance without detailed config tables or error-code-based troubleshooting. |
| [Azure PowerShell](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/tutorial-modify-scale-sets-powershell) | 0.35 | PowerShell article on modifying a scale set; similar to CLI version, mainly example commands without deep config or limits. |
| [Attach VMs to a scale set](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-attach-detach-vm) | 0.30 | Appears to be a how-to attach/detach VM tutorial without detailed config tables, limits, or error mappings. |
| [Create a standby pool](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-create) | 0.30 | Step-by-step creation tutorial for standby pools; typically focuses on how to create a resource rather than listing detailed configuration tables, limits, or product-specific edge cases. The summary does not indicate specific quotas, error codes, or advanced configuration parameters. |
| [Create in the Azure portal](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/flexible-virtual-machine-scale-sets-portal) | 0.30 | Step-by-step portal tutorial for creating a scale set; no configuration matrices, limits, or deep product-specific patterns. |
| [Create with Azure PowerShell](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/flexible-virtual-machine-scale-sets-powershell) | 0.30 | PowerShell tutorial for creating a scale set; focuses on basic creation steps, not on limits, troubleshooting, or advanced configuration matrices. |
| [Create with Bicep](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/quick-create-bicep-windows) | 0.30 | Quickstart using Bicep to create a scale set; primarily a deployment example, not a catalog of configuration options or limits. |
| [Enable a scale set with automatic zone balance](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/auto-zone-balance-enable) | 0.30 | Appears to be a how-to guide for enabling the feature, likely focused on step-by-step instructions rather than detailed configuration matrices, limits, or product-specific troubleshooting. From the summary, it does not clearly expose configuration tables, parameters, or error mappings that would qualify as expert knowledge under the defined categories. |
| [Update or delete a standby pool](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/standby-pools-update-delete) | 0.30 | Update/delete tutorial for standby pools; mainly operational steps (adjust capacity, instance state, delete pool). The summary does not suggest detailed limits, configuration matrices, or troubleshooting content beyond standard operations. |
| [Azure CLI](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/tutorial-create-and-manage-cli) | 0.20 | Tutorial for creating and managing a VM Scale Set with Azure CLI is primarily step-by-step guidance and basic management operations. It is unlikely to contain structured limits tables, configuration matrices, or other expert-only reference data; instead it focuses on how to run commands, which is generic tutorial content. |
| [Create with the Azure CLI](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/flexible-virtual-machine-scale-sets-cli) | 0.20 | CLI-based how-to for creating a flexible VM scale set; primarily a step-by-step tutorial without configuration tables, limits, quotas, error-code troubleshooting, or product-specific best-practice guidance beyond generic commands. |
| [Support and troubleshooting](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/vmss-support-help) | 0.20 | Support/help options page; primarily navigational and informational about where to get help, without technical configuration, limits, or troubleshooting details. |
| [What are Virtual Machine Scale Sets?](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview) | 0.20 | High-level overview of Virtual Machine Scale Sets; benefits and basic concepts, no detailed limits, configs, or error mappings. |
