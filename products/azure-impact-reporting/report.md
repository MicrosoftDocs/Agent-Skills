---
generated_at: '2026-12-15'
category_descriptions:
  integrations: Patterns and APIs to integrate Azure Impact Reporting with Monitor
    alerts, Logic Apps, Service Health, and Resource Graph for automated impact capture
    and insights.
  troubleshooting: Diagnosing and fixing Azure Impact Reporting connector issues,
    including connection failures, data sync problems, configuration errors, and steps
    to resolve common troubleshooting scenarios.
  configuration: 'Configuring Azure Impact Reporting and HPC Guest Health: setting
    up Monitor connectors, VM reporting, diagnostic logs, and selecting valid impact/health
    categories.'
skill_description: Expert knowledge for Azure Impact Reporting development including
  troubleshooting, configuration, and integrations & coding patterns. Use when wiring
  Impact Reporting to Monitor alerts, Logic Apps, Service Health, Resource Graph,
  VM health, or HPC Guest Health, and other Azure Impact Reporting related development
  tasks. Not for Azure Carbon Optimization (use azure-carbon-optimization), Cost Management
  (use azure-cost-management), Azure Monitor (use azure-monitor).
use_when: Use when wiring Impact Reporting to Monitor alerts, Logic Apps, Service
  Health, Resource Graph, VM health, or HPC Guest Health, and other Azure Impact Reporting
  related development tasks.
confusable_not_for: Not for Azure Carbon Optimization (use azure-carbon-optimization),
  Cost Management (use azure-cost-management), Azure Monitor (use azure-monitor).
---
# Azure Impact Reporting Crawl Report

## Summary

- **Total Pages**: 15
- **Fetched**: 15
- **Fetch Failed**: 0
- **Classified**: 10
- **Unclassified**: 5

### Incremental Update
- **New Pages**: 0
- **Updated Pages**: 10
- **Unchanged**: 5
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-impact-reporting/azure-impact-reporting.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| configuration | 5 | 33.3% |
| integrations | 4 | 26.7% |
| troubleshooting | 1 | 6.7% |
| *(Unclassified)* | 5 | 33.3% |

## Changes

### Updated Pages

- [Overview](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/overview)
  - Updated: 2025-10-20T22:03:00.000Z → 2026-11-19T23:01:00.000Z
- [Report a resource impact](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/report-impact)
  - Updated: 2025-10-20T22:03:00.000Z → 2026-11-18T08:00:00.000Z
- [View reported impacts](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/view-impact-insights)
  - Updated: 2026-05-26T22:10:00.000Z → 2026-11-18T08:00:00.000Z
- [Report impacts by using a logic app](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/creating-logic-app)
  - Updated: 2025-10-20T22:03:00.000Z → 2026-11-19T23:01:00.000Z
- [View allowed impact categories](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/view-impact-categories)
  - Updated: 2025-10-20T22:03:00.000Z → 2026-11-19T23:01:00.000Z
- [Overview](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/azure-monitor-connector)
  - Updated: 2025-10-20T22:03:00.000Z → 2026-11-19T23:01:00.000Z
- [Create an impact connector for Azure Monitor alerts](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/create-azure-monitor-connector)
  - Updated: 2025-10-20T22:03:00.000Z → 2026-11-19T08:00:00.000Z
- [Troubleshoot impact connectors for Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/connectors-troubleshooting-guide)
  - Updated: 2025-10-20T22:03:00.000Z → 2026-11-19T08:00:00.000Z
- [FAQ for impact connectors](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/connectors-faq)
  - Updated: 2025-10-20T22:03:00.000Z → 2026-11-19T23:01:00.000Z
- [FAQ for Azure Impact Reporting](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/faq)
  - Updated: 2025-10-20T22:03:00.000Z → 2026-11-19T23:01:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Impact categories](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/guest-health-impact-categories) | configuration | 0.80 | Specifies that impact categories must start with 'Resource.HPC' and mentions three main types. This is concrete, product-specific configuration data about allowed category values. |
