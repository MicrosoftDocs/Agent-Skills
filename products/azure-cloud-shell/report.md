---
generated_at: '2026-12-20'
category_descriptions:
  troubleshooting: Diagnosing and fixing common Cloud Shell errors, storage and connectivity
    issues, and troubleshooting deployments when Cloud Shell is used inside private
    VNets.
  limits-quotas: Details on Cloud Shell session duration, resource and storage limits,
    quotas, and how these constraints affect usage and persistence of files and settings.
  security: 'Securing Cloud Shell storage: configuring shared storage safely, using
    private endpoints, and setting RBAC for VNet-based Cloud Shell deployments.'
  deployment: Guidance for deploying Azure Cloud Shell inside a private virtual network,
    including required network setup, connectivity, and configuration steps.
  architecture-patterns: Designing secure, private access to Azure Cloud Shell from
    virtual networks, including network architecture, connectivity options, and required
    endpoints/configuration.
skill_description: Expert knowledge for Azure Cloud Shell development including troubleshooting,
  architecture & design patterns, limits & quotas, security, and deployment. Use when
  configuring Cloud Shell storage, private VNet access, RBAC, session persistence,
  or required endpoints, and other Azure Cloud Shell related development tasks. Not
  for Azure Portal (use azure-portal), Azure Virtual Machines (use azure-virtual-machines),
  Azure App Service (use azure-app-service), Azure Functions (use azure-functions).
use_when: Use when configuring Cloud Shell storage, private VNet access, RBAC, session
  persistence, or required endpoints, and other Azure Cloud Shell related development
  tasks.
confusable_not_for: Not for Azure Portal (use azure-portal), Azure Virtual Machines
  (use azure-virtual-machines), Azure App Service (use azure-app-service), Azure Functions
  (use azure-functions).
---
# Azure Cloud Shell Crawl Report

## Summary

- **Total Pages**: 18
- **Fetched**: 18
- **Fetch Failed**: 0
- **Classified**: 8
- **Unclassified**: 10

### Incremental Update
- **New Pages**: 0
- **Updated Pages**: 3
- **Unchanged**: 15
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-cloud-shell/azure-cloud-shell.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 1 | 5.6% |
| deployment | 1 | 5.6% |
| limits-quotas | 1 | 5.6% |
| security | 3 | 16.7% |
| troubleshooting | 2 | 11.1% |
| *(Unclassified)* | 10 | 55.6% |

## Changes

### Updated Pages

