---
generated_at: '2026-12-15'
category_descriptions:
  configuration: How to set up Application Network with AKS (including private clusters),
    and configure its logging and metrics in Azure Monitor for monitoring and analysis.
  architecture-patterns: Patterns and guidance for networking across multiple AKS
    clusters, including connectivity models, routing, security, and configuration
    for multi-cluster Kubernetes deployments on Azure.
  security: Configuring security for Azure Kubernetes Application Network, including
    network isolation, policies, access controls, and best practices for securing
    app network traffic.
  decision-making: Guidance on choosing compatible Azure Kubernetes Application Network
    versions, including version matrices, upgrade paths, and interoperability considerations.
  best-practices: Guidance on traffic management patterns in Azure Application Network,
    including routing strategies, load balancing, failover, and performance optimization
    for distributed apps.
skill_description: Expert knowledge for Azure Application Network development including
  best practices, decision making, architecture & design patterns, security, and configuration.
  Use when configuring AKS app networks, Azure Monitor logs/metrics, multi-cluster
  routing, network policies, or upgrades, and other Azure Application Network related
  development tasks. Not for Azure Virtual Network (use azure-virtual-network), Azure
  Virtual Network Manager (use azure-virtual-network-manager), Azure Networking (use
  azure-networking), Azure Application Gateway (use azure-application-gateway).
use_when: Use when configuring AKS app networks, Azure Monitor logs/metrics, multi-cluster
  routing, network policies, or upgrades, and other Azure Application Network related
  development tasks.
confusable_not_for: Not for Azure Virtual Network (use azure-virtual-network), Azure
  Virtual Network Manager (use azure-virtual-network-manager), Azure Networking (use
  azure-networking), Azure Application Gateway (use azure-application-gateway).
---
# Azure Application Network Crawl Report

## Summary

- **Total Pages**: 13
- **Fetched**: 13
- **Fetch Failed**: 0
- **Classified**: 8
- **Unclassified**: 5

### Incremental Update
- **New Pages**: 0
- **Updated Pages**: 2
- **Unchanged**: 11
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-application-network/azure-application-network.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 1 | 7.7% |
| best-practices | 1 | 7.7% |
| configuration | 4 | 30.8% |
| decision-making | 1 | 7.7% |
| security | 1 | 7.7% |
| *(Unclassified)* | 5 | 38.5% |

## Changes

### Updated Pages

- [Create an Azure Kubernetes Application Network](https://learn.microsoft.com/en-us/azure/application-network/get-started)
  - Updated: 2026-11-04T07:04:00.000Z → 2026-11-24T23:14:00.000Z
- [Overview](https://learn.microsoft.com/en-us/azure/application-network/security)
  - Updated: 2026-11-04T23:06:00.000Z → 2026-11-24T23:14:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Overview](https://learn.microsoft.com/en-us/azure/application-network/security) | security | 0.80 | The security overview for this specific preview feature likely contains product-specific security mechanisms (mTLS, workload identities, certificate management, authorization policies) with concrete configuration details and possibly role/identity settings. This is specialized security configuration knowledge for Azure Kubernetes Application Network rather than generic security concepts. |
| [Configure and view logs](https://learn.microsoft.com/en-us/azure/application-network/logs) | configuration | 0.70 | Describes enabling and viewing data/control plane logs via Container Insights and diagnostic settings. This involves product-specific logging categories, diagnostic settings, and workspace configuration parameters, which are configuration-focused expert details. |
| [Configure and view metrics](https://learn.microsoft.com/en-us/azure/application-network/metrics) | configuration | 0.70 | Explains how to configure and view metrics for workloads and Application Network components. This typically includes specific Azure Monitor settings, metric names, and configuration options unique to this service, fitting the configuration sub-skill. |
| [Connect private AKS clusters](https://learn.microsoft.com/en-us/azure/application-network/private-connectivity) | configuration | 0.70 | Covers eligibility requirements, subnet options, and onboarding steps for private AKS clusters. These are product-specific configuration constraints and settings (subnet types, required network setup) that go beyond generic AKS networking knowledge. |
| [Create an Azure Kubernetes Application Network](https://learn.microsoft.com/en-us/azure/application-network/get-started) | configuration | 0.70 | A get-started article for a niche preview feature typically includes product-specific configuration steps and parameters (creating the Application Network resource, connecting AKS clusters as members, and managing resources). These are unlikely to be fully known from training data and map best to configuration, not just conceptual overview. |
| [Supported versions](https://learn.microsoft.com/en-us/azure/application-network/supported-versions) | decision-making | 0.68 | Page documents specific supported Azure Kubernetes Application Network versions and their compatible AKS versions by region, which is expert, product-specific guidance used to decide which version to deploy. This aligns with decision-making because it helps choose version combinations based on compatibility matrices rather than just listing conceptual information. |
| [Configure multi-cluster connectivity](https://learn.microsoft.com/en-us/azure/application-network/multi-cluster-connectivity) | architecture-patterns | 0.60 | The article focuses on choosing multi-cluster topologies, configuring network names and gateway visibility, and verifying connectivity. This is pattern-oriented guidance specific to Azure Kubernetes Application Network, describing when and how to use particular connectivity patterns across clusters. |
| [Traffic management use cases](https://learn.microsoft.com/en-us/azure/application-network/traffic-management-use-cases) | best-practices | 0.60 | Describes concrete traffic management use cases using Istio ambient mode and Kubernetes Gateway API, including L4/L7 authorization, JWT claim-based routing, traffic shifting, and fault injection. These are actionable, product-specific patterns and recommended ways to implement traffic control across AKS clusters. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Manage upgrades](https://learn.microsoft.com/en-us/azure/application-network/upgrades) | 0.50 | Upgrade configuration article likely explains self-managed vs fully-managed modes and how to initiate/rollback upgrades, but summary does not indicate presence of numeric limits, detailed config parameter tables, or tier-specific constraints beyond generic workflow guidance. |
| [Use planned maintenance to schedule upgrades](https://learn.microsoft.com/en-us/azure/application-network/planned-maintenance) | 0.50 | Planned maintenance scheduling article appears to be a procedural guide for scheduling component upgrades; summary does not show specific maintenance windows, constraints by tier, or configuration tables with allowed values. |
| [Overview](https://learn.microsoft.com/en-us/azure/application-network/observability) | 0.40 | Observability overview likely lists supported metrics/logs and workspace options at a high level. The summary does not indicate detailed metric tables, configuration parameters, or log locations; appears more conceptual than configuration-focused. |
| [Architecture overview](https://learn.microsoft.com/en-us/azure/application-network/architecture) | 0.30 | Architecture article appears to describe management/control/data planes conceptually; summary does not indicate product-specific thresholds, limits, or decision matrices, so it’s primarily conceptual architecture. |
| [What is Azure Kubernetes Application Network?](https://learn.microsoft.com/en-us/azure/application-network/overview) | 0.20 | High-level overview of Azure Kubernetes Application Network; summary suggests conceptual description of the service and preview disclaimers without specific limits, configs, error codes, or decision matrices. |
