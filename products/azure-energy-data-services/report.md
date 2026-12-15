---
generated_at: '2026-12-15'
category_descriptions:
  security: 'Securing Azure Energy Data Services: auth tokens, identities, entitlements,
    legal tags, encryption, API protection, Private Link, and access control for ADME
    and Analytics zones.'
  configuration: 'Configuring ADME operations: monitoring metrics, data partitioning,
    CORS, audit logging, and milestone upgrade settings for secure, scalable data
    management.'
  decision-making: Guidance on choosing ADME deployment tiers (Developer vs Standard)
    and checking which OSDU data/compute services and capabilities are available in
    each tier.
  integrations: Integrating ACZ/ADME data with Databricks, Fabric, Snowflake, external
    services, and Azure Monitor, plus calling DDMS APIs (Reservoir, Seismic, Well,
    Petrel) via cURL/CLI and file upload patterns
  deployment: Guides for deploying Azure Energy Data Services components, including
    Geospatial Consumption Zone on AKS and the OSDU Admin UI for Azure Data Manager
    for Energy administration
  architecture-patterns: Guidance on architecting resilient ADME deployments in Azure
    Energy Data Services, including zone redundancy, disaster recovery strategies,
    and high-availability design patterns.
  troubleshooting: Diagnosing and fixing manifest ingestion failures in Azure Data
    Manager for Energy using Airflow logs, including log analysis steps and common
    error patterns.
skill_description: Expert knowledge for Azure Energy Data Services development including
  troubleshooting, decision making, architecture & design patterns, security, configuration,
  integrations & coding patterns, and deployment. Use when securing ADME zones, configuring
  tokens/legal tags, calling DDMS APIs, or integrating with Databricks/Fabric, and
  other Azure Energy Data Services related development tasks. Not for Azure Health
  Data Services (use azure-health-data-services), Azure Data Manager for Agriculture
  (use azure-data-manager-for-agri), Azure Data Explorer (use azure-data-explorer),
  Azure Synapse Analytics (use azure-synapse-analytics).
use_when: Use when securing ADME zones, configuring tokens/legal tags, calling DDMS
  APIs, or integrating with Databricks/Fabric, and other Azure Energy Data Services
  related development tasks.
confusable_not_for: Not for Azure Health Data Services (use azure-health-data-services),
  Azure Data Manager for Agriculture (use azure-data-manager-for-agri), Azure Data
  Explorer (use azure-data-explorer), Azure Synapse Analytics (use azure-synapse-analytics).
---
# Azure Energy Data Services Crawl Report

## Summary

- **Total Pages**: 64
- **Fetched**: 64
- **Fetch Failed**: 0
- **Classified**: 42
- **Unclassified**: 22

### Incremental Update
- **New Pages**: 0
- **Updated Pages**: 2
- **Unchanged**: 62
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-energy-data-services/azure-energy-data-services.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 1 | 1.6% |
| configuration | 5 | 7.8% |
| decision-making | 2 | 3.1% |
| deployment | 1 | 1.6% |
| integrations | 19 | 29.7% |
| security | 13 | 20.3% |
| troubleshooting | 1 | 1.6% |
| *(Unclassified)* | 22 | 34.4% |

## Changes

### Updated Pages

- [Set up Private Links](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-set-up-private-links)
  - Updated: 2024-09-27T11:13:00.000Z → 2026-11-10T06:18:00.000Z
