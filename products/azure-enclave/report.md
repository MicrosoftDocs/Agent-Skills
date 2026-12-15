---
generated_at: '2026-12-15'
category_descriptions:
  deployment: Deploying and migrating Azure resources into Enclave workloads using
    catalog templates, Bicep/ARM, CLI, including AVD, App Service, VPN/ExpressRoute,
    and common dependencies.
  configuration: 'Configuring Azure Enclave setup and governance: enclaves/communities,
    endpoints, networking/DNS, approvals, policies, maintenance, observability, and
    service catalog resources.'
  architecture-patterns: 'Architectural patterns for Azure Enclave apps: DMZ-based
    public access, planning AVD/AKS topologies, and designing hybrid setups with Azure
    Local.'
  security: RBAC, identities, encryption, guardrails, and policies to secure Azure
    Enclave resources (SQL, Storage, AKS, ACR, Cosmos DB, Key Vault, App Service,
    Service Bus) and set up governance/monitoring.
  best-practices: Design, security, and operational best practices for Azure Enclave,
    including secure architecture patterns and how to manage and harden admin VMs.
  decision-making: Guidance on designing and planning disaster recovery, backup, and
    failover strategies specifically for Azure Enclave workloads.
  limits-quotas: Naming rules for Azure Enclave resources plus quota limits, capacity
    constraints, and which regions/supporting SKUs are available.
  troubleshooting: Diagnosing and fixing common Azure Enclave setup, attestation,
    connectivity, and runtime errors, plus answers to frequently seen issues and troubleshooting
    steps.
skill_description: Expert knowledge for Azure Enclave development including troubleshooting,
  best practices, decision making, architecture & design patterns, limits & quotas,
  security, configuration, and deployment. Use when deploying enclave workloads, configuring
  communities/endpoints, securing AKS/SQL/Storage, or fixing attestation issues, and
  other Azure Enclave related development tasks. Not for Azure Confidential Computing
  (use azure-confidential-computing), Azure Attestation (use azure-attestation), Azure
  Dedicated HSM (use azure-dedicated-hsm), Azure Cloud Hsm (use azure-cloud-hsm).
use_when: Use when deploying enclave workloads, configuring communities/endpoints,
  securing AKS/SQL/Storage, or fixing attestation issues, and other Azure Enclave
  related development tasks.
confusable_not_for: Not for Azure Confidential Computing (use azure-confidential-computing),
  Azure Attestation (use azure-attestation), Azure Dedicated HSM (use azure-dedicated-hsm),
  Azure Cloud Hsm (use azure-cloud-hsm).
---
# Azure Enclave Crawl Report

## Summary

- **Total Pages**: 99
- **Fetched**: 99
- **Fetch Failed**: 0
- **Classified**: 55
- **Unclassified**: 44

### Incremental Update
- **New Pages**: 2
- **Updated Pages**: 15
- **Unchanged**: 82
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-enclave/azure-enclave.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 3 | 3.0% |
| best-practices | 2 | 2.0% |
| configuration | 16 | 16.2% |
| decision-making | 1 | 1.0% |
| deployment | 11 | 11.1% |
| limits-quotas | 2 | 2.0% |
| security | 19 | 19.2% |
| troubleshooting | 1 | 1.0% |
| *(Unclassified)* | 44 | 44.4% |

## Changes

### New Pages