| [Troubleshoot impact connectors for Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/connectors-troubleshooting-guide) | troubleshooting | 0.80 | Explicitly a troubleshooting guide for connector creation issues. Expected to list specific error messages/codes, causes, and resolutions unique to Impact Reporting connectors. |
| [Create an impact connector for Azure Monitor alerts](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/create-azure-monitor-connector) | configuration | 0.70 | Outlines connector creation process and requirements via Azure CLI, PowerShell, and portal. Likely includes specific resource properties, required fields, and configuration options unique to Impact Reporting connectors. |
| [Log Upload for Guest Health Reporting](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/guest-health-log-upload) | configuration | 0.70 | Explains how to upload a log file and reference it via LogUrl in the additionalProperties section of a Guest Health Report request. The page contains product-specific request schema details and required parameter usage for Azure HPC Guest Health Reporting, which fits the configuration sub-skill. |
| [Overview](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/azure-monitor-connector) | integrations | 0.70 | Explains how the Azure Impact Reporting connector integrates with Azure Monitor alerts, including connector behavior and mapping from alerts to impact reports. Contains product-specific integration mechanics and parameters. |
| [Report impacts by using a logic app](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/creating-logic-app) | integrations | 0.70 | Shows how to build a Logic App workflow that queries a data source on a schedule and submits impact reports via REST API. Contains product-specific workflow configuration, connector usage, and API payload details. |
| [Report node health](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/guest-health-impact-report) | configuration | 0.70 | The page describes how to use Guest Health Reporting for Azure HPC/supercomputing VMs, which typically includes product-specific configuration steps, parameters, and required settings unique to this preview feature (for example, how to emit health signals from the guest to Azure and any required agent or endpoint configuration). These details are not generic knowledge and qualify as expert, product-specific configuration guidance. |
| [View allowed impact categories](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/view-impact-categories) | configuration | 0.70 | Provides the full list of valid impact categories and how to choose them. This is a product-specific configuration domain (allowed values for a required field) that an LLM wouldn’t know from training. |
| [Report a resource impact](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/report-impact) | integrations | 0.65 | Describes concrete ways to report impacts using Azure Service Health, REST API, and Azure Monitor connector. Likely includes request schema, required fields, and API-specific parameters that are product-specific integration details. |
| [View reported impacts](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/view-impact-insights) | integrations | 0.60 | Explains how to retrieve impact reports and insights through REST API, Azure Resource Graph Explorer, and portal. This typically includes API endpoints, query parameters, and Resource Graph query patterns that are product-specific. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [FAQ for impact connectors](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/connectors-faq) | 0.40 | FAQ about connectors is likely high-level Q&A; summary doesn’t indicate detailed error codes, configuration tables, or limits. Without clear evidence of expert-level specifics, it’s treated as non-expert content. |
| [FAQ for Azure Impact Reporting](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/faq) | 0.30 | General FAQ for Azure Impact Reporting; summary suggests conceptual and usage questions rather than detailed limits, configuration parameters, or troubleshooting mappings. |
| [FAQ for Guest Health Reporting](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/guest-health-faq) | 0.20 | FAQ pages often mix conceptual and basic usage questions; from the description there is no indication of specific limits, configuration tables, error codes, or decision matrices. It likely does not meet the expert-knowledge criteria for any sub-skill type. |
| [Overview](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/guest-health-overview) | 0.20 | Overview of Guest Health Reporting without visible concrete limits, configs, or error mappings; appears conceptual/introductory rather than detailed expert guidance. |
| [Overview](https://learn.microsoft.com/en-us/azure/azure-impact-reporting/overview) | 0.20 | Overview of Azure Impact Reporting capabilities and preview status; no detailed limits, configuration parameters, error codes, or decision matrices. |
