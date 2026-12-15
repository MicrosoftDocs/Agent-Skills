---
generated_at: '2026-12-15'
category_descriptions:
  limits-quotas: 'Limits, quotas, and capacity planning for NAT Gateway: SKU differences
    (Standard vs StandardV2), SNAT port limits, outbound behavior, and sizing with
    Azure Firewall.'
  troubleshooting: Using NAT Gateway flow logs to monitor traffic, detect connectivity
    issues, analyze failures, and troubleshoot network/NAT behavior in Azure.
  configuration: Configuring NAT Gateway V2 resources, flow logs, metrics, and alerts,
    plus deployment via ARM/Bicep/Terraform and monitoring with diagnostic logs and
    performance metrics.
  architecture-patterns: Designing VNETs with NAT Gateway, choosing patterns for outbound
    connectivity, and scaling/combining NAT Gateway with Azure Firewall for secure,
    high-throughput egress traffic.
  best-practices: Guidance on reducing SNAT port exhaustion and optimizing outbound
    connectivity patterns when using Azure NAT Gateway.
  decision-making: Guidance on when and how to move from NAT Gateway Standard to StandardV2,
    including feature differences, migration steps, and considerations for existing
    deployments.
  deployment: 'Guides for deploying and updating NAT Gateway: migrating Standard→StandardV2,
    redeploying after cross-region moves, and rerouting VM outbound traffic from public
    IPs to NAT Gateway.'
  security: 'Security best practices for NAT Gateway: hardening configuration, controlling
    outbound access, integrating with NSGs/firewalls, monitoring, and protecting against
    common network threats.'
skill_description: Expert knowledge for Azure NAT Gateway development including troubleshooting,
  best practices, decision making, architecture & design patterns, limits & quotas,
  security, configuration, and deployment. Use when sizing SNAT ports, using flow
  logs, configuring StandardV2, integrating Azure Firewall, or migrating SKUs, and
  other Azure NAT Gateway related development tasks. Not for Azure Load Balancer (use
  azure-load-balancer), Azure Virtual Network (use azure-virtual-network), Azure Virtual
  Network Manager (use azure-virtual-network-manager), Azure VPN Gateway (use azure-vpn-gateway).
use_when: Use when sizing SNAT ports, using flow logs, configuring StandardV2, integrating
  Azure Firewall, or migrating SKUs, and other Azure NAT Gateway related development
  tasks.
confusable_not_for: Not for Azure Load Balancer (use azure-load-balancer), Azure Virtual
  Network (use azure-virtual-network), Azure Virtual Network Manager (use azure-virtual-network-manager),
  Azure VPN Gateway (use azure-vpn-gateway).
---
# Azure NAT Gateway Crawl Report

## Summary

- **Total Pages**: 25
- **Fetched**: 25
- **Fetch Failed**: 0
- **Classified**: 15
- **Unclassified**: 10

### Incremental Update
- **New Pages**: 0
- **Updated Pages**: 6
- **Unchanged**: 19
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-nat-gateway/azure-nat-gateway.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 1 | 4.0% |
| best-practices | 1 | 4.0% |
| configuration | 5 | 20.0% |
| decision-making | 1 | 4.0% |
| deployment | 2 | 8.0% |
| limits-quotas | 3 | 12.0% |
| security | 1 | 4.0% |
| troubleshooting | 1 | 4.0% |
| *(Unclassified)* | 10 | 40.0% |

## Changes

### Updated Pages

- [What is Azure NAT Gateway?](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview)
  - Updated: 2026-08-31T08:00:00.000Z → 2026-10-29T08:00:00.000Z
- [NAT gateway resource](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-resource)
  - Updated: 2026-10-13T22:18:00.000Z → 2026-10-29T08:00:00.000Z
- [Azure NAT Gateway SKUs](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-sku)
  - Updated: 2026-09-24T22:17:00.000Z → 2026-11-17T20:56:00.000Z
