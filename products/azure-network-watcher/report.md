---
generated_at: '2026-12-15'
category_descriptions:
  configuration: Configuring and managing Network Watcher agents, NSG/VNet flow logs,
    packet capture, Traffic Analytics, AKS traffic monitoring, and deployment/governance
    via ARM, Bicep, and Azure Policy.
  troubleshooting: 'Diagnosing and fixing Azure network connectivity issues: outbound
    connections, NSG/admin rules, VPN gateways/on-prem VPN, and automating VPN monitoring
    with CLI, PowerShell, and Automation.'
  decision-making: 'Guidance for migrating network monitoring: moving from classic
    Connection Monitor and Network Performance Monitor tests, and switching NSG flow
    logs to VNet flow logs.'
  integrations: 'Using Network Watcher with automation tools: triggering packet captures
    from Functions, generating/querying capture insights, analyzing Traffic Analytics
    via KQL, and deploying flow logs with Terraform.'
  limits-quotas: Packet capture size, duration, concurrency limits, performance impact,
    and best practices for configuring and managing Azure Network Watcher packet captures.
  security: 'Securing Network Watcher: RBAC and least-privilege setup, Zero Trust
    segmentation with Traffic Analytics, investigating security issues, and protecting
    VNet flow logs with managed identities.'
  best-practices: Using Traffic Analytics to analyze NSG flow logs, get rule optimization
    recommendations, and refine network security group policies for better security
    and performance
skill_description: Expert knowledge for Azure Network Watcher development including
  troubleshooting, best practices, decision making, limits & quotas, security, configuration,
  and integrations & coding patterns. Use when configuring flow logs, running packet
  captures, using Traffic Analytics, AKS/VPN monitoring, or KQL analysis, and other
  Azure Network Watcher related development tasks. Not for Azure Monitor (use azure-monitor),
  Azure Networking (use azure-networking), Azure Virtual Network (use azure-virtual-network),
  Azure Virtual Network Manager (use azure-virtual-network-manager).
use_when: Use when configuring flow logs, running packet captures, using Traffic Analytics,
  AKS/VPN monitoring, or KQL analysis, and other Azure Network Watcher related development
  tasks.
confusable_not_for: Not for Azure Monitor (use azure-monitor), Azure Networking (use
  azure-networking), Azure Virtual Network (use azure-virtual-network), Azure Virtual
  Network Manager (use azure-virtual-network-manager).
---
# Azure Network Watcher Crawl Report

## Summary

- **Total Pages**: 70
- **Fetched**: 70
- **Fetch Failed**: 0
- **Classified**: 35
- **Unclassified**: 35

### Incremental Update
- **New Pages**: 4
- **Updated Pages**: 8
- **Unchanged**: 58
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-network-watcher/azure-network-watcher.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| best-practices | 1 | 1.4% |
| configuration | 13 | 18.6% |
| decision-making | 3 | 4.3% |
| integrations | 4 | 5.7% |
| limits-quotas | 1 | 1.4% |
| security | 5 | 7.1% |
| troubleshooting | 8 | 11.4% |
| *(Unclassified)* | 35 | 50.0% |

## Changes

### New Pages