- [Create a service catalog resource](https://learn.microsoft.com/en-us/azure/enclave/create-service-catalog-portal)
- [Managed resources in community and enclave resource groups](https://learn.microsoft.com/en-us/azure/enclave/managed-resources-community-enclave)

### Updated Pages

- [Create Domain Name Service forwarder](https://learn.microsoft.com/en-us/azure/enclave/create-domain-name-service-forwarder)
  - Updated: 2026-10-29T05:12:00.000Z → 2026-11-30T23:13:00.000Z
- [Create new Enclave Subnet](https://learn.microsoft.com/en-us/azure/enclave/create-new-enclave-subnet)
  - Updated: 2026-08-13T05:11:00.000Z → 2026-11-30T23:13:00.000Z
- [Deploy App Service Web App from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-app-service-web-app-service-catalog)
  - Updated: 2026-10-17T05:12:00.000Z → 2026-12-11T18:24:00.000Z
- [Deploy service catalog Template from Azure CLI](https://learn.microsoft.com/en-us/azure/enclave/deploy-template-service-catalog-azure-cli)
  - Updated: 2026-10-29T22:11:00.000Z → 2026-12-10T23:13:00.000Z
- [What is Azure Enclave?](https://learn.microsoft.com/en-us/azure/enclave/what-azure-enclave)
  - Updated: 2026-09-02T08:00:00.000Z → 2026-12-10T06:18:00.000Z
- [Why use Azure Enclave?](https://learn.microsoft.com/en-us/azure/enclave/why-azure-enclave)
  - Updated: 2026-10-01T22:10:00.000Z → 2026-12-01T08:00:00.000Z
- [Azure Enclave FAQs](https://learn.microsoft.com/en-us/azure/enclave/azure-enclave-faq)
  - Updated: 2026-09-22T17:11:00.000Z → 2026-12-10T06:18:00.000Z
- [Get started with Azure Enclave](https://learn.microsoft.com/en-us/azure/enclave/onboard)
  - Updated: 2026-09-22T17:11:00.000Z → 2026-12-10T06:18:00.000Z
- [Create an enclave](https://learn.microsoft.com/en-us/azure/enclave/create-enclave-portal)
  - Updated: 2026-09-10T08:00:00.000Z → 2026-11-30T23:13:00.000Z
- [What is an enclave?](https://learn.microsoft.com/en-us/azure/enclave/what-enclave)
  - Updated: 2026-08-04T08:00:00.000Z → 2026-11-30T23:13:00.000Z
- [What is the service catalog?](https://learn.microsoft.com/en-us/azure/enclave/what-service-catalog)
  - Updated: 2026-08-15T05:12:00.000Z → 2026-12-10T23:13:00.000Z
- [List of service catalog Templates](https://learn.microsoft.com/en-us/azure/enclave/list-service-catalog-templates)
  - Updated: 2026-07-01T12:55:00.000Z → 2026-12-10T23:13:00.000Z
- [Best practices](https://learn.microsoft.com/en-us/azure/enclave/best-practices)
  - Updated: 2026-09-16T08:00:00.000Z → 2026-12-01T08:00:00.000Z
- [Understand Domain Name Service](https://learn.microsoft.com/en-us/azure/enclave/understand-domain-name-service)
  - Updated: 2026-08-07T17:22:00.000Z → 2026-11-30T23:13:00.000Z
- [Use the service catalog to create Azure resources inside a workload](https://learn.microsoft.com/en-us/azure/enclave/1-4-use-service-catalog-create-azure-resources-workloads)
  - Updated: 2026-08-10T22:12:00.000Z → 2026-12-10T23:13:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Quotas and region availability](https://learn.microsoft.com/en-us/azure/enclave/quotas-region-availability) | limits-quotas | 0.95 | The page documents Azure Enclave default resource limits and quotas, including specific numerical limits for VM sizes and regional availability details, which are product- and time-specific values not reliably known from training. |
| [Troubleshoot guide](https://learn.microsoft.com/en-us/azure/enclave/troubleshoot) | troubleshooting | 0.90 | Dedicated troubleshooting article that will map Enclave-specific symptoms and errors to causes and resolutions, which is classic troubleshooting content. |
| [Naming rules and restrictions](https://learn.microsoft.com/en-us/azure/enclave/name-rules-restrictions-azure-enclave-resources) | limits-quotas | 0.85 | Explicitly lists allowed characters and name length constraints per resource type/API version; these are concrete numeric and format limits enforced by the service. |
| [Configure customer managed key encryption](https://learn.microsoft.com/en-us/azure/enclave/configure-customer-managed-key-encryption-within-enclave) | security | 0.82 | CMK configuration article details how to deploy customer-managed keys via a specific service catalog template and comply with Enclave’s default governance posture requiring CMK for all resources. It involves encryption modes, policy requirements, and product-specific security configuration, aligning with the security category. |
| [Best practices](https://learn.microsoft.com/en-us/azure/enclave/best-practices) | best-practices | 0.80 | Explicit best-practices article for designing, securing, and operating Enclave environments; likely includes product-specific recommendations, gotchas, and configuration guidance beyond generic cloud advice. |
| [Configure community governance](https://learn.microsoft.com/en-us/azure/enclave/configure-community-governance) | configuration | 0.80 | Explains governance options applied at community/enclave scope overriding defaults; likely includes specific policy initiatives, settings, and inheritance behavior unique to Enclave. |
| [Managed resources in community and enclave resource groups](https://learn.microsoft.com/en-us/azure/enclave/managed-resources-community-enclave) | configuration | 0.80 | Explains specific managed resources created in community/enclave resource groups and their purposes; includes product-specific resource types and configuration considerations unique to Azure Enclave. |
| [Move data inside an enclave](https://learn.microsoft.com/en-us/azure/enclave/move-data-inside-enclave) | configuration | 0.80 | Contains specific Enclave network settings such as allowSubnetCommunication default=false and scoped rules for Admin VM subnets, which are product-specific configuration parameters. |
| [Access controls in enclaves](https://learn.microsoft.com/en-us/azure/enclave/access-controls-enclaves) | security | 0.78 | Page focuses on Azure Enclave-specific IAM behavior using RBAC role assignments, deny assignments, and deny assignment exclusions at community, enclave, and workload scopes. This is product-specific security configuration and access control behavior that goes beyond generic RBAC concepts. |
| [Built in RBAC roles](https://learn.microsoft.com/en-us/azure/enclave/built-in-rbac-roles) | security | 0.78 | Page documents product-specific built-in RBAC roles for Azure Enclave, including exact role names and their scoped permissions across communities, enclaves, and workloads. This is security-focused configuration knowledge (role definitions and access scopes) that an LLM is unlikely to fully know from training and fits the security sub-skill criteria. |
| [Role-based Access Controls (RBAC)](https://learn.microsoft.com/en-us/azure/enclave/role-based-access-controls) | security | 0.78 | RBAC article introduces Azure Enclave-specific built-in roles and how they map to communities, enclaves, and workloads. Role names and their scopes are security/authorization details unique to this product, matching the security category’s criteria for RBAC role definitions and permission scopes. |
| [App Service Enclaves Guardrail Initiative](https://learn.microsoft.com/en-us/azure/enclave/app-service-initiative) | security | 0.70 | Documents Azure Policy guardrails for App Service within Azure Enclave, defining specific enforced security configurations and constraints unique to this environment. |
| [Azure Container Registry Guardrail Initiative](https://learn.microsoft.com/en-us/azure/enclave/container-registry-initiative) | security | 0.70 | Lists policy guardrails for Azure Container Registry in Azure Enclave, including specific enforced security and compliance settings that are product- and environment-specific. |
| [Azure Cosmos DB Guardrail Initiative](https://learn.microsoft.com/en-us/azure/enclave/cosmosdb-initiative) | security | 0.70 | Describes Cosmos DB-specific policy guardrails in Azure Enclave, including enforced security configurations and restrictions that go beyond generic security guidance. |
| [Azure Enclave templates](https://learn.microsoft.com/en-us/azure/enclave/azure-enclave-templates) | deployment | 0.70 | Describes example templates maintained in Bicep and converted to ARM, and publishing as template specs; includes Enclave-specific deployment patterns and template structures. |
| [Azure Key Vault Guardrail Initiative](https://learn.microsoft.com/en-us/azure/enclave/key-vault-initiative) | security | 0.70 | Defines Azure Enclave policy guardrails for Key Vault, including specific security settings and constraints (for example, access and networking requirements) unique to this environment. |
| [Azure Kubernetes Service (AKS) Guardrail Initiative](https://learn.microsoft.com/en-us/azure/enclave/aks-initiative) | security | 0.70 | Describes Azure Policy guardrails specific to AKS in Azure Enclave, including enforced configurations and controls; these are product-specific security settings beyond generic concepts. |
| [Azure Monitor Guardrail Initiative](https://learn.microsoft.com/en-us/azure/enclave/monitor-initiative) | security | 0.70 | Describes monitoring-related policy guardrails in Azure Enclave, including specific enforced settings for logs, metrics, and monitoring resources, which are security- and compliance-focused. |
| [Azure PostgreSQL Guardrail Initiative](https://learn.microsoft.com/en-us/azure/enclave/postgresql-initiative) | security | 0.70 | Lists Azure Enclave policy guardrails for PostgreSQL, including enforced security and configuration requirements unique to this managed environment. |
| [Azure SQL Guardrail Initiative](https://learn.microsoft.com/en-us/azure/enclave/sql-initiative) | security | 0.70 | Covers Azure SQL-specific policy guardrails in Azure Enclave, detailing enforced security configurations and constraints that are product-specific. |
| [Azure Service Bus Guardrail Initiative](https://learn.microsoft.com/en-us/azure/enclave/service-bus-initiative) | security | 0.70 | Documents Service Bus-specific policy guardrails in Azure Enclave, defining enforced security and configuration constraints that are product-specific. |
| [Azure Storage Guardrail Initiative](https://learn.microsoft.com/en-us/azure/enclave/storage-initiative) | security | 0.70 | Describes Azure Storage-specific policy guardrails in Azure Enclave, including enforced security configurations (for example, network and encryption requirements) that are unique to this environment. |
| [Configure approvals](https://learn.microsoft.com/en-us/azure/enclave/configure-approvals) | configuration | 0.70 | Approvals configuration article explains how to set up the Approvals feature for critical infrastructure operations, including Enclave-specific settings and behavior. This is detailed feature configuration (who can approve, how approvals are enforced) rather than generic governance advice, fitting configuration. |
| [Create Azure Virtual Desktop workloads](https://learn.microsoft.com/en-us/azure/enclave/create-azure-virtual-desktop-workloads) | deployment | 0.70 | Provides enclave-specific planning and network connectivity requirements for AVD session hosts, including how to associate workload resource groups and configure enclave network paths—deployment-specific constraints not covered by generic AVD docs. |
| [Create Domain Name Service forwarder](https://learn.microsoft.com/en-us/azure/enclave/create-domain-name-service-forwarder) | configuration | 0.70 | The page describes configuring a Windows Server VM as a DNS forwarder for Azure Enclave workloads, including specific DNS server roles, forwarder settings, and virtual network DNS configuration. These are product-specific configuration steps and parameters (DNS forwarder behavior, use of specific IPs and domain examples) that go beyond generic DNS knowledge, fitting the configuration sub-skill. |
| [Create a service catalog resource](https://learn.microsoft.com/en-us/azure/enclave/create-service-catalog-portal) | configuration | 0.70 | Describes creating a service catalog resource and selecting templates; likely includes product-specific configuration fields and options for catalog and template management. |
| [Create a user-assigned managed identity](https://learn.microsoft.com/en-us/azure/enclave/create-user-managed-identity) | security | 0.70 | How-to for creating and wiring a user-assigned managed identity to Enclave resources and granting least-privilege access (likely with specific role names and scope patterns), which is product-specific security configuration. |
| [Create an enclave](https://learn.microsoft.com/en-us/azure/enclave/create-enclave-portal) | configuration | 0.70 | How-to for creating enclaves that likely includes specific settings (VNet selection, isolation options, endpoints) and configuration parameters unique to Azure Enclave workloads. |
| [Deploy App Service Web App from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-app-service-web-app-service-catalog) | deployment | 0.70 | The page is focused on deploying an App Service Web App from the Azure Enclave service catalog into a workload. While described as a sample, it contains product-specific deployment steps and patterns unique to Azure Enclave’s cross-cloud environment, which go beyond generic deployment knowledge. It is not primarily about limits, configuration, or integrations, but about how to deploy using this catalog mechanism. |
| [Deploy VPN Connection from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-vpn-connection-service-catalog) | deployment | 0.70 | Describes site-to-site VPN from transit hub gateway to on-premises and optional customer-side VPN; likely includes Enclave-specific requirements (matching IPsec settings, pre-shared key) and connection resource constraints. |
| [Deploy service catalog Template from Azure CLI](https://learn.microsoft.com/en-us/azure/enclave/deploy-template-service-catalog-azure-cli) | deployment | 0.70 | The page describes how to discover catalog services, resolve installed template spec versions, and deploy a service using Azure CLI in Azure Enclave. These are product-specific deployment instructions and patterns for using the service catalog and template specs, which qualify as expert deployment knowledge rather than generic CLI usage or conceptual overview. |
| [Get started with Azure Enclave](https://learn.microsoft.com/en-us/azure/enclave/onboard) | configuration | 0.70 | Onboarding guide that likely lists required resource providers to register and specific permission/RBAC requirements for managing Enclave resources—product-specific configuration details not generally known. |
| [Just-in-time access](https://learn.microsoft.com/en-us/azure/enclave/just-in-time-access) | security | 0.70 | The page describes configuring just-in-time access to Azure Enclave scopes using Microsoft Entra PIM and Azure RBAC. This involves product-specific security configuration: role assignments, scopes, and PIM settings for Enclave resources, which are detailed security patterns rather than generic concepts. |
| [Maintenance mode](https://learn.microsoft.com/en-us/azure/enclave/maintenance-mode) | configuration | 0.70 | Describes specific maintenance modes (General vs Advanced) and how they control changes to Enclave-managed resources, which is a product-specific configuration model. |
| [Understand Domain Name Service](https://learn.microsoft.com/en-us/azure/enclave/understand-domain-name-service) | configuration | 0.70 | Details how enclaves use Azure-provided DNS by default and how to configure custom DNS servers; product-specific DNS configuration behavior and options constitute expert configuration knowledge. |
| [Understand approvals](https://learn.microsoft.com/en-us/azure/enclave/understand-approvals) | configuration | 0.70 | Describes the Approvals feature, request queuing, and approver role; contains product-specific governance workflow and role behavior not generally known. |
| [Understand creation and deletion logic](https://learn.microsoft.com/en-us/azure/enclave/create-and-delete-logic) | configuration | 0.70 | The page explains conditions, dependencies, and locks that must be satisfied before creating or deleting enclave resources and resource groups. These are detailed, product-specific operational and configuration rules not covered by generic Azure knowledge. |
| [Use the service catalog to create Azure resources inside a workload](https://learn.microsoft.com/en-us/azure/enclave/1-4-use-service-catalog-create-azure-resources-workloads) | deployment | 0.70 | Tutorial for deploying resources via service catalog within Enclave workloads; likely includes Enclave-specific deployment steps, constraints, and alignment with policy guardrails that go beyond generic ARM/Bicep deployment knowledge. |
| [Observability](https://learn.microsoft.com/en-us/azure/enclave/observability) | configuration | 0.68 | Observability article describes specific logging destinations (Log Analytics, storage accounts), how they affect diagnostic settings and flow logs, and preparation of the NetworkWatcherRG resource group. This is product-specific configuration knowledge (what destinations are supported, how they interact) that goes beyond generic monitoring concepts, fitting the configuration category best. |
| [Manage approvals](https://learn.microsoft.com/en-us/azure/enclave/manage-approvals) | configuration | 0.66 | Managing approvals article describes how users with the Enclave Approver Role review, approve, and reject requests, including role-specific capabilities and workflow behavior. These are product-specific operational and configuration details for the approvals feature, best mapped to configuration. |
| [Azure Enclave and Azure Local integration](https://learn.microsoft.com/en-us/azure/enclave/azure-local-integration) | architecture-patterns | 0.65 | Describes how to integrate Enclave with Azure Local for hybrid/disconnected scenarios, including network connection patterns and when to use each service, which is product-specific architectural guidance. |
| [Create an enclave endpoint and connection](https://learn.microsoft.com/en-us/azure/enclave/1-5-create-enclave-endpoint-connections) | configuration | 0.65 | Creating enclave and community endpoint resources involves defining how inbound and outbound traffic is allowed, which typically includes endpoint configuration parameters (types of endpoints, allowed destinations, connection properties). These are product-specific settings that govern connectivity and are best categorized as configuration. |
| [Defense in Depth](https://learn.microsoft.com/en-us/azure/enclave/defense-in-depth) | security | 0.65 | Details specific identity, governance, network, and monitoring controls applicable to Azure Enclave deployments, including how different controls layer together; these are product-specific security planning guidelines. |
| [Deploy ExpressRoute Connection from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-express-route-connection-service-catalog) | deployment | 0.65 | Describes connecting transit hub ExpressRoute gateway to customer circuits; likely includes Enclave-specific requirements (existing circuit, private peering) and constraints for connection objects. |
| [Migrate Azure resources into Azure Enclave](https://learn.microsoft.com/en-us/azure/enclave/migrate-azure-resources-azure-enclave) | deployment | 0.65 | Migration into Azure Enclave involves enclave-specific workload, policy, and guardrail constraints that differ from generic ARM moves; these are product-specific deployment requirements for moving resources into enclave workloads. |
| [Plan your architecture for Azure Virtual Desktop and AKS workloads](https://learn.microsoft.com/en-us/azure/enclave/2-1-plan-architecture-workloads) | architecture-patterns | 0.65 | Planning tutorial for specific workloads (AVD, AKS) likely includes product-specific architectural guidance and trade-offs for enclave design beyond generic patterns. |
| [Understand Admin Virtual Machines](https://learn.microsoft.com/en-us/azure/enclave/understand-admin-vm) | best-practices | 0.65 | Focuses on how to use admin VMs (time-limited tasks, management subnet, Bastion access); this is product-specific operational guidance and likely includes do/don’t patterns. |
| [Policy compliance exemptions](https://learn.microsoft.com/en-us/azure/enclave/policy-compliance-exemptions) | configuration | 0.64 | Policy exemptions article explains how to create and manage Azure Policy exemptions specifically for Enclave-managed initiatives. It contains product-specific governance configuration steps and behavior (how Enclave-managed policies can be overridden), which is configuration-focused expert knowledge rather than generic governance theory. |
| [Deploy Common Dependencies from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-common-dependencies-service-catalog) | deployment | 0.60 | Deploying 'Common Dependencies' from the Enclave service catalog is a product-specific deployment pattern. Even though it notes the sample isn’t full best practice, it likely includes concrete resource choices and deployment steps unique to Azure Enclave’s catalog, fitting deployment-focused expert guidance. |
| [Disaster recovery planning](https://learn.microsoft.com/en-us/azure/enclave/disaster-recovery-planning) | decision-making | 0.60 | Provides Enclave-specific DR planning considerations (multi-region design, traffic routing, service capabilities) to guide architecture and recovery decisions for different scenarios. |
| [Host a publicly accessible application in an Azure Enclave](https://learn.microsoft.com/en-us/azure/enclave/1-7-host-publicly-accessible-application-azure-enclave) | architecture-patterns | 0.60 | Describes a specific enclave architecture pattern: hosting a web app inside an enclave and exposing it via a separate DMZ enclave using Application Gateway, WAF, public IP, enclave endpoints, and enclave connections. This is a product-specific design pattern for secure public exposure of enclave workloads, which is expert architectural guidance beyond generic web app patterns. |
| [Install application on a Remote App Virtual Machine](https://learn.microsoft.com/en-us/azure/enclave/application-deployment-using-remote-app-vm) | deployment | 0.60 | Covers using a specific VM service catalog template and scripting model to deploy apps on RemoteApp VMs in Enclave, which is a product-specific deployment pattern. |
| [List of service catalog Templates](https://learn.microsoft.com/en-us/azure/enclave/list-service-catalog-templates) | deployment | 0.60 | Maps service catalog templates to deployment guidance; likely includes template-specific deployment constraints and requirements that are product-specific and not generally known. |
| [Shared responsibility model](https://learn.microsoft.com/en-us/azure/enclave/shared-responsibility-model) | security | 0.60 | A shared responsibility model page for Azure Enclave will detail which security and configuration tasks are handled by the platform versus the customer, including Enclave-specific boundaries and obligations. While conceptual, this division of responsibilities is product-specific security guidance that informs how to securely operate workloads within Enclave. |
| [What are approvals?](https://learn.microsoft.com/en-us/azure/enclave/what-approvals) | security | 0.60 | Approvals for critical infrastructure changes are a governance and security control. Such a page typically details how to configure approvals, roles involved, and enforcement behavior. That is product-specific security/governance configuration beyond generic concepts, fitting the security sub-skill best. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Create Azure Enclave environment for workloads](https://learn.microsoft.com/en-us/azure/enclave/2-2-create-azure-enclave-environment) | 0.50 | Environment creation tutorial; summary mentions properly sized subnets and DNS zones but doesn’t clearly indicate numeric thresholds or configuration tables. |
| [Deploy Azure Virtual Desktop workload](https://learn.microsoft.com/en-us/azure/enclave/2-3-deploy-virtual-desktop-workload) | 0.50 | Tutorial for deploying AVD workload; summary is procedural and doesn’t explicitly show expert-only configuration parameters or limits. |
| [Require approvals with Azure Enclave resources](https://learn.microsoft.com/en-us/azure/enclave/3-1-approvals-azure-enclave) | 0.50 | Approvals tutorial; summary focuses on workflow rather than detailed approval configuration parameters or RBAC roles. |
| [Understand resource groups](https://learn.microsoft.com/en-us/azure/enclave/azure-enclave-resource-groups) | 0.50 | Explains how resource groups are used; summary doesn’t indicate detailed configuration tables or limits for each group type. |
| [Deploy Azure Container Registry from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-azure-container-registry-service-catalog) | 0.45 | ACR deployment quickstart; warning about AKS template ordering is a minor gotcha but overall article is sample deployment without detailed configuration tables or quotas. |
| [Deploy Virtual Machine from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-virtual-machine-service-catalog) | 0.45 | VM template with optional domain join and RemoteApp; while it mentions Azure Virtual Desktop RemoteApp, article is framed as demo deployment and likely lacks deep configuration tables or quotas. |
| [Create a transit hub](https://learn.microsoft.com/en-us/azure/enclave/create-transit-hub-portal) | 0.40 | Transit hub creation tutorial; summary explains purpose and association but not detailed configuration parameters or constraints. |
| [Deploy App Service Function App from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-app-service-function-app-service-catalog) | 0.40 | Function App deployment quickstart; sample/demo instructions without detailed product-specific configuration parameters beyond standard App Service knowledge. |
| [Deploy Azure Cosmos DB from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-azure-cosmos-db-service-catalog) | 0.40 | Cosmos DB deployment quickstart; demo-focused and unlikely to include detailed Enclave-specific configuration or limits beyond standard Cosmos DB usage. |
| [Deploy Azure Kubernetes Service (AKS) workload](https://learn.microsoft.com/en-us/azure/enclave/2-4-deploy-kubernetes-workload) | 0.40 | Tutorial-style deployment of AKS in an enclave; likely step-by-step portal/template usage without detailed config tables, limits, or product-specific gotchas beyond generic AKS knowledge. |
| [Deploy Azure SQL from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-azure-sql-service-catalog) | 0.40 | Azure SQL deployment quickstart; sample/demo instructions without detailed configuration matrices or quotas. |
| [Deploy Workload Quickstart from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-workload-quickstart-service-catalog) | 0.40 | Quickstart for deploying a workload template; primarily step-by-step portal usage without detailed configuration matrices or limits beyond generic ARM template deployment. |
| [Deploy a Storage Account from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-storage-account-service-catalog) | 0.40 | Storage account deployment quickstart; generic deployment steps without detailed Enclave-specific configuration parameters or limits. |
| [Deploy an Admin Virtual Machine from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-admin-vm-service-catalog) | 0.40 | Admin VM/jumpbox deployment template article; mostly sample deployment instructions, explicitly not representing best practices, and unlikely to contain detailed Enclave-specific limits or config matrices. |
| [Monitor your enclaves](https://learn.microsoft.com/en-us/azure/enclave/1-6-monitor-your-enclaves) | 0.40 | Tutorial on monitoring enclaves using existing Azure Monitor and service monitoring capabilities. The summary suggests high-level guidance on using standard monitoring features, not detailed product-specific configuration tables, limits, or troubleshooting mappings, so it does not clearly qualify as expert knowledge. |
| [Azure Enclave FAQs](https://learn.microsoft.com/en-us/azure/enclave/azure-enclave-faq) | 0.30 | FAQ about planning, usage, billing, and configuration, but summary suggests general guidance rather than specific numeric limits, config tables, or error-code mappings. |
| [Connect Azure Enclave to an existing Azure landing zone](https://learn.microsoft.com/en-us/azure/enclave/connect-enclave-existing-landing-zone-transit-hub) | 0.30 | Appears to be a how-to connectivity guide for integrating Azure Enclave with an existing landing zone; likely step-by-step instructions without detailed configuration parameter tables, limits, or troubleshooting mappings. |
| [Create a community](https://learn.microsoft.com/en-us/azure/enclave/1-1-create-community) | 0.30 | The page is a step-by-step tutorial for deploying an Azure Enclave community via the Azure portal. It appears to be procedural guidance without detailed configuration parameter tables, limits/quotas, error-code-based troubleshooting, or decision matrices. It focuses on how to perform a deployment rather than exposing product-specific expert reference data or nuanced best-practice guidance. |
| [Create a community endpoint](https://learn.microsoft.com/en-us/azure/enclave/create-community-endpoint-portal) | 0.30 | How-to for creating a community endpoint; appears to be procedural with minimal product-specific configuration details or numeric constraints. |
| [Create a workload](https://learn.microsoft.com/en-us/azure/enclave/create-workload-portal) | 0.30 | Tutorial for creating workloads in portal; focuses on logical grouping and basic creation steps, not on configuration parameter tables or expert patterns. |
| [Create an enclave connection](https://learn.microsoft.com/en-us/azure/enclave/create-enclave-connection-portal) | 0.30 | Described as a how-to for creating an enclave connection in the Azure portal; likely a step-by-step UI tutorial without detailed configuration parameter tables, limits, or error-code-based troubleshooting. It focuses on basic creation rather than expert-only configuration details. |
| [Create an enclave endpoint](https://learn.microsoft.com/en-us/azure/enclave/create-enclave-endpoint-portal) | 0.30 | Portal how-to for enclave endpoints; likely basic creation steps without detailed configuration matrices or expert troubleshooting mappings. |
| [Create enclaves inside a community](https://learn.microsoft.com/en-us/azure/enclave/1-2-create-enclaves-inside-community) | 0.30 | Tutorial for creating enclaves inside a community; focuses on basic topology and creation steps, not on expert-only limits, configs, or decision matrices. |
| [Create new Enclave Subnet](https://learn.microsoft.com/en-us/azure/enclave/create-new-enclave-subnet) | 0.30 | The summary indicates a procedural guide for creating and replacing subnets in an Azure Enclave virtual network, with a general note that subnets can't be deleted while resources are attached. This is standard Azure VNet behavior and does not expose detailed, product-specific limits, configuration tables, or error mappings; it’s mostly basic platform behavior rather than expert-only knowledge. |
| [Create workloads inside an enclave](https://learn.microsoft.com/en-us/azure/enclave/1-3-create-workloads-inside-enclave) | 0.30 | Tutorial for creating workloads in an enclave; procedural content without clear indication of detailed configuration parameters or product-specific troubleshooting. |
| [Deploy Azure Kubernetes Service from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-azure-kubernetes-service-service-catalog) | 0.30 | Quickstart-style deployment of AKS from the Azure Enclave service catalog; described as a demo and not best practices, likely just procedural steps without detailed limits, configuration matrices, or advanced decision/troubleshooting content. |
| [Deploy Azure Service Bus from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-service-bus-service-catalog) | 0.30 | Quickstart demo deployment of Service Bus from the service catalog; description emphasizes that it doesn't represent best practices and appears to be a step-by-step tutorial without detailed limits, configs, or error mappings. |
| [Deploy Key Vault from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-key-vault-service-catalog) | 0.30 | How-to for deploying Key Vault from the Azure Enclave service catalog; summary suggests basic deployment guidance rather than detailed configuration parameters, limits, or security role mappings specific enough to count as expert knowledge. |
| [Deploy Private DNS Zones from the service catalog](https://learn.microsoft.com/en-us/azure/enclave/deploy-private-dns-zones-service-catalog) | 0.30 | How-to for deploying private DNS zones from the Azure Enclave service catalog; framed as a demo without best practices, likely just procedural steps and not detailed configuration, limits, or decision matrices. |
| [What is a community endpoint?](https://learn.microsoft.com/en-us/azure/enclave/what-community-endpoint) | 0.30 | Conceptual description of community endpoints; summary doesn’t indicate detailed settings tables or numeric constraints. |
| [What is a dedicated hub?](https://learn.microsoft.com/en-us/azure/enclave/what-dedicated-hub) | 0.30 | Describes what dedicated hubs are and their purpose (network isolation vs pooled hubs). Summary reads as a conceptual/architectural overview without explicit numeric thresholds, decision matrices, or configuration tables, so it does not meet the bar for expert-knowledge sub-skill types. |
| [What is a transit hub?](https://learn.microsoft.com/en-us/azure/enclave/what-transit-hub) | 0.30 | Conceptual description of transit hubs; no detailed configuration or numeric constraints indicated. |
| [What is a workload?](https://learn.microsoft.com/en-us/azure/enclave/what-workload) | 0.30 | Explains workloads conceptually; summary doesn’t show specific configuration parameters or limits. |
| [What is an enclave connection?](https://learn.microsoft.com/en-us/azure/enclave/what-enclave-connection) | 0.30 | Conceptual ‘what is an enclave connection’ page; summary lacks specific limits, error codes, or configuration parameters. |
| [What is an enclave endpoint?](https://learn.microsoft.com/en-us/azure/enclave/what-enclave-endpoint) | 0.30 | Explains enclave endpoints conceptually (destination, ports, protocols); no explicit configuration tables or ranges in summary. |
| [What is the service catalog?](https://learn.microsoft.com/en-us/azure/enclave/what-service-catalog) | 0.30 | Explains what the service catalog is and how it manages template specs; summary suggests conceptual description rather than detailed configuration parameters or limits. |
| [Azure Enclave Pricing](https://learn.microsoft.com/en-us/azure/enclave/azure-enclave-pricing) | 0.20 | Pricing guidance reference; summary indicates conceptual cost explanation and pointer to calculator, not detailed tier matrices or constraints. |
| [Create a community](https://learn.microsoft.com/en-us/azure/enclave/create-community-portal) | 0.20 | How-to guide for creating a community in Azure Enclave via the portal; appears to be a basic step-by-step UI tutorial without detailed limits, configuration parameter tables, security role specifics, or troubleshooting/error-code content. |
| [Learn Azure Enclave](https://learn.microsoft.com/en-us/azure/enclave/azure-enclave-learn) | 0.20 | Introductory learning page for core concepts; primarily conceptual orientation content. |
| [What is Azure Enclave?](https://learn.microsoft.com/en-us/azure/enclave/what-azure-enclave) | 0.20 | High-level product overview of Azure Enclave; no specific limits, configs, error codes, or detailed patterns beyond general concepts. |
| [What is a community?](https://learn.microsoft.com/en-us/azure/enclave/what-community) | 0.20 | Conceptual ‘what is a community’ page; no indication of numeric limits or configuration tables. |
| [What is an enclave?](https://learn.microsoft.com/en-us/azure/enclave/what-enclave) | 0.20 | Conceptual definition of an enclave and its role; no detailed configuration tables, limits, or troubleshooting content indicated. |
| [Why use Azure Enclave?](https://learn.microsoft.com/en-us/azure/enclave/why-azure-enclave) | 0.20 | Explains why to use Azure Enclave in conceptual terms; lacks concrete configuration values, limits, or product-specific troubleshooting details. |
| [What's new?](https://learn.microsoft.com/en-us/azure/enclave/whats-new) | 0.10 | What's new / release notes style page; summary mentions updates and known limitations but not specific numeric limits or detailed troubleshooting mappings. |
