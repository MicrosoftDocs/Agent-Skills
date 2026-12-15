---
generated_at: '2026-12-15'
category_descriptions:
  configuration: 'Configuring Oracle workload views in Azure: advisor recommendations,
    deviation alerts, health signals/thresholds, resource-to-component mapping, and
    observability setup.'
  best-practices: Validating and managing configuration checks for Oracle workloads
    on Azure, including how to apply, review, and maintain best-practice compliance
    for Oracle deployments.
  limits-quotas: FAQs and constraints for Azure Workload Center for Oracle, including
    supported scenarios, limitations, quotas, and configuration boundaries for Oracle
    on Azure.
  security: 'Setting up security for Oracle on Azure: required permissions/prereqs
    for enrollment and configuring Oracle TDE encryption keys with Azure Key Vault.'
  troubleshooting: 'Diagnosing and fixing Oracle Database@Azure issues: VM impact
    analysis, config drift via Run Oracle Agent, common DB@Azure errors, and proximity
    placement group troubleshooting.'
  integrations: Configuring Oracle Exadata log export to Azure Monitor and Microsoft
    Sentinel, including pipelines, data formats, and setup for monitoring and security
    analytics.
skill_description: Expert knowledge for Azure Oracle development including troubleshooting,
  best practices, limits & quotas, security, configuration, and integrations & coding
  patterns. Use when configuring Oracle workload views, TDE with Key Vault, DB@Azure
  drift checks, or Exadata logs to Azure Monitor/Sentinel, and other Azure Oracle
  related development tasks. Not for Azure SQL Database (use azure-sql-database),
  Azure SQL Managed Instance (use azure-sql-managed-instance), SQL Server on Azure
  Virtual Machines (use azure-sql-virtual-machines), SAP HANA on Azure Large Instances
  (use azure-sap).
use_when: Use when configuring Oracle workload views, TDE with Key Vault, DB@Azure
  drift checks, or Exadata logs to Azure Monitor/Sentinel, and other Azure Oracle
  related development tasks.
confusable_not_for: Not for Azure SQL Database (use azure-sql-database), Azure SQL
  Managed Instance (use azure-sql-managed-instance), SQL Server on Azure Virtual Machines
  (use azure-sql-virtual-machines), SAP HANA on Azure Large Instances (use azure-sap).
---
# Azure Oracle Crawl Report

## Summary

- **Total Pages**: 31
- **Fetched**: 31
- **Fetch Failed**: 0
- **Classified**: 15
- **Unclassified**: 16

### Incremental Update
- **New Pages**: 19
- **Updated Pages**: 0
- **Unchanged**: 12
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-oracle/azure-oracle.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| best-practices | 2 | 6.5% |
| configuration | 5 | 16.1% |
| integrations | 1 | 3.2% |
| limits-quotas | 1 | 3.2% |
| security | 2 | 6.5% |
| troubleshooting | 4 | 12.9% |
| *(Unclassified)* | 16 | 51.6% |

## Changes

### New Pages

