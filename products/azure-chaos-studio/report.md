---
generated_at: '2026-12-15'
category_descriptions:
  integrations: Patterns and examples for automating, integrating, and scripting Chaos
    Studio experiments and agents using CLI, ARM/Bicep, REST, Logic Apps, and Azure
    monitoring/telemetry tools.
  security: Networking, identity, RBAC, AKS auth, IP allowlists, CMK, Private Link,
    and least‑privilege role/Workspace configuration for securely running Chaos Studio
    experiments.
  troubleshooting: 'Diagnosing and fixing Chaos Studio issues: agent status/errors,
    AKS extension install/faults, workspace/scenario problems, and classic experiment
    troubleshooting.'
  deployment: OS/region/version support for Chaos Studio agents, fault support matrix
    by resource, and ARM template guidance for deploying classic experiments and targets
  configuration: 'Configuring Chaos Studio: AKS extension setup, workspaces/scenarios,
    target selection (static/dynamic), virtual network injection, Azure Policy, and
    mapping faults/actions to supported resources.'
  best-practices: 'Guidance on designing Chaos Studio scenarios: testing AKS node
    resilience with workspaces and using filters/targeting to precisely select resources
    for experiments.'
  limits-quotas: Chaos Studio experiment and workspace limitations, supported scenarios,
    and service quotas like targets, faults, concurrency, and subscription-level caps.
  decision-making: Guidance on when to use Chaos Studio Workspaces vs Experiments
    and how to migrate existing Experiments into the Workspaces model.
skill_description: Expert knowledge for Chaos Studio development including troubleshooting,
  best practices, decision making, limits & quotas, security, configuration, integrations
  & coding patterns, and deployment. Use when scripting Chaos Studio via CLI/ARM/REST,
  configuring AKS extension/workspaces, or mapping faults to targets, and other Chaos
  Studio related development tasks. Not for Azure Resiliency (use azure-resiliency),
  Azure Reliability (use azure-reliability), Azure Defender For Cloud (use azure-defender-for-cloud).
use_when: Use when scripting Chaos Studio via CLI/ARM/REST, configuring AKS extension/workspaces,
  or mapping faults to targets, and other Chaos Studio related development tasks.
confusable_not_for: Not for Azure Resiliency (use azure-resiliency), Azure Reliability
  (use azure-reliability), Azure Defender For Cloud (use azure-defender-for-cloud).
---
# Chaos Studio Crawl Report

## Summary

- **Total Pages**: 71
- **Fetched**: 71
- **Fetch Failed**: 0
- **Classified**: 57
- **Unclassified**: 14

### Incremental Update
- **New Pages**: 4
- **Updated Pages**: 15
- **Unchanged**: 52
- **Deleted Pages**: 2
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-chaos-studio/azure-chaos-studio.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| best-practices | 2 | 2.8% |
| configuration | 11 | 15.5% |
| decision-making | 2 | 2.8% |
| deployment | 6 | 8.5% |
| integrations | 18 | 25.4% |
| limits-quotas | 3 | 4.2% |
| security | 9 | 12.7% |
| troubleshooting | 6 | 8.5% |
| *(Unclassified)* | 14 | 19.7% |

## Changes

### New Pages

- [Fault support matrix](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-fault-support-matrix)
- [Chaos Studio Workspaces limitations](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-workspaces-limitations)
- [Install and run a pod fault](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-aks-extension-install)
- [Troubleshoot](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-aks-extension-troubleshoot)

### Updated Pages

- [Limitations and known issues for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-limitations)
  - Updated: 2026-09-05T08:00:00.000Z → 2026-11-29T23:14:00.000Z
- [Regional availability by resource model](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-region-availability)
  - Updated: 2026-09-06T12:06:00.000Z → 2026-11-19T23:11:00.000Z
- [Chaos Studio Workspaces overview](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-workspaces-overview)
  - Updated: 2026-09-25T08:00:00.000Z → 2026-11-19T23:11:00.000Z
- [Scenarios and outage templates for Chaos Studio Workspaces](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-scenarios)
  - Updated: 2026-10-25T12:04:00.000Z → 2026-11-19T08:00:00.000Z