- [Release notes](https://learn.microsoft.com/en-us/azure/cloud-shell/release-notes)
  - Updated: 2026-10-30T22:14:00.000Z → 2026-12-17T08:00:00.000Z
- [Deploy using quickstart templates](https://learn.microsoft.com/en-us/azure/cloud-shell/vnet/deployment)
  - Updated: 2026-10-28T08:00:00.000Z → 2026-12-17T08:00:00.000Z
- [Troubleshoot Azure Cloud Shell in a virtual network](https://learn.microsoft.com/en-us/azure/cloud-shell/vnet/troubleshooting)
  - Updated: 2026-11-10T18:11:00.000Z → 2026-12-18T18:13:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Allow multiple users to use a single storage account and file share](https://learn.microsoft.com/en-us/azure/cloud-shell/security/how-to-support-multiple-users) | security | 0.80 | Describes non-default security configuration to allow multiple users to share a storage account/file share, including security implications and required changes—product-specific IAM/storage security guidance. |
| [Troubleshoot Azure Cloud Shell in a virtual network](https://learn.microsoft.com/en-us/azure/cloud-shell/vnet/troubleshooting) | troubleshooting | 0.80 | The article is explicitly a troubleshooting guide for Cloud Shell in a private VNet. Such pages typically contain symptom-based guidance, specific causes, and resolutions unique to this deployment scenario, qualifying as product-specific troubleshooting knowledge. |
| [Assign necessary permissions to prepare for Network Profile deprecation](https://learn.microsoft.com/en-us/azure/cloud-shell/vnet/migrate-container-permissions) | security | 0.78 | Page gives product-specific RBAC guidance for Azure Cloud Shell when Azure Container Instances network profiles are deprecated, including the exact role name (Network Contributor) that must be assigned to the Container Instances service and how to configure permissions for the new infrastructure. This is concrete, service-specific security configuration rather than a generic overview. |
| [FAQ & Troubleshooting](https://learn.microsoft.com/en-us/azure/cloud-shell/faq-troubleshooting) | troubleshooting | 0.78 | FAQ-style page specifically focused on troubleshooting Cloud Shell, likely listing concrete error messages (for example, storage mount failures, connection errors) and their resolutions, along with product-specific diagnostic steps. This fits the symptom → cause → solution pattern unique to Azure Cloud Shell rather than generic debugging advice. |
| [What is Azure Cloud Shell?](https://learn.microsoft.com/en-us/azure/cloud-shell/overview) | limits-quotas | 0.75 | Overview page but includes concrete expert-only limits: session timeout of 20 minutes without interactive activity and a fixed 5-GB file share for $HOME persistence. These are specific numerical constraints unique to Cloud Shell that match the limits-quotas criteria. |
| [Deploy using quickstart templates](https://learn.microsoft.com/en-us/azure/cloud-shell/vnet/deployment) | deployment | 0.70 | The article provides product-specific deployment steps and prerequisites for Cloud Shell in a VNet, including required RBAC role (Owner) and use of quickstart templates. This is deployment-focused guidance with Azure-specific requirements rather than generic tutorial content. |
| [Connect to storage using a private endpoint](https://learn.microsoft.com/en-us/azure/cloud-shell/vnet/how-to-use-private-endpoint-storage) | security | 0.65 | Explains connecting Cloud Shell storage via Azure private endpoint, including behavior where storage is only accessible from the VNet; this is product-specific security configuration for Private Link. |
| [Overview](https://learn.microsoft.com/en-us/azure/cloud-shell/vnet/overview) | architecture-patterns | 0.65 | Describes a specific pattern for running Cloud Shell inside a VNet to reach private resources, including when to use this pattern and trade-offs versus default hosted Cloud Shell; this is product-specific architecture guidance for network-isolated scenarios. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Get started](https://learn.microsoft.com/en-us/azure/cloud-shell/get-started/ephemeral) | 0.30 | Describes ephemeral sessions conceptually (no storage account, files deleted when session ends). The summary lacks specific configuration parameters, limits tables, or error codes; it’s a getting-started/tutorial-style explanation rather than expert configuration or limits content. |
| [Get started with existing storage account](https://learn.microsoft.com/en-us/azure/cloud-shell/get-started/existing-storage) | 0.30 | Similar to index 3 but for existing storage. The summary indicates a step-by-step guide, not detailed settings, limits, or troubleshooting information. No evidence of specific numeric quotas, config parameters, or error codes in the provided text. |
| [Get started with new storage account](https://learn.microsoft.com/en-us/azure/cloud-shell/get-started/new-storage) | 0.30 | Getting-started guide for using Cloud Shell with a new storage account. The summary doesn’t show detailed configuration tables, quotas, or product-specific best practices; it’s procedural onboarding content, not expert-level limits or configuration reference. |
| [Predictive IntelliSense in Cloud Shell](https://learn.microsoft.com/en-us/azure/cloud-shell/cloud-shell-predictive-intellisense) | 0.25 | Describes that Cloud Shell uses a specific PSReadLine version and Az.Tools.Predictor module with Predictive IntelliSense enabled by default. While product-specific, the summary doesn’t show detailed configuration options, parameter tables, or error codes; it’s mainly an informational overview. |
| [Azure Cloud Shell pricing](https://learn.microsoft.com/en-us/azure/cloud-shell/pricing) | 0.20 | Pricing overview stating Cloud Shell is free; no detailed tier matrices, numeric cost comparisons, or decision criteria are shown. |
| [Features & tools](https://learn.microsoft.com/en-us/azure/cloud-shell/features) | 0.20 | Feature overview without numeric limits, configuration tables, or product-specific troubleshooting; primarily conceptual description of capabilities. |
| [Persist files in storage](https://learn.microsoft.com/en-us/azure/cloud-shell/persisting-shell-storage) | 0.20 | Persisting storage overview/walkthrough; summary indicates conceptual and procedural guidance without detailed configuration tables, limits, or product-specific error mappings. |
| [Release notes](https://learn.microsoft.com/en-us/azure/cloud-shell/release-notes) | 0.20 | Release notes list changes, new features, and deprecations but (from the summary) do not expose specific limits, configuration tables, error codes, or other structured expert details; they are mostly change logs rather than reusable expert guidance. |
| [Use the window](https://learn.microsoft.com/en-us/azure/cloud-shell/use-the-shell-window) | 0.20 | Explains how to use the Cloud Shell window and toolbar. From the summary, it appears to be UI usage guidance without detailed configuration tables, limits, or troubleshooting mappings, so it doesn’t meet any expert-knowledge sub-skill criteria. |
| [Use the Cloud Shell editor](https://learn.microsoft.com/en-us/azure/cloud-shell/use-cloud-shell-editor) | - | Page is an overview of using the Azure Cloud Shell editor (Monaco-based) with general features like language highlighting, command palette, and file explorer. It doesn't list product-specific limits, configuration tables, error codes, or detailed settings beyond what a generic editor tutorial would cover. |