- [Overview](https://learn.microsoft.com/en-us/azure/oracle/overview)
- [Discovery and resource association](https://learn.microsoft.com/en-us/azure/oracle/discovery-resource-association)
- [Workload health observability](https://learn.microsoft.com/en-us/azure/oracle/workload-health-observability)
- [Azure Copilot Run Oracle Agent](https://learn.microsoft.com/en-us/azure/oracle/run-oracle-agent)
- [Configuration validation](https://learn.microsoft.com/en-us/azure/oracle/configuration-validation)
- [Permissions and prerequisites](https://learn.microsoft.com/en-us/azure/oracle/get-started-prerequisites-permissions)
- [Enroll an Oracle system](https://learn.microsoft.com/en-us/azure/oracle/enroll-oracle-system)
- [Manage an Oracle workload (Preview)](https://learn.microsoft.com/en-us/azure/oracle/manage-oracle-workload-virtual)
- [Get started with Run Oracle Agent](https://learn.microsoft.com/en-us/azure/oracle/run-oracle-agent-get-started)
- [Get started with configuration validation](https://learn.microsoft.com/en-us/azure/oracle/configuration-validation-get-started)
- [Review configuration findings and manage checks](https://learn.microsoft.com/en-us/azure/oracle/review-configuration-findings)
- [Configuration deviation notifications](https://learn.microsoft.com/en-us/azure/oracle/configuration-deviation-notifications)
- [View Advisor recommendations](https://learn.microsoft.com/en-us/azure/oracle/advisor-recommendations)
- [View health of a WVI](https://learn.microsoft.com/en-us/azure/oracle/view-workload-health)
- [Manage and customize health](https://learn.microsoft.com/en-us/azure/oracle/manage-workload-health)
- [Investigate configuration deviations](https://learn.microsoft.com/en-us/azure/oracle/investigate-configuration-deviations)
- [Perform impact analysis](https://learn.microsoft.com/en-us/azure/oracle/impact-analysis)
- [Supported resources](https://learn.microsoft.com/en-us/azure/oracle/supported-resources)
- [FAQ](https://learn.microsoft.com/en-us/azure/oracle/faq)

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Manage Oracle TDE with Azure Key Vault](https://learn.microsoft.com/en-us/azure/oracle/oracle-db/manage-oracle-transparent-data-encryption-azure-key-vault) | security | 0.85 | Step-by-step integration of Oracle TDE with Azure Key Vault will include specific Key Vault tiers, access policies, and security configuration parameters unique to this integration. |
| [Known issues](https://learn.microsoft.com/en-us/azure/oracle/oracle-db/oracle-database-known-issues) | troubleshooting | 0.80 | Known-issues article will map specific symptoms and issues to causes and resolutions, often with product-specific behaviors and workarounds. |
| [Supported resources](https://learn.microsoft.com/en-us/azure/oracle/supported-resources) | configuration | 0.80 | Provides a table of which Azure resource types each component type supports. This is detailed configuration/compatibility information unique to the product, useful for correctly configuring WVIs. |
| [Manage and customize health](https://learn.microsoft.com/en-us/azure/oracle/manage-workload-health) | configuration | 0.75 | Describes changing signal thresholds, adding signals, and customizing the health model. This is detailed configuration of monitoring parameters and allowed values, fitting configuration. |
| [Perform impact analysis](https://learn.microsoft.com/en-us/azure/oracle/impact-analysis) | troubleshooting | 0.75 | Describes using Run Oracle Agent to identify which VMs and components were affected by platform events like restarts or migrations. This is a product-specific troubleshooting workflow mapping symptoms to impacted resources and causes. |
| [Configuration deviation notifications](https://learn.microsoft.com/en-us/azure/oracle/configuration-deviation-notifications) | configuration | 0.70 | Explains how to set up configuration deviation notifications for a WVI and how they are indicated (Deviation alert field). This is specific notification/alert configuration for the product. |
| [Configuration validation](https://learn.microsoft.com/en-us/azure/oracle/configuration-validation) | best-practices | 0.70 | Describes checking Oracle workload configuration against Azure and Oracle-on-Azure recommended practices and how checks apply per resource. This is product-specific guidance on recommended configurations and deviations, aligning with best-practices. |
| [FAQ](https://learn.microsoft.com/en-us/azure/oracle/faq) | limits-quotas | 0.70 | FAQ likely includes supported regions and other explicit constraints or limits (such as preview scope, supported scenarios). These are product-specific limits/constraints not generally known, fitting limits-quotas. |
| [Investigate configuration deviations](https://learn.microsoft.com/en-us/azure/oracle/investigate-configuration-deviations) | troubleshooting | 0.70 | Focuses on using Copilot to analyze configuration validation results, summarize deviations, and provide detailed information. This is symptom (deviation) → analysis → resolution guidance specific to this product, fitting troubleshooting. |
| [Oracle Exadata Database on Dedicated Infrastructure Logs on Azure for Enhanced Observability](https://learn.microsoft.com/en-us/azure/oracle/oracle-db/oracle-exadata-database-dedicated-infrastructure-logs) | integrations | 0.70 | Explains how to send Oracle Exadata Database Service@Azure logs to Log Analytics, Azure Monitor, and Sentinel; likely includes workspace configuration, data types, and product-specific logging parameters. |
| [Permissions and prerequisites](https://learn.microsoft.com/en-us/azure/oracle/get-started-prerequisites-permissions) | security | 0.70 | Covers required preview access, resource provider registrations, and permissions for users and managed identities. This is product-specific IAM/RBAC and access configuration, fitting the security category. |
| [Azure proximity placement groups with Oracle AI Database@Azure](https://learn.microsoft.com/en-us/azure/oracle/oracle-db/proximity-placement-groups-with-oracle) | troubleshooting | 0.68 | The article focuses on PPG-specific requirements, resource relationships, Azure design considerations, validation checks, and common troubleshooting actions for Exadata Database Service on Dedicated Infrastructure. These are product- and scenario-specific details (including validation steps and troubleshooting flows) that go beyond generic knowledge. The presence of structured troubleshooting guidance (symptom → checks → actions) for this specific Oracle-on-Azure configuration aligns best with the troubleshooting sub-skill. |
| [Review configuration findings and manage checks](https://learn.microsoft.com/en-us/azure/oracle/review-configuration-findings) | best-practices | 0.65 | Guides enabling/disabling checks, investigating deviations, and using Copilot for resolution steps. Contains product-specific guidance on handling configuration findings and edge cases, aligning with best-practices. |
| [Workload health observability](https://learn.microsoft.com/en-us/azure/oracle/workload-health-observability) | configuration | 0.65 | Describes health models, entities, signals, metrics, and thresholds for Oracle workloads using Azure Monitor health models. This typically includes product-specific signal/threshold definitions and health state configuration, fitting configuration of monitoring settings. |
| [View Advisor recommendations](https://learn.microsoft.com/en-us/azure/oracle/advisor-recommendations) | configuration | 0.60 | Shows how Advisor recommendations are surfaced for WVI resources. While partially UI-focused, it exposes product-specific integration behavior and how recommendations are accessed/configured in this context. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Azure Copilot Run Oracle Agent](https://learn.microsoft.com/en-us/azure/oracle/run-oracle-agent) | 0.40 | Defines what the Run Oracle Agent is and supported scenarios; summary suggests capabilities but not detailed parameters, error codes, or configuration tables. |
| [Enroll an Oracle system](https://learn.microsoft.com/en-us/azure/oracle/enroll-oracle-system) | 0.40 | How-to enroll an Oracle system and map resources via queries or manual selection; likely procedural without detailed config parameter tables or limits. |
| [Onboard Oracle Database@Azure](https://learn.microsoft.com/en-us/azure/oracle/oracle-db/onboard-oracle-database) | 0.40 | Onboarding article focused on purchase and initial setup; summary does not indicate detailed configuration tables, limits, or troubleshooting content. |
| [Region availability](https://learn.microsoft.com/en-us/azure/oracle/oracle-db/oracle-database-regions) | 0.40 | Region availability list is essentially a location matrix, not a limits/quotas, configuration, or decision-making guide with thresholds. |
| [View health of a WVI](https://learn.microsoft.com/en-us/azure/oracle/view-workload-health) | 0.35 | Explains where to see health state in the WVI overview; appears to be basic navigation rather than detailed health model configuration or limits. |
| [Discovery and resource association](https://learn.microsoft.com/en-us/azure/oracle/discovery-resource-association) | 0.30 | Explains discovery and resource association conceptually; likely describes how context is built but not with detailed config tables or limits. |
| [FAQs](https://learn.microsoft.com/en-us/azure/oracle/oracle-db/faq-oracle-database-azure) | 0.30 | FAQ format; summary does not indicate presence of specific error codes, limits tables, or configuration parameter references beyond general Q&A. |
| [Get started](https://learn.microsoft.com/en-us/azure/oracle/oracle-db/oracle-database-get-started) | 0.30 | Getting started/purchase/onboarding overview; likely procedural steps but not detailed configuration tables, limits, or troubleshooting mappings. |
| [Get started with Run Oracle Agent](https://learn.microsoft.com/en-us/azure/oracle/run-oracle-agent-get-started) | 0.30 | Getting started with Run Oracle Agent and starting a conversation; summary suggests usage instructions, not deep config or troubleshooting details. |
| [Get started with configuration validation](https://learn.microsoft.com/en-us/azure/oracle/configuration-validation-get-started) | 0.30 | Shows how to open configuration validation results; references conceptual article for how checks work, but this page itself is basic navigation/usage. |
| [Manage an Oracle workload (Preview)](https://learn.microsoft.com/en-us/azure/oracle/manage-oracle-workload-virtual) | 0.30 | Describes managing WVI components and resources (add/update/delete); appears to be UI/task guidance rather than detailed configuration or limits. |
| [Network planning](https://learn.microsoft.com/en-us/azure/oracle/oracle-db/oracle-database-network-plan) | 0.30 | Summary only indicates high-level network planning and topology concepts for Oracle AI Database@Azure; no visible evidence of specific numeric limits, configuration parameter tables, or detailed error/decision matrices that would qualify as expert knowledge under the defined sub-skill types. |
| [Overview](https://learn.microsoft.com/en-us/azure/oracle/overview) | 0.20 | High-level overview of Azure Workload Center for Oracle and WVIs; no concrete limits, configs, error codes, or decision matrices. |
| [Support](https://learn.microsoft.com/en-us/azure/oracle/oracle-db/oracle-database-support) | 0.20 | Support scope and procedures; no technical configuration parameters, limits, or troubleshooting mappings with error codes. |
| [Overview](https://learn.microsoft.com/en-us/azure/oracle/oracle-azure-overview) | 0.10 | High-level overview of Oracle options on Azure; no concrete limits, configs, error codes, or decision matrices. |
| [Overview](https://learn.microsoft.com/en-us/azure/oracle/oracle-db/database-overview) | 0.10 | Page is an overview of Oracle AI Database@Azure describing what the service is and high-level positioning; no numeric limits, configuration tables, error codes, or detailed decision matrices are evident. |