- [Get Rule Recommendations in Traffic Analytics](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics-rule-recommendation)
- [Packet capture insights overview](https://learn.microsoft.com/en-us/azure/network-watcher/packet-capture-insights-overview)
- [Packet capture insights how-to](https://learn.microsoft.com/en-us/azure/network-watcher/packet-capture-insights-how-to)
- [Responsible AI FAQ](https://learn.microsoft.com/en-us/azure/network-watcher/responsible-ai-faq)

### Updated Pages

- [Overview](https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-overview)
  - Updated: 2026-04-08T17:12:00.000Z → 2026-11-17T19:39:00.000Z
- [Overview](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-overview)
  - Updated: 2026-11-03T12:41:00.000Z → 2026-12-07T12:40:00.000Z
- [VNet flow logs filtering](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-filtering)
  - Updated: 2026-03-24T17:13:00.000Z → 2026-11-26T18:12:00.000Z
- [FAQ](https://learn.microsoft.com/en-us/azure/network-watcher/frequently-asked-questions)
  - Updated: 2026-09-14T17:12:00.000Z → 2026-11-26T06:13:00.000Z
- [Overview](https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-overview)
  - Updated: 2026-02-25T08:00:00.000Z → 2026-11-17T19:39:00.000Z
- [Azure portal](https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-create-using-portal)
  - Updated: 2026-02-25T08:00:00.000Z → 2026-11-17T19:39:00.000Z
- [Topology](https://learn.microsoft.com/en-us/azure/network-watcher/network-insights-topology)
  - Updated: 2025-11-18T17:01:00.000Z → 2026-11-17T19:39:00.000Z
- [Overview](https://learn.microsoft.com/en-us/azure/network-watcher/packet-capture-overview)
  - Updated: 2026-10-27T17:14:00.000Z → 2026-11-18T12:44:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [RBAC permissions](https://learn.microsoft.com/en-us/azure/network-watcher/rbac-permissions) | security | 0.95 | The page is explicitly about Azure RBAC permissions for Network Watcher, listing which built-in roles (Owner, Contributor, Network Contributor) and custom role actions are required for each capability. It contains product-specific role/action mappings, which is expert security configuration knowledge. |
| [Overview](https://learn.microsoft.com/en-us/azure/network-watcher/packet-capture-overview) | limits-quotas | 0.80 | The summary explicitly mentions “available configurations, limits, and considerations” for packet capture. Such pages typically list exact numeric constraints (max capture size, duration, supported VM types, storage limits) and configuration options specific to this feature, which qualify as expert knowledge under limits-quotas. |
| [Schema](https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-schema) | configuration | 0.80 | Describes fields in test and path data schemas; likely includes tables of column names, types, and meanings, which are product-specific configuration/data contract details. |
| [Secure Network Watcher deployment](https://learn.microsoft.com/en-us/azure/network-watcher/secure-network-watcher) | security | 0.78 | The page provides product-specific security recommendations for Azure Network Watcher, including how to secure its deployment, data outputs, and identities that access it. This aligns with the security sub-skill type, as it focuses on securing a particular Azure service with concrete, service-specific guidance rather than generic security concepts. |
| [Troubleshoot outbound connections](https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-manage) | troubleshooting | 0.78 | How-to article for the connection troubleshoot feature; likely includes specific test statuses, result fields, and stepwise diagnosis for failed outbound connections, which are product-specific troubleshooting details. |
| [Azure CLI](https://learn.microsoft.com/en-us/azure/network-watcher/vpn-troubleshoot-cli) | troubleshooting | 0.75 | CLI-focused guide for VPN troubleshoot; provides symptom→diagnosis→resolution steps and log handling specific to Network Watcher VPN troubleshoot. |
| [Diagnose on-premises connectivity via VPN gateway](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-diagnose-on-premises-connectivity) | troubleshooting | 0.75 | Focused on diagnosing VPN gateway and on-premises device connectivity; uses VPN troubleshoot outputs and logs, mapping common issues to diagnostics. |
| [PowerShell](https://learn.microsoft.com/en-us/azure/network-watcher/vpn-troubleshoot-powershell) | troubleshooting | 0.75 | Explicitly about diagnosing and troubleshooting VPN gateways and connections; mentions long-running requests and log storage, indicating product-specific troubleshooting workflow and outputs. |
| [Use queries in traffic analytics](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics-queries) | integrations | 0.75 | Provides sample KQL queries for Traffic Analytics; includes concrete query patterns, field names, and filters specific to this product’s data model, which are integration/coding patterns. |
| [Create using Bicep](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-bicep) | configuration | 0.70 | Bicep-based deployment articles typically include resource definitions and configuration parameters (for Network Watcher flow logs and Storage accounts) with specific property names and required values unique to Azure networking and logging. This is product-specific configuration detail rather than just conceptual guidance. |
| [Create using Terraform](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-terraform) | integrations | 0.70 | The article provides concrete Terraform configuration for Azure Network Watcher VNet flow logs and a storage account, including resource types, required properties, and Azure-specific wiring between services. These are product-specific integration patterns and configuration details that go beyond generic knowledge, but it is primarily a code-based integration pattern rather than a pure configuration reference. |
| [Create using an ARM template](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-template) | configuration | 0.70 | ARM template articles generally provide JSON schemas with resource types, property names, and required configuration values for Network Watcher flow logs and Storage accounts. These are concrete, product-specific configuration parameters that go beyond generic template usage and qualify as expert configuration knowledge. |
| [Diagnose network security rules](https://learn.microsoft.com/en-us/azure/network-watcher/diagnose-network-security-rules) | troubleshooting | 0.70 | Shows how to use NSG diagnostics to determine why traffic is allowed/denied, including a misconfigured NSG example; this is a symptom→cause→solution troubleshooting guide specific to Network Watcher. |
| [From Connection monitor (classic)](https://learn.microsoft.com/en-us/azure/network-watcher/migrate-to-connection-monitor-from-connection-monitor-classic) | decision-making | 0.70 | Migration article between classic and new versions; contains guidance on how and when to migrate with zero downtime, a product-specific decision/migration path. |
| [From Network performance monitor](https://learn.microsoft.com/en-us/azure/network-watcher/migrate-to-connection-monitor-from-network-performance-monitor) | decision-making | 0.70 | Migration guidance between deprecated and new service; likely includes scenario-based recommendations and mapping of old tests to new constructs, which supports decision-making and migration choices. |
| [Get Rule Recommendations in Traffic Analytics](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics-rule-recommendation) | best-practices | 0.70 | The content describes how to use Rule Recommendation in Traffic Analytics to clean up legacy NSG rules and move toward least-privilege access. This is actionable, product-specific guidance on improving security posture and avoiding overly permissive or restrictive rules, fitting the best-practices category rather than generic advice. |
| [Install Azure Monitor agent](https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-install-azure-monitor-agent) | configuration | 0.70 | Covers installing, upgrading, and uninstalling Azure Monitor Agent on Arc-enabled servers; likely includes extension parameters and configuration options specific to this scenario. |
| [Manage NSG flow logs](https://learn.microsoft.com/en-us/azure/network-watcher/nsg-flow-logs-manage) | configuration | 0.70 | Page is a how-to for enabling, changing, disabling, and deleting NSG flow logs with product-specific options (storage accounts, retention, traffic analytics, versions). It likely includes concrete setting names and values for NSG flow log configuration rather than just conceptual guidance, which qualifies as configuration-focused expert knowledge. |
| [Manage VNet flow logs](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-manage) | configuration | 0.70 | Management article for creating, enabling, disabling, and changing VNet flow logs via portal, PowerShell, and CLI; these typically include specific parameter names, flags, and settings unique to this feature. |
| [Network Watcher Agent](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-agent-manage) | configuration | 0.70 | The page describes how to install, update, and uninstall the Network Watcher Agent VM extension on Windows and Linux VMs. Such content typically includes extension names, required settings, parameters, and platform-specific behaviors (for example, how the extension is deployed by other Azure services, and constraints around installation). These are product-specific configuration details that qualify as expert knowledge. |
| [Overview](https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-overview) | troubleshooting | 0.70 | Although labeled as an overview, this page describes the Connection Troubleshoot tool’s specific diagnostic capabilities, including the types of connectivity issues it can detect and the nature of responses/results it returns. That symptom→diagnosis→resolution-oriented content is product-specific troubleshooting guidance beyond generic networking knowledge. |
| [Packet capture insights overview](https://learn.microsoft.com/en-us/azure/network-watcher/packet-capture-insights-overview) | configuration | 0.70 | The article covers prerequisites, permissions, limitations, and protocol logs for packet capture insights. This usually includes specific roles/permissions, workspace/log configuration parameters, and feature-specific limitations. These are detailed, product-specific settings rather than generic concepts, fitting configuration (with some overlap with security/limits). |
| [Schema and data aggregation](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics-schema) | configuration | 0.70 | Schema and data aggregation documentation; such pages typically define field names, types, and aggregation rules for Traffic Analytics data, which are detailed configuration/schema references. |
| [VNet flow logs managed identity](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-managed-identity) | security | 0.70 | Describes using user-assigned managed identities for VNet flow logs to access storage; likely includes specific role assignments, scopes, and identity configuration steps, which are product-specific security details. |
| [Monitor AKS traffic flows](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-aks-scenarios) | configuration | 0.68 | Page provides product-specific guidance on how AKS networking models map to virtual network flow logs, including which traffic types (pod-to-pod, pod-to-service, node-level, external) are or aren't captured and under what conditions. This is detailed, scenario-specific behavior for Network Watcher and AKS that goes beyond generic concepts and is effectively configuration/behavioral knowledge unique to this integration. |
| [Audit and deploy using Azure Policy](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-policy) | configuration | 0.65 | Shows how to use built-in Azure Policy definitions to audit and deploy VNet flow logs; such content typically lists specific policy names, parameters, and effects, which are configuration-level details. |
| [Enable traffic analytics using Azure policy](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics-policy-portal) | configuration | 0.65 | Shows how to use three built-in Azure Policy definitions for Traffic Analytics; such content typically lists policy names, parameters, and configuration options, which are expert configuration details. |
| [Enhance traffic analytics insights with AI agent usage](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics-insights) | security | 0.65 | The article describes concrete, product-specific security investigations using Azure Traffic Analytics prompts, including how to interpret returned insights and recommended follow-up actions for scenarios like public exposure, risky ports, denied traffic, and cross-VNet communication. This is actionable security guidance tied to specific Azure Network Watcher/Traffic Analytics capabilities rather than generic security concepts. |
| [FAQ](https://learn.microsoft.com/en-us/azure/network-watcher/frequently-asked-questions) | troubleshooting | 0.65 | FAQ pages for a specific Azure service typically include product-specific error behaviors, limitations, and clarifications (for example, why a feature doesn’t work in a region, required configurations, or specific error messages) that go beyond generic concepts. These are troubleshooting-style symptom→cause→resolution details unique to Network Watcher, which an LLM is unlikely to know precisely from training. |
| [Monitor VPN gateway with Azure Automation](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-monitor-with-azure-automation) | troubleshooting | 0.65 | Describes using Automation runbooks with Network Watcher to detect outages and take corrective action; contains product-specific diagnostic patterns for VPN connectivity. |
| [Packet capture insights how-to](https://learn.microsoft.com/en-us/azure/network-watcher/packet-capture-insights-how-to) | integrations | 0.65 | Described as a how-to for generating insights, retaining protocol logs in Log Analytics, and querying via KQL. Such content typically includes workspace configuration options, table names, and query patterns specific to Network Watcher logs, which are product-specific integration/coding patterns between Network Watcher and Log Analytics/KQL. |
| [Proactive network monitoring with Azure Functions](https://learn.microsoft.com/en-us/azure/network-watcher/packet-capture-alert-triggered) | integrations | 0.65 | Describes integration between Network Watcher, alerts, and Azure Functions to run packet captures; likely includes function trigger configuration and storage settings specific to this integration. |
| [VNet flow logs filtering](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-filtering) | configuration | 0.65 | The page focuses on filtering capabilities for virtual network flow logs, including how to capture specific traffic based on flow state, actions, IP ranges, ports, and protocols. These are product-specific configuration options and likely include parameter names and allowed values, which qualify as expert configuration knowledge. |
| [Migrate NSG flow logs](https://learn.microsoft.com/en-us/azure/network-watcher/nsg-flow-logs-migrate) | decision-making | 0.62 | Migration guide from NSG to VNet flow logs; likely covers mapping of capabilities, considerations, and stepwise migration decisions between the two logging options. |
| [Apply Zero Trust principles to segment Azure network](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics-zero-trust) | security | 0.60 | Uses Traffic Analytics to implement Zero Trust segmentation and detect risks; likely includes product-specific query patterns, configuration of analytics for security, and mappings to security controls. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Azure CLI](https://learn.microsoft.com/en-us/azure/network-watcher/diagnose-vm-network-routing-problem-cli) | 0.50 | CLI-based routing diagnosis tutorial; similar to 26, not organized as a reusable troubleshooting reference. |
| [Effective security rules](https://learn.microsoft.com/en-us/azure/network-watcher/effective-security-rules-overview) | 0.50 | Overview of effective security rules; describes feature conceptually without explicit RBAC roles or config parameter tables in summary. |
| [Inspect to find anomalies](https://learn.microsoft.com/en-us/azure/network-watcher/packet-capture-inspect) | 0.50 | Explains how to inspect capture files using external tools; more of a usage guide than a configuration or troubleshooting reference. |
| [Install Azure Connected Machine agent](https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-connected-machine-agent) | 0.50 | Agent install script usage; summary does not show detailed parameter tables or product-specific troubleshooting/error mappings. |
| [Manage packet captures](https://learn.microsoft.com/en-us/azure/network-watcher/packet-capture-manage) | 0.50 | How-to manage packet captures (start/stop/download/delete); procedural without explicit limits tables or config references in summary. |
| [Overview](https://learn.microsoft.com/en-us/azure/network-watcher/nsg-diagnostics-overview) | 0.50 | Overview of NSG diagnostics; summary does not show specific error codes, rule IDs, or configuration matrices. |
| [Overview](https://learn.microsoft.com/en-us/azure/network-watcher/vpn-troubleshoot-overview) | 0.50 | Overview of VPN troubleshoot; conceptual description of capability, not detailed troubleshooting mappings or limits in summary. |
| [Portal](https://learn.microsoft.com/en-us/azure/network-watcher/diagnose-communication-problem-between-networks) | 0.50 | Tutorial for diagnosing VNet-to-VNet VPN issues; scenario-based but not a general troubleshooting reference with structured error/solution mappings. |
| [Portal](https://learn.microsoft.com/en-us/azure/network-watcher/diagnose-vm-network-routing-problem) | 0.50 | Tutorial using Next Hop to diagnose routing; step-by-step scenario but not a structured troubleshooting reference with codes or config matrices. |
| [PowerShell](https://learn.microsoft.com/en-us/azure/network-watcher/diagnose-vm-network-routing-problem-powershell) | 0.50 | PowerShell-based routing diagnosis tutorial; scenario-focused, not a general troubleshooting reference. |
| [Azure CLI](https://learn.microsoft.com/en-us/azure/network-watcher/diagnose-vm-network-traffic-filtering-problem-cli) | 0.40 | Similar to index 3, this is a quickstart using Azure CLI to diagnose VM traffic filter issues. It focuses on procedural steps rather than structured error-code-based troubleshooting, configuration parameter tables, or limits/quotas. It doesn’t clearly expose expert-knowledge patterns as defined by the sub-skill types. |
| [Enable Network Watcher](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-create) | 0.40 | How-to enable/disable service via portal/CLI/PowerShell; no detailed config matrices, limits, or security specifics beyond generic enablement. |
| [Overview](https://learn.microsoft.com/en-us/azure/network-watcher/ip-flow-verify-overview) | 0.40 | Overview of IP flow verify; conceptual description of what it does, not detailed error/limit/config reference. |
| [Overview](https://learn.microsoft.com/en-us/azure/network-watcher/next-hop-overview) | 0.40 | Overview of Next Hop capability; conceptual description without detailed routing tables, limits, or error mappings in summary. |
| [Portal](https://learn.microsoft.com/en-us/azure/network-watcher/diagnose-vm-network-traffic-filtering-problem) | 0.40 | Quickstart tutorial using portal; focuses on steps, not on structured troubleshooting tables or config references. |
| [PowerShell](https://learn.microsoft.com/en-us/azure/network-watcher/diagnose-vm-network-traffic-filtering-problem-powershell) | 0.40 | This is a quickstart tutorial showing how to diagnose a VM traffic filter problem using IP flow verify in PowerShell. It’s primarily step-by-step guidance rather than structured troubleshooting content with explicit error codes, diagnostic mappings, or configuration tables. It doesn’t clearly meet any expert-knowledge sub-skill criteria. |
| [Read flow logs](https://learn.microsoft.com/en-us/azure/network-watcher/flow-logs-read) | 0.40 | Focuses on using a PowerShell script to parse and read flow logs. While it mentions logs are created hourly and updated every few minutes, the main content is a procedural script-based tutorial, not a structured reference of limits, configuration options, or error mappings. |
| [Visualize flow logs with Power BI](https://learn.microsoft.com/en-us/azure/network-watcher/flow-logs-power-bi) | 0.40 | Describes how to visualize flow logs in Power BI. This is primarily a tutorial for building reports/dashboards and interpreting data, without clear evidence of structured configuration tables, limits, or troubleshooting mappings that would qualify as expert knowledge per the defined sub-skills. |
| [Azure portal](https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-create-using-portal) | 0.30 | Portal how-to for creating a connection monitor. Such tutorials usually show step-by-step UI usage without comprehensive configuration tables, limits, or troubleshooting mappings. Likely basic usage rather than expert-only details. |
| [Log network traffic](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-tutorial) | 0.30 | Tutorial for logging traffic using VNet flow logs; likely step-by-step but framed as a basic how-to, not a catalog of configuration options or limits. |
| [Overview](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-overview) | 0.30 | Primarily a conceptual overview of virtual network flow logs: what they are, where data is stored, and high-level usage (export to SIEM/IDS). The summary doesn’t indicate specific configuration parameters, limits, or diagnostic mappings; it’s general functionality description rather than expert, detailed guidance. |
| [PowerShell](https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-create-using-powershell) | 0.30 | PowerShell creation tutorial; likely just command usage, not full configuration reference or troubleshooting mapping. |
| [Responsible AI FAQ](https://learn.microsoft.com/en-us/azure/network-watcher/responsible-ai-faq) | 0.30 | Responsible AI FAQ focuses on how features use AI, intended uses, safeguards, privacy, and limitations conceptually. It’s policy/usage guidance rather than detailed technical limits, configuration parameters, or troubleshooting mappings. |
| [Rules impact analyzer](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics-rule-impact-analyzer) | 0.30 | Article is a how-to for using Rule Impact Analyzer in Traffic Analytics via the Azure portal; summary indicates step-by-step simulation of security admin rules but does not suggest detailed limits, configuration parameter tables, error-code-based troubleshooting, or decision matrices. It appears to be a feature walkthrough rather than expert reference content with product-specific numeric limits, config tables, or security role details. |
| [Overview](https://learn.microsoft.com/en-us/azure/network-watcher/nsg-flow-logs-overview) | 0.25 | Overview of NSG flow logs and retirement notice; summary does not indicate detailed configuration tables, limits, or troubleshooting mappings. |
| [Overview](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics) | 0.25 | High-level overview of Traffic Analytics capabilities and benefits; summary does not indicate detailed configuration parameters, limits, or troubleshooting content. |
| [Audit and deploy using Azure Policy](https://learn.microsoft.com/en-us/azure/network-watcher/nsg-flow-logs-policy-portal) | 0.20 | From the summary, the page focuses on using Azure Policy with NSG flow logs and mentions retirement timelines and a migration recommendation. It does not clearly indicate presence of detailed limits/quotas, configuration parameter tables, error-code-based troubleshooting, or other product-specific numeric or configuration details required by the sub-skill definitions. It appears more like a how-to/retirement notice than expert reference content. |
| [Integrate Microsoft Sentinel with traffic analytics](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics-sentinel) | 0.20 | Integration overview between Traffic Analytics and Microsoft Sentinel; description suggests conceptual guidance on benefits and capabilities, but no indication of specific configuration parameter tables, error codes, limits, or detailed settings that meet the expert-knowledge criteria. |
| [Monitor communication between VMs](https://learn.microsoft.com/en-us/azure/network-watcher/monitor-vm-communication) | 0.20 | Step-by-step tutorial using portal; no indication of detailed settings tables, limits, or troubleshooting codes. |
| [Monitor connectivity using Azure Monitor agent](https://learn.microsoft.com/en-us/azure/network-watcher/azure-monitor-agent-with-connection-monitor) | 0.20 | Appears to be a how-to/tutorial style page describing use of Azure Monitor Agent with Network Watcher Connection Monitor. The summary does not indicate presence of numeric limits, detailed configuration parameter tables, error-code-based troubleshooting, or decision matrices. Likely focuses on enabling and using the agent rather than listing expert-only constraints or product-specific configuration catalogs. |
| [Overview](https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-overview) | 0.20 | Described as an overview of Connection Monitor. Overviews generally explain capabilities and concepts, not detailed limits, configs, or error mappings. No indication of tables with numeric limits, config parameters, or error codes. |
| [Topology](https://learn.microsoft.com/en-us/azure/network-watcher/network-insights-topology) | 0.20 | Topology article is described as explaining how to view resources and relationships and use diagnostic tools. This is primarily conceptual/usage guidance, not detailed limits, configuration matrices, or error-code-based troubleshooting. |
| [Usage scenarios](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics-usage-scenarios) | 0.20 | Usage scenarios article describing how Traffic Analytics can provide insights; scenario-focused but not clearly exposing configuration tables, limits, or error mappings. |
| [VM Network Troubleshooter](https://learn.microsoft.com/en-us/azure/network-watcher/vm-network-troubleshooter) | 0.20 | Preview feature overview describing what VM Network Troubleshooter is and its purpose; no indication of concrete error codes, commands, or configuration specifics. |
| [What is Azure Network Watcher?](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-overview) | 0.20 | High-level overview of Network Watcher capabilities without detailed limits, configs, or error mappings. |