- [Release notes](https://learn.microsoft.com/en-us/azure/energy-data-services/release-notes)
  - Updated: 2026-10-30T16:23:00.000Z → 2026-11-14T08:00:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Troubleshooting manifest ingestion](https://learn.microsoft.com/en-us/azure/energy-data-services/troubleshoot-manifest-ingestion) | troubleshooting | 0.80 | Explicitly a troubleshooting article for manifest ingestion using Airflow task logs. Likely includes symptom → cause → solution mappings, log locations, and possibly error messages specific to this product’s ingestion workflows. |
| [Monitoring data reference](https://learn.microsoft.com/en-us/azure/energy-data-services/concepts-monitor-data-reference) | configuration | 0.78 | A 'monitoring data reference' page for a specific Azure service typically lists all available metrics, dimensions, and log categories with exact names, units, and sometimes default behaviors. These are product-specific configuration/telemetry fields that LLMs are unlikely to know from training and are used to configure Azure Monitor queries and alerts, fitting the configuration sub-skill. |
| [Airflow task logs integration with Azure Monitor](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-integrate-airflow-logs-with-azure-monitor) | integrations | 0.75 | How-to for exporting Airflow logs to Azure Monitor; includes diagnostic settings, categories, and configuration parameters specific to ADME’s Airflow integration. |
| [Elastic logs integration with Azure Monitor](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-integrate-elastic-logs-with-azure-monitor) | integrations | 0.75 | Describes configuring Elasticsearch log export; likely includes specific diagnostic categories and settings unique to ADME. |
| [Integrate OSDU Service Logs with Azure Monitor](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-integrate-osdu-service-logs-with-azure-monitor) | integrations | 0.75 | Integration of OSDU service logs with Azure Monitor via diagnostic settings; includes product-specific log categories and configuration parameters. |
| [Publish Microsoft Azure Data Manager for Energy APIs to a secured API gateway](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-secure-apis) | security | 0.75 | Describes publishing APIs through Azure API Management with Private Link and removing public access. Likely includes specific security configuration steps, policies, and network/security settings unique to this integration. |
| [Connect Analytics Consumption Zone (ACZ) to Snowflake](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-connect-analytics-consumption-zone-to-snowflake) | integrations | 0.72 | The page describes a product-specific integration pattern between Azure Data Manager for Energy’s Analytics Consumption Zone data in Delta Lake on ADLS Gen2 and Snowflake using Delta Direct and Apache Iceberg. This is a concrete, service-specific integration scenario with configuration and usage details that go beyond generic knowledge, fitting the integrations sub-skill. |
| [Connect Analytics Consumption Zone (ACZ) to Azure Databricks](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-connect-analytics-consumption-zone-to-databricks) | integrations | 0.70 | Shows how to configure ACZ with Azure Databricks using external tables and Delta Lake. This is a concrete integration pattern with product-specific configuration and usage details. |
| [Connect Analytics Consumption Zone (ACZ) to Microsoft Fabric](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-connect-analytics-consumption-zone-to-fabric) | integrations | 0.70 | Step-by-step integration of ACZ (Delta data in ADLS Gen2) with Microsoft Fabric using OneLake shortcuts. Contains product-specific integration patterns and configuration details for connecting these services. |
| [Deploy Geospatial Consumption Zone (GCZ)](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-deploy-gcz) | deployment | 0.70 | Describes how to deploy the OSDU Geospatial Consumption Zone on AKS on top of Azure Data Manager for Energy. This is a product-specific deployment scenario that likely includes required components, versions, and constraints unique to this stack, which qualifies as deployment-focused expert knowledge beyond generic AKS deployment steps. |
| [Generate auth token](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-generate-auth-token) | security | 0.70 | Token generation for service principals and users is security/auth configuration. Likely includes specific endpoints, scopes, request parameters, and token lifetimes unique to this product, which are expert-level details. |
| [How to enable External Data Services (EDS)](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-enable-external-data-services) | integrations | 0.70 | Describes enabling EDS with managed identity and Key Vault; includes specific configuration parameters and identity settings. |
| [How to enable legal tags restricted COO](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-enable-legal-tags-restricted-country-of-origin) | security | 0.70 | How-to for enabling legal tag creation for restricted country-of-origin data likely includes specific security/authorization steps, role or permission requirements, and product-specific legal tag configuration details. |
| [How to enable the Analytics Consumption Zone (ACZ)](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-enable-analytics-consumption-zone) | security | 0.70 | How-to guide for enabling ACZ that includes detailed configuration of user-assigned managed identities, storage accounts, and permissions. These are product-specific security and access configurations (RBAC/permissions for ACZ) that go beyond generic knowledge. |
| [How to manage upgrade settings](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-manage-upgrade-settings) | configuration | 0.70 | Page is about viewing and managing upgrade settings, which implies specific configuration options controlling how milestone upgrades are applied. This is product-specific configuration behavior rather than a generic overview, fitting the configuration sub-skill. |
| [How to register External Data Services (EDS)](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-register-external-data-services) | integrations | 0.70 | How-to for registering external data services; likely includes configuration fields, endpoints, and constraints for EDS registrations. |
| [Manage ACLs](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-manage-acls) | security | 0.70 | How-to for managing ACLs on data records; involves product-specific ACL fields and allowed values. |
| [Manage legal tags](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-manage-legal-tags) | security | 0.70 | Legal tags govern data ingestion and access; article likely lists required properties and configuration patterns unique to this service. |
| [Manage permissions with Microsoft Entra ID groups](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-manage-microsoft-entra-id-groups) | security | 0.70 | Page describes using Microsoft Entra ID security groups with OSDU entitlement groups to manage permissions in Azure Data Manager for Energy. This likely includes specific entitlement group names, role mappings, and permission behaviors unique to this product, which are security-focused configuration details beyond generic IAM concepts. |
| [Manage users](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-manage-users) | security | 0.70 | Describes managing users and memberships in OSDU groups via Entitlements APIs; likely includes specific group names, API calls, and permission scopes. |
| [Schedule seismic analytics reports](https://learn.microsoft.com/en-us/azure/energy-data-services/tutorial-seismic-analytics) | integrations | 0.70 | Tutorial focuses on using the Seismic DDMS Analytics API with Azure Data Manager for Energy, including API operations, parameters, and SAS URL usage patterns that are product-specific integration details beyond generic knowledge. |
| [Set up Customer managed encryption keys (CMEK)](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-manage-data-security-and-encryption) | security | 0.70 | Page focuses on concrete security configuration for Azure Data Manager for Energy, including how to set up customer-managed keys and specific encryption options (encryption at rest, in transit, TLS/HTTPS, Microsoft-managed vs customer-managed keys). This is product-specific security guidance rather than a generic overview. |
| [Set up Lockbox](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-create-lockbox) | security | 0.70 | Explains how Lockbox requests are initiated and tracked for ADME; includes product-specific access control flows and settings. |
| [Set up Managed Identity](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-use-managed-identity) | security | 0.70 | How-to for using managed identities to access Azure Data Manager for Energy data/control planes from other Azure services. Likely includes product-specific scopes, endpoint URLs, and role/permission details that are configuration-level security knowledge, not just conceptual identity overview. |
| [Set up Private Links](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-set-up-private-links) | security | 0.70 | The page is a how-to guide for setting up Azure Private Link private endpoints specifically for Azure Data Manager for Energy. It likely includes product-specific steps, required resource types, endpoint configuration details, and access control implications unique to this service. These are concrete, security-related configuration instructions (network isolation, private IP usage, endpoint setup) that go beyond generic conceptual knowledge, but it does not focus on limits/quotas, deployment matrices, or troubleshooting error codes. |
| [Tier details](https://learn.microsoft.com/en-us/azure/energy-data-services/concepts-tier-details) | decision-making | 0.70 | Tier concepts for Developer vs Standard SKU; typically includes comparison of capabilities and constraints to guide tier selection. |
| [Upload large files using file service](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-upload-large-files-using-file-service) | integrations | 0.70 | Describes using a signed URL from the File API to upload ~5GB files to Blob Storage. This is an integration pattern with product-specific API usage, parameters, and possibly size-related constraints, fitting integrations & coding patterns. |
| [Use Analytics Consumption Zone (ACZ) APIs](https://learn.microsoft.com/en-us/azure/energy-data-services/tutorial-analytics-consumption-zone-apis) | integrations | 0.70 | A tutorial on using ACZ management APIs with cURL is likely to include concrete API endpoints, request/response schemas, required headers, and parameter names/values specific to Azure Data Manager for Energy, which fits the integrations & coding patterns criteria. |
| [Use Reservoir DDMS websocket APIs](https://learn.microsoft.com/en-us/azure/energy-data-services/tutorial-reservoir-ddms-websocket) | integrations | 0.70 | Websocket API usage is highly product-specific; likely includes endpoint URLs, message formats, and connection parameters. |
| [Use Rock and Fluid Samples DDMS APIs](https://learn.microsoft.com/en-us/azure/energy-data-services/tutorial-rock-and-fluid-samples-ddms) | integrations | 0.70 | End-to-end cURL interactions with RAFS DDMS endpoints; includes concrete API paths and request/response structures. |
| [Use Seismic Store DDMS sdutil](https://learn.microsoft.com/en-us/azure/energy-data-services/tutorial-seismic-ddms-sdutil) | integrations | 0.70 | Command-line tool usage for Seismic Store is product-specific integration; likely includes concrete CLI parameters, options, and patterns unique to this service. |
| [Analytics consumption zone entitlements export (preview)](https://learn.microsoft.com/en-us/azure/energy-data-services/concepts-analytics-consumption-zone-entitlements) | security | 0.65 | Describes how ACZ exports OSDU entitlement membership data and how it is used by downstream data/AI platforms. This is product-specific handling of entitlements/authorization data and export behavior, which qualifies as security-focused expert knowledge. |
| [Manage data partitions](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-add-more-data-partitions) | configuration | 0.65 | How-to for managing data partitions; likely includes specific partition configuration fields and constraints. |
| [Set up Resource sharing (CORS)](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-enable-cors) | configuration | 0.65 | CORS setup guides typically include specific configuration parameters (allowed origins, methods, headers) and how to apply them for this product. This is product-specific configuration detail beyond generic CORS concepts. |
| [Set up audit logs](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-manage-audit-logs) | configuration | 0.65 | Managing audit logs usually involves product-specific settings (log categories, destinations, schemas, enabling/disabling options). These are concrete configuration details unique to this service rather than generic logging concepts. |
| [Use Petrel DDMS APIs](https://learn.microsoft.com/en-us/azure/energy-data-services/tutorial-petrel-ddms) | integrations | 0.65 | Petrel DDMS API usage is a product-specific integration pattern with concrete REST details. |
| [Use Reservoir DDMS APIs](https://learn.microsoft.com/en-us/azure/energy-data-services/tutorial-reservoir-ddms-apis) | integrations | 0.65 | Article teaches how to read data from Reservoir DDMS REST APIs using curl, which implies specific API paths, query parameters, request/response formats, and product-specific configuration details. These are expert, product-specific integration patterns rather than generic REST usage, so it aligns with the integrations sub-skill. |
| [Use Seismic Store DDMS APIs](https://learn.microsoft.com/en-us/azure/energy-data-services/tutorial-seismic-ddms) | integrations | 0.65 | Tutorial for Seismic DDMS APIs with cURL implies specific REST endpoints, parameters, and request patterns unique to this product. |
| [Use Well Delivery DDMS APIs](https://learn.microsoft.com/en-us/azure/energy-data-services/tutorial-well-delivery-ddms) | integrations | 0.65 | Tutorial focuses on using Well Delivery DDMS REST APIs for Azure Data Manager for Energy with concrete HTTP requests (likely including product-specific endpoints, headers, payload schemas, and parameters). These API details and patterns are specific to this product and not generally known from training, fitting the integrations & coding patterns category better than generic how-to content. |
| [Use Wellbore DDMS APIs](https://learn.microsoft.com/en-us/azure/energy-data-services/tutorial-wellbore-ddms) | integrations | 0.65 | Shows how to work with Wellbore DDMS APIs via cURL; likely includes product-specific API paths and parameters. |
| [OSDU® services available on Azure Data Manager for Energy](https://learn.microsoft.com/en-us/azure/energy-data-services/osdu-services-on-adme) | decision-making | 0.60 | Service availability matrix between Azure Data Manager for Energy and community OSDU; helps decide which services/features can be used where. |
| [Reliability overview](https://learn.microsoft.com/en-us/azure/energy-data-services/reliability-energy-data-services) | architecture-patterns | 0.60 | Covers regional and cross-region resiliency patterns (zone-redundant instances, active-passive DR) specific to this service; likely includes concrete guidance on when to use each pattern. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Authentication](https://learn.microsoft.com/en-us/azure/energy-data-services/concepts-authentication) | 0.45 | Authentication concepts; likely explains flows and service principals at a high level without detailed parameter tables. |
| [Entitlements](https://learn.microsoft.com/en-us/azure/energy-data-services/concepts-entitlements) | 0.45 | Entitlement concepts; conceptual access management overview without specific RBAC role names or scopes in the summary. |
| [CSV parser ingestion](https://learn.microsoft.com/en-us/azure/energy-data-services/concepts-csv-parser-ingestion) | 0.40 | Conceptual description of CSV parser ingestion workflow; summary does not show concrete config tables or limits. |
| [Convert SEG-Y to ZGY](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-convert-segy-to-zgy) | 0.40 | Step-by-step conversion tutorial (SEG-Y to ZGY) without clear indication of product-specific configuration tables, limits, or error mappings. Appears more like a procedural guide than expert configuration/troubleshooting content. |
| [Convert SEG-Y to oVDS](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-convert-segy-to-ovds) | 0.40 | Similar to index 4, a conversion walkthrough (SEG-Y to oVDS). The summary suggests a procedural tutorial rather than detailed configuration parameters, limits, or troubleshooting mappings. |
| [Ingest CSV wellbore data](https://learn.microsoft.com/en-us/azure/energy-data-services/tutorial-csv-ingestion) | 0.40 | Tutorial for CSV ingestion; appears procedural without explicit config tables, limits, or product-specific gotchas in the summary. |
| [Ingest manifests](https://learn.microsoft.com/en-us/azure/energy-data-services/tutorial-manifest-ingestion) | 0.40 | Manifest ingestion tutorial; summary suggests workflow steps, not detailed configuration or limits. |
| [Manifest ingestion](https://learn.microsoft.com/en-us/azure/energy-data-services/concepts-manifest-ingestion) | 0.40 | Manifest ingestion concepts; appears conceptual without detailed parameters or quotas. |
| [Analytics consumption zone (ACZ)](https://learn.microsoft.com/en-us/azure/energy-data-services/concepts-analytics-consumption-zone) | 0.30 | Described as a concepts page explaining Analytics Consumption Zone; this is primarily architectural/overview content without clear indication of numeric limits, configuration tables, or detailed API/role references required for expert-knowledge classification. |
| [Create a Microsoft Azure Data Manager for Energy instance](https://learn.microsoft.com/en-us/azure/energy-data-services/quickstart-create-microsoft-energy-data-services-instance) | 0.30 | Quickstart creation guide; likely step-by-step portal usage without detailed configuration matrices or limits. |
| [Domain Data Management Services (DDMS)](https://learn.microsoft.com/en-us/azure/energy-data-services/concepts-ddms) | 0.30 | DDMS concepts article; conceptual extension model, not concrete config or troubleshooting. |
| [Indexing and search](https://learn.microsoft.com/en-us/azure/energy-data-services/concepts-index-and-search) | 0.30 | Index and search workflow concepts; high-level behavior, not configuration or limits. |
| [Monitor Azure Data Manager for Energy](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-monitor-data-manager-energy) | 0.30 | Described as an introductory 'start here' article explaining what monitoring data is available and how to view/analyze it. This is more of a conceptual/how-to overview for monitoring Azure Data Manager for Energy, not a detailed reference of metrics, limits, or configuration tables, so it likely lacks the specific expert-only details required. |
| [Restore a seismic dataset](https://learn.microsoft.com/en-us/azure/energy-data-services/tutorial-seismic-restore-dataset) | 0.30 | Tutorial-style walkthrough for restoring a seismic dataset; appears to be procedural steps without detailed limits, configuration tables, error-code mappings, or product-specific best-practice guidance that meets the expert-knowledge criteria. |
| [About Domain Data Management Services (DDMS)](https://learn.microsoft.com/en-us/azure/energy-data-services/overview-ddms) | 0.20 | Conceptual overview of domain data management services; no specific parameters, limits, or troubleshooting mappings. |
| [About Microsoft Azure Data Manager for Energy](https://learn.microsoft.com/en-us/azure/energy-data-services/overview-microsoft-energy-data-services) | 0.20 | High-level product overview without concrete limits, configs, or error details. |
| [Change tier for seismic workloads](https://learn.microsoft.com/en-us/azure/energy-data-services/tutorial-seismic-change-tier) | 0.20 | Tutorial-style guidance on changing storage tiers (Hot/Cool/Cold) for seismic datasets; no evidence of numeric limits, configuration parameter tables, error codes, or decision matrices with quantified trade-offs. Content appears conceptual/operational rather than detailed expert reference. |
| [Deploy OSDU Admin UI](https://learn.microsoft.com/en-us/azure/energy-data-services/how-to-deploy-osdu-admin-ui) | 0.20 | Appears to be a how-to deployment guide for the OSDU Admin UI on Azure Data Manager for Energy. Based on the summary, it likely focuses on step-by-step deployment instructions without detailed tier matrices, limits, configuration parameter tables, or error-code-based troubleshooting. Without evidence of specific numeric limits, config tables, or decision matrices, it doesn't meet the expert-knowledge criteria for any sub-skill type. |
| [Release notes](https://learn.microsoft.com/en-us/azure/energy-data-services/release-notes) | 0.20 | Release notes pages can contain expert details, but the provided summary only indicates general information about updates and timing, without specific limits, configuration parameters, error codes, or decision matrices. Based on the available description, it appears to be high-level release information rather than structured expert knowledge matching any sub-skill type. |
| [FAQ](https://learn.microsoft.com/en-us/azure/energy-data-services/faq-energy-data-services) | 0.10 | FAQ pages are typically high-level Q&A and conceptual clarifications. Based on the description, it likely covers general questions about Azure Data Manager for Energy rather than detailed limits, configuration parameters, error codes, or decision matrices, so it doesn’t meet the expert-knowledge criteria for any sub-skill type. |
| [Partners](https://learn.microsoft.com/en-us/azure/energy-data-services/resources-partner-solutions) | 0.10 | Partner solutions listing is marketing/ecosystem content, not technical configuration, limits, or troubleshooting guidance. |
| [Syncing reference data values](https://learn.microsoft.com/en-us/azure/energy-data-services/concepts-reference-data-values) | 0.10 | Described as an overview of reference data values and synchronization; no indication of detailed configuration tables, limits, or error mappings. |