- [Migrate Azure NAT Gateway to Standard V2](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-v2-migrate)
  - Updated: 2026-08-11T08:00:00.000Z → 2026-10-29T08:00:00.000Z
- [Secure NAT Gateway deployment](https://learn.microsoft.com/en-us/azure/nat-gateway/secure-nat-gateway)
  - Updated: 2026-06-05T11:44:00.000Z → 2026-11-17T20:56:00.000Z
- [FAQ](https://learn.microsoft.com/en-us/azure/nat-gateway/faq)
  - Updated: 2026-10-12T22:13:00.000Z → 2026-11-17T20:56:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Azure NAT Gateway SKUs](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-sku) | limits-quotas | 0.85 | SKU comparison article is expected to include data-processing limits, capacity differences, and possibly per-SKU constraints in table form, which are specific numeric limits not generally known. |
| [Migrate Azure NAT Gateway to Standard V2](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-v2-migrate) | decision-making | 0.80 | Provides migration guidance and recommendations on when to use StandardV2 for production workloads, including constraints like lack of in-place migration and steps to move subnets—supporting SKU selection and migration decisions. |
| [Secure NAT Gateway deployment](https://learn.microsoft.com/en-us/azure/nat-gateway/secure-nat-gateway) | security | 0.80 | Focused on securing NAT Gateway deployments with product-specific security recommendations and patterns beyond generic security concepts. |
| [Use a NAT gateway with Azure Firewall](https://learn.microsoft.com/en-us/azure/nat-gateway/tutorial-hub-spoke-nat-firewall) | limits-quotas | 0.75 | Contains specific numeric limits and quotas: 2,496 SNAT ports per public IP address per backend VMSS instance and up to 250 public IP addresses on Azure Firewall, plus a product-specific constraint that public IP prefixes cannot be attached directly. These are detailed, product-specific limits not generally known from training. |
| [NAT gateway design guidance](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-design) | architecture-patterns | 0.72 | The page provides product-specific design considerations for Azure NAT Gateway in virtual networks, including when to use particular patterns (for example, per-subnet vs shared gateways, outbound connectivity strategies, and multi-region designs). It goes beyond conceptual overview and gives concrete guidance on choosing patterns and configurations unique to NAT Gateway, but does not primarily focus on numeric limits/quotas or troubleshooting. |
| [NAT gateway resource](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-resource) | configuration | 0.70 | Describes key components and how to configure a NAT gateway resource via portal/CLI/PowerShell/ARM; likely includes resource-specific settings and parameters beyond generic knowledge. |
| [SNAT with NAT gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-snat) | best-practices | 0.70 | Discusses SNAT options and considerations, likely including port allocation behavior and guidance on efficient outbound connection design; product-specific best practices and gotchas. |
| [Create and configure a NAT gateway after a region move](https://learn.microsoft.com/en-us/azure/nat-gateway/region-move-nat-gateway) | deployment | 0.65 | Covers constraints that NAT gateways cannot be moved between regions and describes the required deployment pattern after using Azure Resource Mover; this is product-specific deployment behavior and requirements. |
| [FAQ](https://learn.microsoft.com/en-us/azure/nat-gateway/faq) | limits-quotas | 0.65 | Service FAQs typically include concrete answers about connection limits, port allocation behavior, supported scenarios, and other detailed constraints that qualify as expert knowledge; most aligned with limits/quotas among the given types. |
| [Manage Standard V2 NAT gateway flow logs](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-flow-logs) | configuration | 0.65 | Describes the specific Azure Monitor resource log category name (NatGatewayFlowlogsV1) and how to enable it via Diagnostic Settings, which is a product-specific configuration detail. |
| [Metrics and alerts](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-metrics) | configuration | 0.65 | Details available metrics and diagnostic capabilities for NAT Gateway; likely includes metric names, dimensions, and usage guidance, which are configuration/monitoring specifics. |
| [Use deployment templates to create a StandardV2 NAT gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/quickstart-create-nat-gateway-v2-templates) | configuration | 0.65 | Template-based quickstart necessarily includes resource definitions and parameter names/values for NAT gateway, VNet, subnet, and VM; these ARM/Bicep/Terraform schema details are product-specific configuration knowledge. |
| [Migrate a virtual machine public IP address](https://learn.microsoft.com/en-us/azure/nat-gateway/tutorial-migrate-ilip-nat) | deployment | 0.60 | Shows how to migrate from a VM’s direct public IP to NAT Gateway while reusing the IP; product-specific deployment/migration guidance. |
| [Monitor Standard V2 NAT gateway flow logs](https://learn.microsoft.com/en-us/azure/nat-gateway/monitor-nat-gateway-flow-logs) | troubleshooting | 0.60 | Focuses on setting up monitoring and troubleshooting using flow logs; likely includes specific log categories, fields, and diagnostic patterns that map symptoms to analysis steps, which is troubleshooting-oriented expert knowledge. |
| [Monitoring data reference](https://learn.microsoft.com/en-us/azure/nat-gateway/monitor-nat-gateway-reference) | configuration | 0.60 | A monitoring data reference typically lists specific metrics, dimensions, and log categories for Azure Monitor, which are configuration/parameter details unique to this service. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Integrate a NAT gateway internal load balancer](https://learn.microsoft.com/en-us/azure/nat-gateway/tutorial-nat-gateway-load-balancer-internal-portal) | 0.30 | Tutorial for integrating NAT gateway with an internal load balancer; summary indicates procedural guidance, not expert-level configuration matrices, limits, or troubleshooting. |
| [Integrate a NAT gateway public load balancer](https://learn.microsoft.com/en-us/azure/nat-gateway/tutorial-nat-gateway-load-balancer-public-portal) | 0.30 | Tutorial for integrating NAT gateway with a public load balancer; focuses on how-to steps rather than detailed configuration option tables, limits, or error-resolution content. |
| [Manage a Standard NAT gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/manage-nat-gateway) | 0.30 | Management article appears to be procedural (create/remove/associate NAT gateway) without explicit configuration tables, limits, or product-specific best-practice details in the summary. |
| [Manage a Standard V2 NAT gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/manage-nat-gateway-v2) | 0.30 | Similar to the Standard article but for StandardV2; summary indicates basic management steps without exposing detailed configuration parameters or limits. |
| [Migrate outbound access](https://learn.microsoft.com/en-us/azure/nat-gateway/tutorial-migrate-outbound-nat) | 0.30 | Primarily a step-by-step migration tutorial for outbound connectivity; no clear numeric limits, configuration tables, or SKU matrices beyond generic guidance. |
| [Use a NAT gateway with a hub-and-spoke network](https://learn.microsoft.com/en-us/azure/nat-gateway/tutorial-hub-spoke-route-nat) | 0.30 | Tutorial on using NAT gateway in a hub-and-spoke network; primarily architectural walkthrough and steps, without explicit numeric thresholds, configuration tables, or troubleshooting mappings. |
| [Create and validate a Standard NAT gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/quickstart-create-nat-gateway) | 0.20 | Quickstart showing how to create a Standard NAT gateway via portal/CLI/PowerShell; primarily step-by-step instructions without detailed configuration parameter tables or product-specific limits. |
| [Create and validate a Standard V2 NAT gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/quickstart-create-nat-gateway-v2) | 0.20 | Quickstart for creating a StandardV2 NAT gateway; focuses on creation steps rather than detailed limits, configuration matrices, or troubleshooting content. |
| [What is Azure NAT Gateway?](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview) | 0.20 | High-level overview of Azure NAT Gateway features and behavior without specific limits, configuration parameters, or error codes. |
| [Support and troubleshooting](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-support-help) | - | Support/help options page that points to where to get assistance. Contains no technical configuration details, limits, error codes, or decision matrices. |