- [Chaos Studio Workspaces vs. Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-workspaces-vs-experiments)
  - Updated: 2026-09-29T08:00:00.000Z → 2026-11-19T23:11:00.000Z
- [Scenario reports in Chaos Studio Workspaces](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-scenario-reports)
  - Updated: 2026-09-06T12:06:00.000Z → 2026-11-19T23:11:00.000Z
- [Permissions and identity in Chaos Studio Workspaces](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-workspace-permissions)
  - Updated: 2026-10-14T12:03:00.000Z → 2026-11-19T23:11:00.000Z
- [Manage Workspaces and Scenarios with the Azure CLI](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-manage-cli)
  - Updated: 2026-10-15T22:14:00.000Z → 2026-11-19T23:11:00.000Z
- [Create least-privilege roles for Chaos Studio Workspaces](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-workspaces-least-privilege-roles)
  - Updated: 2026-09-05T08:00:00.000Z → 2026-11-19T23:11:00.000Z
- [Troubleshoot Chaos Studio Workspaces and Scenarios](https://learn.microsoft.com/en-us/azure/chaos-studio/troubleshoot-workspaces-scenarios)
  - Updated: 2026-09-25T08:00:00.000Z → 2026-11-19T08:00:00.000Z
- [Tutorial: Run a PostgreSQL zone-down failover Scenario](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-tutorial-postgresql-failover)
  - Updated: 2026-09-06T12:06:00.000Z → 2026-12-09T23:12:00.000Z
- [Test AKS resilience with Chaos Studio Workspaces](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-aks-guidance)
  - Updated: 2026-10-14T12:03:00.000Z → 2026-11-19T23:11:00.000Z
- [Overview](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-aks-extension-overview)
  - Updated: 2026-10-21T12:05:00.000Z → 2026-11-19T23:11:00.000Z
- [What is Azure Chaos Studio?](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-overview)
  - Updated: 2026-09-27T12:03:00.000Z → 2026-11-19T23:11:00.000Z
- [Move from Experiments (classic) to Workspaces](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-migrate-from-classic)
  - Updated: 2026-10-14T08:00:00.000Z → 2026-11-29T08:00:00.000Z

### Deleted Pages

- ~~Prepare and install~~ (https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-aks-extension-install)
- ~~Chaos Studio Workspaces limitations (preview)~~ (https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-workspaces-limitations)

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Service limits for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-service-limits) | limits-quotas | 0.95 | Service limits page explicitly covers resource counts, run duration, throttling, and history retention with specific numeric limits and constraints, matching the limits-quotas category. |
| [Troubleshoot](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-aks-extension-troubleshoot) | troubleshooting | 0.90 | Explicit troubleshooting article for the AKS extension, organized by symptom (installation errors, connection problems, pod faults that fail or don’t end cleanly). This matches the troubleshooting sub-skill with product-specific symptom→cause→solution mappings. |
| [Troubleshoot Chaos Studio Workspaces and Scenarios](https://learn.microsoft.com/en-us/azure/chaos-studio/troubleshoot-workspaces-scenarios) | troubleshooting | 0.90 | Organized by symptom (empty discovery, missing permissions, failed runs, skipped actions, agent connectivity). Troubleshooting pages typically map symptoms to causes and resolutions, often with specific error messages or diagnostic steps unique to Chaos Studio. |
| [Troubleshoot Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/troubleshooting) | troubleshooting | 0.90 | Dedicated troubleshooting page for experiments, targets, capabilities, runs, agent errors, and permissions will map specific errors and states to causes and resolutions, fitting the troubleshooting category. |
| [Agent known issues for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-agent-known-issues) | troubleshooting | 0.85 | Known issues and workarounds page documents specific problems (for example Linux network faults, configuration issues) with symptom → cause → workaround mappings, which is classic troubleshooting content. |
| [Assign permissions to Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-assign-experiment-permissions) | security | 0.85 | Describes assigning managed identity roles using built-in and custom roles; such content lists specific RBAC role names, scopes, and permission requirements unique to Chaos Studio classic. |
| [Create least-privilege roles for Chaos Studio Workspaces](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-workspaces-least-privilege-roles) | security | 0.85 | Explicitly about least-privilege roles, using scenario validation output to derive required permissions. This is product-specific RBAC guidance with concrete role/permission patterns, fitting the security sub-skill. |
| [Fault and action library for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-fault-library) | configuration | 0.85 | Fault library lists faults/actions with parameters, prerequisites, and supported targets; these are detailed, product-specific configuration and operation parameters. |
| [Permissions and security for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-permissions-security) | security | 0.85 | Permissions guide will list specific RBAC roles, scopes, and security patterns to prevent accidental fault injection, which is detailed security configuration. |
| [Supported resources and Actions for Chaos Studio Workspaces](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-workspaces-supported-resources) | configuration | 0.85 | Page provides detailed tables of Azure resource types, the exact Chaos Studio actions available for each, and which scenario templates use those actions. These are product-specific configuration matrices (resource type → actionId → scenario) that qualify as expert knowledge and align with the configuration sub-skill. |
| [Troubleshoot the Chaos Studio agent (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-agent-troubleshooting) | troubleshooting | 0.85 | Explicit troubleshooting guide for installation, connectivity, identity, and health; likely organized by symptoms and includes specific error messages and resolutions. |
| [Chaos Studio Workspaces limitations](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-workspaces-limitations) | limits-quotas | 0.80 | Explicitly a limitations page for scenarios, AKS, agents, private networking, and automation. Such pages usually list concrete constraints (what is or isn’t supported, numeric or scope limits) that are not generally known, fitting limits-quotas. |
| [Configure agent Private Link for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-private-link-agent-service) | security | 0.80 | Private Link configuration includes specific endpoint types, DNS requirements, and network settings for the agent service, which are detailed security/network configuration parameters. |
| [Configure customer-managed keys for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-configure-customer-managed-keys) | security | 0.80 | Customer-managed keys setup involves specific key vault/Blob Storage settings, identity assignments, and encryption configuration parameters, which are product-specific security configurations. |
| [Install and run a pod fault](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-aks-extension-install) | configuration | 0.80 | Installation guide for the AKS extension, including choosing namespaces, verifying installation, running pod faults, and removal. Such content typically includes specific configuration parameters, commands, and constraints unique to the extension. |
| [Permissions and identity in Chaos Studio Workspaces](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-workspace-permissions) | security | 0.80 | Focused on permissions and identity for Workspaces, including Azure RBAC and managed identities. This type of article typically lists specific RBAC role names, scopes, and permission-validation behaviors, matching the security sub-skill. |
| [Send agent telemetry to Application Insights (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-set-up-app-insights) | integrations | 0.80 | Application Insights integration requires specific instrumentation keys/connection strings, telemetry configuration, and event schema details, which are product-specific integration patterns. |
| [Send experiment telemetry to Azure Monitor (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-set-up-azure-monitor) | integrations | 0.80 | Telemetry integration with Azure Monitor includes diagnostic setting names, categories, and configuration parameters for routing fault events, which are detailed integration settings. |
| [Set up virtual network injection for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-private-networking) | configuration | 0.80 | VNet injection setup for AKS and Key Vault targets on private networks involves detailed networking and configuration parameters unique to Chaos Studio. |
| [Verify Chaos Studio agent status (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-agent-verify-status) | troubleshooting | 0.80 | Page focuses on checking agent status, interpreting extension health, and connectivity issues; such troubleshooting content maps specific extension states, messages, and checks to causes and resolutions. |
| [Limitations and known issues for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-limitations) | limits-quotas | 0.78 | A limitations and known issues page for a specific feature almost certainly lists concrete constraints (for example, maximum numbers of targets, supported fault durations, agent requirements, unsupported resource types) that are unique to Experiments (classic). These product-specific limits and constraints qualify as expert knowledge and align best with the limits-quotas sub-skill. |
| [Agent ARM template for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-agent-arm-template) | integrations | 0.75 | ARM template sample for deploying the agent and managed identity includes specific resource types, API versions, and parameter schemas, which are concrete integration/configuration details unique to Chaos Studio classic. |
| [Configure AKS authentication for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-aks-authentication) | security | 0.75 | Details AKS authentication options (Chaos Mesh, local accounts, Microsoft Entra) for Experiments; includes auth configuration parameters and security-specific settings. |
| [Move from Experiments (classic) to Workspaces](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-migrate-from-classic) | decision-making | 0.75 | Migration guide between resource models, including mapping experiments to scenarios, testing in Workspaces, and cleaning up classic resources. This is decision-making/migration guidance with concrete steps and considerations for choosing and moving to the new model. |
| [Regional availability by resource model](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-region-availability) | deployment | 0.72 | Regional availability tables for Workspaces and Experiments (classic) are product-specific support matrices indicating where deployments and targets are supported. These region-by-model constraints are expert knowledge and align with the deployment sub-skill, which covers platform/tier support matrices and deployment constraints by region or plan. |
| [ARM template samples for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/sample-template-experiment) | deployment | 0.70 | ARM template and parameter samples defining CPU pressure faults against targets; product-specific deployment configuration for experiments. |
| [Authorize AKS IP ranges for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-aks-ip-ranges) | security | 0.70 | Focuses on authorizing specific Chaos Studio IP ranges via service tags or scripts; product-specific network security configuration and allowed IPs. |
| [Azure Policy target samples for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/sample-policy-targets) | configuration | 0.70 | Azure Policy samples define specific policy definitions, parameters, and effect configurations to enable Chaos Studio targets and capabilities, which are detailed configuration artifacts unique to the service. |
| [Bicep experiment sample for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-bicep) | integrations | 0.70 | Bicep sample for enabling VM targets and configuring capabilities includes concrete ARM/Bicep schema, resource types, and parameter structures specific to Chaos Studio classic, which are product-specific integration details. |
| [Chaos Studio Workspaces vs. Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-workspaces-vs-experiments) | decision-making | 0.70 | Explicitly a comparison and selection guide between two resource models. While the summary is high-level, the page is likely to contain detailed criteria (scenario coverage, permissions, reports, servicing state) to help decide which model to use, fitting decision-making. |
| [Create agent-based faults with Azure CLI (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-tutorial-agent-based-cli) | integrations | 0.70 | CLI and REST configuration for agent-based faults; includes specific JSON schemas and parameters for Chaos Studio agents and CPU pressure faults. |
| [Create service-direct faults with Azure CLI (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-tutorial-service-direct-cli) | integrations | 0.70 | Shows Azure CLI and REST requests for Cosmos DB failover; includes specific API parameters and request formats unique to Chaos Studio integration. |
| [Experiment examples for the CLI and portal (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/experiment-examples) | integrations | 0.70 | Experiment examples with REST request bodies and portal fault parameters provide concrete API schemas, parameter names, and values specific to Chaos Studio classic, which are integration/coding patterns. |
| [Manage Experiments (classic) with REST API samples](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-samples-rest-api) | integrations | 0.70 | REST API samples include request/response schemas, parameter names, and constraints unique to Chaos Studio Experiments. |
| [Manage Workspaces and Scenarios with the Azure CLI](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-manage-cli) | configuration | 0.70 | CLI management guide for Workspaces and Scenarios. Such pages usually include az chaos commands, parameter names, and options unique to Chaos Studio, which are product-specific configuration/integration details beyond generic CLI usage. |
| [Overview](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-aks-extension-overview) | configuration | 0.70 | Overview of the AKS extension including which pod faults it runs, how it connects to a Workspace, and its requirements/known issues. These extension-specific requirements and behaviors are configuration/expert details unique to this integration. |
| [Relay container image for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/azure-container-instance-details) | integrations | 0.70 | Relay container image details typically include image names, tags, required environment variables, and network bindings, which are concrete integration parameters for private-network fault injection. |
| [Target ARM templates for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/sample-template-targets) | deployment | 0.70 | Provides ARM template samples for deploying targets and capabilities; includes specific resource definitions and parameters for Chaos Studio targets. |
| [Version compatibility for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-versions) | deployment | 0.70 | Version compatibility matrix for Chaos Mesh, AKS, and agent OS support provides specific version combinations that are supported/tested, which are deployment/platform constraints. |
| [Agent OS support for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-agent-os-support) | deployment | 0.65 | OS support and fault compatibility usually include detailed matrices of supported OS versions, fault types, and package dependencies, which are deployment/platform-specific constraints not inferable from general knowledge. |
| [Agent concepts for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-agent-concepts) | security | 0.65 | Agent concepts page covers networking, identity, and dependencies; such content typically includes specific ports, endpoints, identity scopes, and required permissions, which are product-specific security and connectivity settings. |
| [Configure dynamic targets in the portal (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-tutorial-dynamic-target-portal) | configuration | 0.65 | Guides building target queries, previewing VM scale set instances, and running zone shutdowns; includes specific query configuration options and behavior. |
| [Create AKS Chaos Mesh faults in the portal (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-tutorial-aks-portal) | integrations | 0.65 | Describes enabling AKS targets and selecting Chaos Mesh pod faults; includes integration details and configuration between Chaos Studio and AKS/Chaos Mesh. |
| [Create AKS Chaos Mesh faults with Azure CLI (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-tutorial-aks-cli) | integrations | 0.65 | CLI and REST configuration for AKS Chaos Mesh pod faults; includes product-specific parameters and request formats. |
| [Create agent-based faults in the portal (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-tutorial-agent-based-portal) | integrations | 0.65 | Covers enabling agent-based targets, configuring CPU pressure faults, and permissions; includes product-specific configuration parameters and patterns. |
| [Create service-direct faults in the portal (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-tutorial-service-direct-portal) | integrations | 0.65 | Portal-based configuration of Cosmos DB failover faults and role assignments; includes product-specific parameters and integration details between Chaos Studio and Cosmos DB. |
| [Fault support matrix](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-fault-support-matrix) | deployment | 0.65 | A fault support matrix that maps which failures can be injected for each Azure resource type, how each fault ends, and what each fault doesn’t reproduce is a detailed capability/support matrix. It provides product-specific constraints on which scenarios are deployable/testable per resource type and model, which is expert knowledge. This fits best under deployment because it effectively serves as a platform/tier support matrix for fault injection capabilities. |
| [Targets and capabilities for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-targets-capabilities) | configuration | 0.65 | Covers enabling targets and capabilities, which typically involves specific resource settings and flags; product-specific configuration of what resources and faults are available. |
| [Test AKS resilience with Chaos Studio Workspaces](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-aks-guidance) | best-practices | 0.65 | Guidance-focused page on how to scope Compute Zone Down to AKS node scale sets and interpret behavior. Likely includes product-specific recommendations and caveats (tests node infrastructure only, not pod faults), which are actionable best-practices for using Chaos Studio with AKS. |
| [Tutorial: Schedule a recurring experiment (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/tutorial-schedule) | integrations | 0.65 | Shows integration between Chaos Studio and Azure Logic Apps with recurrence triggers; includes specific configuration of triggers and actions. |
| [Filter resources for Workspace Scenarios](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-workspaces-resource-targeting) | best-practices | 0.64 | Page describes include/exclude criteria for resource targeting, with concrete examples like specific tag keys/values (e.g., chaos-ready=true, environment=production) and how conflicts are resolved (e.g., both tags → excluded). This is product-specific, actionable guidance on how to safely scope tests and avoid production impact, fitting best-practices. |
| [Measure fault impact with Azure Workbooks (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-fault-metrics-and-dashboard) | integrations | 0.60 | Describes specific workbook configuration and metric correlations for Experiments; product-specific monitoring integration patterns. |
| [Run and manage an experiment (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-run-experiment) | configuration | 0.60 | Details how to start/stop runs, inspect history, and interpret execution details and fault errors; product-specific run management and behavior. |
| [Simulate a DNS outage with NSG rules (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-tutorial-dns-outage) | integrations | 0.60 | Describes blocking port 53 via NSG rules and observing behavior; includes specific network rule configuration integrated with Chaos Studio experiments. |
| [Simulate a Microsoft Entra ID outage (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-tutorial-aad-outage-portal) | integrations | 0.60 | Uses NSG rules and experiment templates to simulate Entra ID connectivity outages; includes product-specific network and experiment configuration. |
| [Simulate zone down on VM scale sets (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-tutorial-availability-zone-down-portal) | integrations | 0.60 | Template for shutting down VM scale set instances with autoscale disabled; includes specific configuration steps and constraints for this pattern. |
| [Target selection for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-target-selection) | configuration | 0.60 | Details manual vs query-based target selection and dynamic resolution at run time; likely includes specific query syntax and configuration options unique to Chaos Studio. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Uninstall the Chaos Studio agent (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-agent-uninstall) | 0.50 | Uninstall instructions are likely procedural (portal/CLI steps) without extensive configuration tables, limits, or error mappings; summary doesn’t indicate deep expert-only details. |
| [Agent overview for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-agent-overview) | 0.40 | Agent overview is primarily conceptual (how the agent injects faults, management differences) without clear indication of detailed configs, limits, or error mappings from the summary. |
| [Configure dynamic targets with Azure CLI (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-tutorial-dynamic-target-cli) | 0.40 | Tutorial-style content showing how to configure dynamic targets and run a zone shutdown via CLI. While it includes commands, it appears as a step-by-step tutorial rather than a comprehensive configuration reference (no broad parameter tables or option matrices). It doesn’t clearly meet the configuration or other sub-skill detection criteria. |
| [Faults and actions for Experiments (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-faults-actions) | 0.40 | Explains faults and actions concepts (continuous vs discrete, delays, properties); likely conceptual patterns rather than product-specific config tables or limits. |
| [Quickstart: Create a Workspace and run a Scenario](https://learn.microsoft.com/en-us/azure/chaos-studio/quickstart-create-workspace) | 0.40 | Quickstart tutorial flow; likely step-by-step creation and first run, but not focused on detailed configuration matrices or error mappings. |
| [Scenario reports in Chaos Studio Workspaces](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-scenario-reports) | 0.40 | Describes scenario reports conceptually (action status, duration, affected resources). Summary doesn’t show product-specific config tables, limits, or error codes; more of a feature explanation. |
| [Tutorial: Run a PostgreSQL zone-down failover Scenario](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-tutorial-postgresql-failover) | 0.40 | Step-by-step tutorial for a PostgreSQL failover scenario. Tutorials generally show how to run a single example rather than enumerating product-wide limits, config matrices, or troubleshooting codes. |
| [Tutorial: Test AKS zone resilience with a Scenario](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-tutorial-sample-app) | 0.40 | Tutorial for testing AKS zone resilience; primarily a walkthrough, not a reference of limits, configs, or error mappings. |
| [Chaos Studio Workspaces overview](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-workspaces-overview) | 0.30 | Overview of Chaos Studio Workspaces and basic concepts; no detailed limits, RBAC roles, config tables, or error codes visible in the summary. |
| [Chaos engineering and resilience in Azure](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-chaos-engineering-overview) | 0.30 | Conceptual overview of chaos engineering and resilience; lacks product-specific numeric limits or configuration matrices. |
| [Experiments (classic) overview](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-chaos-experiments) | 0.30 | Conceptual overview of Experiments (classic) and components; primarily descriptive without detailed limits, configs, or troubleshooting mappings. |
| [Quickstart: Create and run an experiment (classic)](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-quickstart-azure-portal) | 0.30 | Quickstart tutorial for creating and running a simple experiment; step-by-step example rather than a reference of configs, limits, or troubleshooting. |
| [Scenarios and outage templates for Chaos Studio Workspaces](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-scenarios) | 0.30 | Lists scenario types and outage templates conceptually; summary doesn’t indicate numeric limits, config parameters, or troubleshooting mappings. |
| [What is Azure Chaos Studio?](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-overview) | 0.20 | High-level service overview of Azure Chaos Studio and its resource models. No indication of detailed limits, config tables, or troubleshooting content in the summary. |
