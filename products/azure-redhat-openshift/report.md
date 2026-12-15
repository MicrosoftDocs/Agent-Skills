---
generated_at: '2026-12-15'
category_descriptions:
  configuration: 'Configuring ARO clusters and hosted control planes: networking,
    storage, identities, autoscaling, logging/metrics, backups/restores, encryption,
    and registry/pull secret settings.'
  best-practices: Best practices for sizing and deploying ARO clusters and infra nodes,
    optimizing OpenShift Virtualization VMs, and keeping configurations within supported
    Azure/ARO limits.
  decision-making: Guidance on choosing ARO deployment models, selecting immutable
    hosted cluster settings, and understanding shared responsibilities between Microsoft
    and customers for ARO operations.
  security: 'Securing ARO clusters: identity & auth (Entra, OIDC, workload identities),
    disk/etcd encryption, NSGs & egress control, FIPS, Front Door protection, Lockbox,
    and credential/key rotation.'
  integrations: 'Patterns for connecting ARO to Azure services: ACR image pulls, workload
    identity, Prometheus→Azure Monitor, GPU workloads, NetApp Files storage, and Key
    Vault via CSI.'
  deployment: Deploying and migrating ARO clusters and apps, including private/standard
    setups, S2I and serverless deployment, WebSphere Liberty, Velero backup/restore,
    and SDN→OVN networking changes.
  limits-quotas: ARO limits, quotas, and service definitions, including FAQs, hosted
    control plane capabilities, and configuring multiple IPs on Azure load balancers.
  architecture-patterns: Planning network topology for ARO HCP clusters, including
    VNet design, subnets, private endpoints, connectivity options, and required ports
    and dependencies.
  troubleshooting: Diagnosing and resolving common Azure Red Hat OpenShift issues,
    plus step-by-step guidance for manually updating and managing cluster TLS/ingress
    certificates.
skill_description: Expert knowledge for Azure Red Hat OpenShift development including
  troubleshooting, best practices, decision making, architecture & design patterns,
  limits & quotas, security, configuration, integrations & coding patterns, and deployment.
  Use when configuring ARO clusters, hosted control planes, Entra/OIDC auth, Azure
  Monitor, or Key Vault CSI, and other Azure Red Hat OpenShift related development
  tasks. Not for Azure Kubernetes Service (AKS) (use azure-kubernetes-service), Azure
  Container Apps (use azure-container-apps), Azure Virtual Machines (use azure-virtual-machines),
  Azure App Service (use azure-app-service).
use_when: Use when configuring ARO clusters, hosted control planes, Entra/OIDC auth,
  Azure Monitor, or Key Vault CSI, and other Azure Red Hat OpenShift related development
  tasks.
confusable_not_for: Not for Azure Kubernetes Service (AKS) (use azure-kubernetes-service),
  Azure Container Apps (use azure-container-apps), Azure Virtual Machines (use azure-virtual-machines),
  Azure App Service (use azure-app-service).
---
# Azure Red Hat OpenShift Crawl Report

## Summary

- **Total Pages**: 95
- **Fetched**: 95
- **Fetch Failed**: 0
- **Classified**: 76
- **Unclassified**: 19

### Incremental Update
- **New Pages**: 13
- **Updated Pages**: 37
- **Unchanged**: 45
- **Deleted Pages**: 4
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-redhat-openshift/azure-redhat-openshift.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 1 | 1.1% |
| best-practices | 4 | 4.2% |
| configuration | 30 | 31.6% |
| decision-making | 3 | 3.2% |
| deployment | 8 | 8.4% |
| integrations | 8 | 8.4% |
| limits-quotas | 4 | 4.2% |
| security | 16 | 16.8% |
| troubleshooting | 2 | 2.1% |
| *(Unclassified)* | 19 | 20.0% |

## Changes

### New Pages

- [Service definition](https://learn.microsoft.com/en-us/azure/openshift/openshift-hosted-service-definition)
- [Support lifecycle](https://learn.microsoft.com/en-us/azure/openshift/support-lifecycle-hosted)
- [Review required managed identities and role assignments](https://learn.microsoft.com/en-us/azure/openshift/concepts-managed-identities)
- [Create a default cluster](https://learn.microsoft.com/en-us/azure/openshift/quickstart-create-default-hosted-cluster)
- [Connect to a cluster quickly](https://learn.microsoft.com/en-us/azure/openshift/connect-hosted-control-planes-cluster)
- [Pull immutable images from a mirror](https://learn.microsoft.com/en-us/azure/openshift/howto-configure-cluster-immutable-images)
- [Pull images from Azure Container Registry](https://learn.microsoft.com/en-us/azure/openshift/howto-configure-acr-managed-identity)
- [Overview of OADP](https://learn.microsoft.com/en-us/azure/openshift/overview-openshift-data-protection)
- [Set up OADP](https://learn.microsoft.com/en-us/azure/openshift/set-up-openshift-data-protection)
- [Back up applications](https://learn.microsoft.com/en-us/azure/openshift/back-up-applications-hosted)
- [Restore applications](https://learn.microsoft.com/en-us/azure/openshift/restore-applications-hosted)
- [Access workload metrics in the web console](https://learn.microsoft.com/en-us/azure/openshift/howto-access-workload-metrics)
- [Forward metrics to Azure Monitor](https://learn.microsoft.com/en-us/azure/openshift/howto-forward-metrics-azure-monitor)

### Updated Pages

- [Use Azure Key Vault secrets](https://learn.microsoft.com/en-us/azure/openshift/howto-use-key-vault-secrets)
  - Updated: 2025-07-18T22:10:00.000Z → 2026-11-17T20:30:00.000Z
- [Configure Resource Health alerts](https://learn.microsoft.com/en-us/azure/openshift/howto-monitor-alerts)
  - Updated: 2025-02-25T18:01:00.000Z → 2026-11-17T20:30:00.000Z
- [Configure Prometheus persistence](https://learn.microsoft.com/en-us/azure/openshift/howto-prometheus-persistence)
  - Updated: 2026-04-06T08:00:00.000Z → 2026-11-17T20:30:00.000Z
- [Overview of egress lockdown](https://learn.microsoft.com/en-us/azure/openshift/concepts-egress-lockdown)
  - Updated: 2026-05-20T22:09:00.000Z → 2026-11-17T20:30:00.000Z
- [Frequently asked questions](https://learn.microsoft.com/en-us/azure/openshift/openshift-faq)
  - Updated: 2026-11-06T23:08:00.000Z → 2026-11-17T20:30:00.000Z
- [Troubleshooting](https://learn.microsoft.com/en-us/azure/openshift/troubleshoot)
  - Updated: 2025-08-07T22:06:00.000Z → 2026-11-17T20:30:00.000Z
- [Segregate worker nodes into subnets](https://learn.microsoft.com/en-us/azure/openshift/howto-segregate-machinesets)
  - Updated: 2025-07-18T22:10:00.000Z → 2026-11-17T20:30:00.000Z
- [Manually update cluster certificates](https://learn.microsoft.com/en-us/azure/openshift/howto-update-certificates)
  - Updated: 2025-09-09T22:14:00.000Z → 2026-11-17T20:30:00.000Z
- [Use Admin Kubeconfig](https://learn.microsoft.com/en-us/azure/openshift/howto-kubeconfig)
  - Updated: 2025-07-18T22:10:00.000Z → 2026-11-17T20:30:00.000Z
- [Reconcile federated identity credentials](https://learn.microsoft.com/en-us/azure/openshift/howto-reconcile-federated-identity-credentials)
  - Updated: 2026-03-11T17:18:00.000Z → 2026-11-17T20:30:00.000Z
- [Configure an Azure File StorageClass](https://learn.microsoft.com/en-us/azure/openshift/howto-configure-azure-file-storageclass)
  - Updated: 2025-08-22T22:10:00.000Z → 2026-11-17T20:30:00.000Z
- [Configure multiple IPs per cluster load balancer](https://learn.microsoft.com/en-us/azure/openshift/howto-multiple-ips)
  - Updated: 2025-02-25T18:01:00.000Z → 2026-11-17T20:30:00.000Z
- [Configure DNS forwarding](https://learn.microsoft.com/en-us/azure/openshift/dns-forwarding)
  - Updated: 2025-02-25T18:01:00.000Z → 2026-11-17T20:30:00.000Z
- [Migrate from OpenShift SDN to OVN-Kubernetes](https://learn.microsoft.com/en-us/azure/openshift/howto-sdn-to-ovn)
  - Updated: 2025-02-25T18:01:00.000Z → 2026-11-17T20:30:00.000Z
- [Create an Azure Files storage class](https://learn.microsoft.com/en-us/azure/openshift/howto-create-a-storageclass)
  - Updated: 2026-06-29T22:17:00.000Z → 2026-11-17T20:30:00.000Z
- [Create a restore of a cluster application with Velero](https://learn.microsoft.com/en-us/azure/openshift/howto-create-a-restore)
  - Updated: 2025-07-26T05:07:00.000Z → 2026-11-17T20:30:00.000Z
- [Enable FIPS on a cluster](https://learn.microsoft.com/en-us/azure/openshift/howto-enable-fips-openshift)
  - Updated: 2025-06-16T22:02:00.000Z → 2026-11-17T20:30:00.000Z
- [Bring your own Network Security Group](https://learn.microsoft.com/en-us/azure/openshift/howto-bring-nsg)
  - Updated: 2025-07-18T22:10:00.000Z → 2026-11-17T20:30:00.000Z
- [About Azure Red Hat OpenShift](https://learn.microsoft.com/en-us/azure/openshift/intro-openshift)
  - Updated: 2026-09-15T16:59:00.000Z → 2026-11-17T20:30:00.000Z
- [What's new with Azure Red Hat OpenShift?](https://learn.microsoft.com/en-us/azure/openshift/azure-redhat-openshift-release-notes)
  - Updated: 2026-11-04T08:00:00.000Z → 2026-11-17T20:30:00.000Z
- *...and 17 more*

### Deleted Pages

- ~~Required managed identities and role assignments~~ (https://learn.microsoft.com/en-us/azure/openshift/concepts-managed-identities)
- ~~Connect to a cluster~~ (https://learn.microsoft.com/en-us/azure/openshift/connect-hosted-control-planes-cluster)
- ~~Configure the cluster to pull immutable images from a mirror~~ (https://learn.microsoft.com/en-us/azure/openshift/howto-configure-cluster-immutable-images)
- ~~Quickstart - Create a default cluster~~ (https://learn.microsoft.com/en-us/azure/openshift/quickstart-create-default-hosted-cluster)

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Configure multiple IPs per cluster load balancer](https://learn.microsoft.com/en-us/azure/openshift/howto-multiple-ips) | limits-quotas | 0.90 | Contains explicit numeric limits (62-node default, 250-node maximum) tied to number of public IPs on the load balancer and describes how to configure additional IPs; this is precise quota information. |
| [Troubleshooting](https://learn.microsoft.com/en-us/azure/openshift/troubleshoot) | troubleshooting | 0.86 | Explicit troubleshooting article for ARO creation and management issues. Such content typically lists specific error messages/codes, causes, and resolution steps, organized by scenario—matching the troubleshooting criteria and providing product-specific diagnostic guidance. |
| [Best practices for virtual machine deployments](https://learn.microsoft.com/en-us/azure/openshift/best-practices-openshift-virtualization) | best-practices | 0.85 | Explicit best practices for performance and cost with VMs on OpenShift Virtualization; includes product-specific recommendations and tuning guidance. |
| [Review required managed identities and role assignments](https://learn.microsoft.com/en-us/azure/openshift/concepts-managed-identities) | security | 0.85 | Lists required user-assigned managed identities and Azure RBAC role assignments for operators; includes product-specific role names and permission scopes. |
| [Bring your own Network Security Group](https://learn.microsoft.com/en-us/azure/openshift/howto-bring-nsg) | security | 0.80 | Details how to bring your own NSG for Azure Red Hat OpenShift, including resource group and VNET relationships and control boundaries, which are specific to this product’s security/networking model. |
| [Change the cluster network MTU](https://learn.microsoft.com/en-us/azure/openshift/howto-change-maximum-transmission-unit) | configuration | 0.80 | Details supported process and scope (only intra-cluster OVN overlay traffic) for changing MTU; includes product-specific network configuration constraints. |
| [Configure Azure Files storage](https://learn.microsoft.com/en-us/azure/openshift/howto-configure-azure-files-hosted-cluster) | configuration | 0.80 | Details use of built-in azurefile-csi StorageClass and creation of custom StorageClasses with specific storage settings, which are product-specific storage configuration options. |
| [Configure DNS forwarding](https://learn.microsoft.com/en-us/azure/openshift/dns-forwarding) | configuration | 0.80 | Shows how to modify the DNS operator with specific configuration to forward queries (for example, *.example.com to 192.168.100.10), which is product-specific DNS configuration detail. |
| [Configure an Azure File StorageClass](https://learn.microsoft.com/en-us/azure/openshift/howto-configure-azure-file-storageclass) | configuration | 0.80 | Explains how to create a custom StorageClass using Azure File CSI with shared keys in managed-identity clusters, including product-specific configuration requirements and constraints. |
| [Configure cluster-wide proxy](https://learn.microsoft.com/en-us/azure/openshift/cluster-wide-proxy-configure) | configuration | 0.80 | Details proxy configuration for ARO clusters, including specific settings and behavior; product-specific network configuration. |
| [Deploy large clusters](https://learn.microsoft.com/en-us/azure/openshift/howto-large-clusters) | best-practices | 0.80 | Contains explicit numeric limits (up to 250 worker nodes, guidance for >120 nodes) and recommendations for control plane and infrastructure nodes; this is product-specific scaling best practices with concrete thresholds. |
| [Encrypt cluster data with customer-managed key](https://learn.microsoft.com/en-us/azure/openshift/howto-byok) | security | 0.80 | Describes configuring customer-managed keys for OS and data disk encryption on Azure Red Hat OpenShift; this typically includes specific Key Vault settings, disk encryption parameters, and ARO-specific security configuration steps that are product-specific. |
| [Forward metrics to Azure Monitor](https://learn.microsoft.com/en-us/azure/openshift/howto-forward-metrics-azure-monitor) | integrations | 0.80 | Configures Prometheus remote write to Azure Monitor Managed Workspace using a service principal; includes integration-specific endpoint, auth, and parameter settings. |
| [Pull images from Azure Container Registry](https://learn.microsoft.com/en-us/azure/openshift/howto-configure-acr-managed-identity) | integrations | 0.80 | Shows how to set up a user-assigned managed identity for ACR pulls, including identity attachment and IMDS token usage; includes integration-specific parameters and behavior. |
| [Reconcile federated identity credentials](https://learn.microsoft.com/en-us/azure/openshift/howto-reconcile-federated-identity-credentials) | security | 0.80 | Covers Azure Red Hat OpenShift operator managed identities and federated identity credentials with specific reconciliation steps unique to this product’s security model. |
| [Restrict egress traffic](https://learn.microsoft.com/en-us/azure/openshift/howto-restrict-egress) | security | 0.80 | Lists required ports and addresses and describes Egress Lockdown feature; outbound control is a security configuration with specific endpoints. |
| [Rotate a customer-managed etcd encryption key](https://learn.microsoft.com/en-us/azure/openshift/howto-rotate-encryption-key) | security | 0.80 | Details rotating KMS key versions for etcd encryption with Azure Key Vault/Managed HSM; includes product-specific security and key management steps. |
| [Service definition](https://learn.microsoft.com/en-us/azure/openshift/openshift-service-definitions) | limits-quotas | 0.80 | A service definition page for a managed service typically includes concrete service characteristics such as supported regions, SLAs, capacity constraints, and operational boundaries. For Azure Red Hat OpenShift standard architecture, this is likely to include specific limits/quotas and operational parameters that are not general knowledge, fitting the limits-quotas sub-skill. The content is focused on how the service is defined and managed, not just conceptual overview. |
| [Configure Microsoft Entra authentication (CLI)](https://learn.microsoft.com/en-us/azure/openshift/configure-azure-ad-cli) | security | 0.78 | CLI-based configuration of Entra authentication for ARO with specific commands, permissions, and callback URLs; clearly product-specific security configuration. |
| [Configure Microsoft Entra authentication (Portal)](https://learn.microsoft.com/en-us/azure/openshift/configure-azure-ad-ui) | security | 0.78 | Covers Entra app registration, callback URL, client secret, and OpenShift console integration; includes product-specific auth configuration values and scopes. |
| [Configure Azure Monitor managed service for Prometheus remote write](https://learn.microsoft.com/en-us/azure/openshift/howto-remotewrite-prometheus) | integrations | 0.76 | Configures remote write from built-in Prometheus on ARO to Azure Monitor managed Prometheus; includes endpoint, auth, and config parameters unique to this integration. |
| [Choose your permanent cluster settings](https://learn.microsoft.com/en-us/azure/openshift/howto-choose-cluster-configuration) | decision-making | 0.75 | Walks through immutable options, available values, and implications before creation; helps choose configurations with long-term impact, matching decision-making guidance. |
| [Configure Azure NetApp Files for OpenShift Virtualization](https://learn.microsoft.com/en-us/azure/openshift/howto-netapp-files) | integrations | 0.75 | Describes using Trident CSI driver and operator with ARO and OpenShift Virtualization; includes integration-specific configuration steps. |
| [Configure an external authentication provider](https://learn.microsoft.com/en-us/azure/openshift/howto-configure-external-authentication) | security | 0.75 | Covers configuring external OIDC identity providers, including auth-related configuration parameters and integration specifics; fits security configuration criteria. |
| [Enable control plane logs](https://learn.microsoft.com/en-us/azure/openshift/howto-enable-control-plane-logs) | configuration | 0.75 | Describes configuring Azure Monitor diagnostic settings for the Microsoft.RedHatOpenShift/HCPOpenShiftClusters resource, including log categories and destinations, which are product-specific logging configuration details. |
| [Manage customer data access requests](https://learn.microsoft.com/en-us/azure/openshift/howto-use-lockbox) | security | 0.74 | Explains how Lockbox mediates support access to ARO resources, including approval flows and scopes; security/compliance configuration specific to this integration. |
| [Use Azure Key Vault secrets](https://learn.microsoft.com/en-us/azure/openshift/howto-use-key-vault-secrets) | integrations | 0.72 | How-to article for using Azure Key Vault Provider with Secrets Store CSI Driver on Azure Red Hat OpenShift. This typically includes provider-specific configuration objects (SecretProviderClass), parameter names, and Azure-specific settings needed to mount Key Vault secrets into pods—details that are product- and integration-specific rather than generic Kubernetes knowledge. |
| [Access workload metrics in the web console](https://learn.microsoft.com/en-us/azure/openshift/howto-access-workload-metrics) | configuration | 0.70 | Shows how to enable user-workload monitoring and access metrics; includes specific monitoring configuration steps and constraints (no platform metrics). |
| [Add pull secrets to access private registries](https://learn.microsoft.com/en-us/azure/openshift/how-to-add-pull-secrets) | configuration | 0.70 | Describes adding extra pull secrets and likely includes secret formats and fields; product-specific configuration of image pull authentication. |
| [Compare Azure Red Hat OpenShift architectures](https://learn.microsoft.com/en-us/azure/openshift/concepts-classic-hosted-control-planes-comparison) | decision-making | 0.70 | Compares two ARO architecture models with concrete differences in control plane deployment, scaling, networking, and upgrades to guide which to choose; fits decision-making criteria. |
| [Configure Prometheus persistence](https://learn.microsoft.com/en-us/azure/openshift/howto-prometheus-persistence) | configuration | 0.70 | Prometheus persistence setup on Azure Red Hat OpenShift usually requires specific storage class names, PVC configuration, and OpenShift monitoring stack settings. These are concrete configuration parameters and patterns unique to Prometheus on ARO, not generic Prometheus concepts. |
| [Configure capacity reservations by using machine sets](https://learn.microsoft.com/en-us/azure/openshift/howto-capacity-reservations) | configuration | 0.70 | Describes configuring machine sets with capacity reservation groups, including VM size, region, and instance count parameters; product-specific configuration for capacity reservations. |
| [Configure cluster autoscaling](https://learn.microsoft.com/en-us/azure/openshift/howto-cluster-auto-scaling) | configuration | 0.70 | Describes cluster-wide autoscaling across node pools, likely with specific autoscaler parameters and ranges; product-specific configuration details. |
| [Configure custom DNS](https://learn.microsoft.com/en-us/azure/openshift/howto-custom-dns) | configuration | 0.70 | DNS resolver configuration and cluster requirements are product-specific network configuration details. |
| [Create a node pool](https://learn.microsoft.com/en-us/azure/openshift/howto-create-hosted-node-pool) | configuration | 0.70 | Details node pool properties, many immutable, and options for OS disk encryption with CMK or encryption at host; includes property reference and allowed values. |
| [Create a restore of a cluster application with Velero](https://learn.microsoft.com/en-us/azure/openshift/howto-create-a-restore) | deployment | 0.70 | Provides detailed, product-specific procedure to prepare environment and perform application restores on Azure Red Hat OpenShift using Velero, including required Azure CLI version. |
| [Create a service principal](https://learn.microsoft.com/en-us/azure/openshift/howto-create-service-principal) | security | 0.70 | Step-by-step creation of Microsoft Entra service principal for ARO; includes specific role/permission requirements and CLI parameters unique to this deployment scenario. |
| [Create an Azure Files storage class](https://learn.microsoft.com/en-us/azure/openshift/howto-create-a-storageclass) | configuration | 0.70 | Step-by-step creation of a StorageClass that dynamically provisions Azure Files for ARO 4, with CLI version requirements and product-specific configuration objects. |
| [Deploy an application from source code](https://learn.microsoft.com/en-us/azure/openshift/howto-deploy-with-s2i) | deployment | 0.70 | Walks through Source-to-Image builds on ARO with OpenShift-specific build and deployment configuration; product-specific deployment pattern. |
| [Deploy an application using OpenShift Serverless](https://learn.microsoft.com/en-us/azure/openshift/howto-deploy-with-serverless) | deployment | 0.70 | Uses OpenShift Serverless on ARO with configuration for scaling and event triggers; deployment pattern specific to this platform. |
| [Deploy and configure an application using workload identity](https://learn.microsoft.com/en-us/azure/openshift/howto-deploy-configure-application) | security | 0.70 | Shows how to configure an app to use workload identity on managed identity clusters, including identity bindings and permissions. |
| [Deploy and configure an application using workload identity](https://learn.microsoft.com/en-us/azure/openshift/howto-deploy-configure-application-with-workload-identity) | integrations | 0.70 | Explains using Azure Workload Identity with pods, including webhook behavior and annotations; involves integration-specific configuration parameters and patterns. |
| [Deploy infrastructure nodes](https://learn.microsoft.com/en-us/azure/openshift/howto-infrastructure-nodes) | best-practices | 0.70 | Provides recommendations like deploying three machine sets for infra components and cost considerations; product-specific deployment and sizing guidance. |
| [Enable FIPS on a cluster](https://learn.microsoft.com/en-us/azure/openshift/howto-enable-fips-openshift) | security | 0.70 | Explains how to enable FIPS 140 on ARO clusters with product-specific steps and constraints tied to compliance requirements, beyond generic FIPS concepts. |
| [Manually update cluster certificates](https://learn.microsoft.com/en-us/azure/openshift/howto-update-certificates) | troubleshooting | 0.70 | Describes resolving failed automatic certificate updates using az aro update, including impact (worker restart) and product-specific remediation steps for certificate issues. |
| [Migrate from OpenShift SDN to OVN-Kubernetes](https://learn.microsoft.com/en-us/azure/openshift/howto-sdn-to-ovn) | deployment | 0.70 | Describes a product-specific migration path between OpenShift SDN and OVN-Kubernetes, including version support and operational steps, which are unique deployment/migration details. |
| [Plan your cluster network](https://learn.microsoft.com/en-us/azure/openshift/howto-plan-cluster-network) | architecture-patterns | 0.70 | A cluster network planning guide for ARO HCP that includes concrete, product-specific guidance on virtual network layout, required subnets, and IP ranges. It provides detailed, prescriptive patterns for how to structure networking for this specific service (for example, dedicated subnets for worker nodes and control plane connectivity, required address ranges, and separation of traffic), which are implementation-specific patterns not generally known from training. |
| [Pull immutable images from a mirror](https://learn.microsoft.com/en-us/azure/openshift/howto-configure-cluster-immutable-images) | configuration | 0.70 | Covers configuring image digest mirrors with specific syntax and constraints (digest-only, mirror order); detailed configuration behavior unique to this product. |
| [Replace cluster identity](https://learn.microsoft.com/en-us/azure/openshift/howto-replace-cluster-identity) | configuration | 0.70 | The article describes how to replace platform workload identities and the cluster identity for an existing Azure Red Hat OpenShift cluster. This operation is highly product-specific and likely includes exact commands, parameters, and required resource relationships (for example, identity resource groups, names, and bindings) that an LLM wouldn’t reliably know from training. The content is centered on changing configuration of identities rather than general security theory or troubleshooting, so configuration is the best fit. |
| [Rotate service principal credentials](https://learn.microsoft.com/en-us/azure/openshift/howto-service-principal-credential-rotation) | security | 0.70 | Contains product-specific steps and Azure CLI commands for rotating Microsoft Entra ID service principal credentials tied to Azure Red Hat OpenShift clusters, including required parameters and sequence of operations that are not generic knowledge. |
| [Scale and configure node pools](https://learn.microsoft.com/en-us/azure/openshift/howto-manage-hosted-node-pools) | configuration | 0.70 | Explains scaling, labels, taints, node drain behavior, and deletion; uses product-specific configuration fields and behaviors for node pools. |
| [Segregate worker nodes into subnets](https://learn.microsoft.com/en-us/azure/openshift/howto-segregate-machinesets) | configuration | 0.70 | How-to guide with product-specific steps and configuration objects for placing worker machine sets into different private subnets; includes Azure/OpenShift-specific resource and parameter usage beyond generic knowledge. |
| [Service definition](https://learn.microsoft.com/en-us/azure/openshift/openshift-hosted-service-definition) | limits-quotas | 0.70 | Service definition typically includes explicit capabilities, limitations, SLAs, and constraints specific to hosted control planes; these are numeric/plan-specific limits not known generically. |
| [Set up OADP](https://learn.microsoft.com/en-us/azure/openshift/set-up-openshift-data-protection) | configuration | 0.70 | Procedure to install and configure OADP operator, including CRDs and storage settings; contains specific configuration parameters and values. |
| [Support policies](https://learn.microsoft.com/en-us/azure/openshift/support-policies-v4) | best-practices | 0.70 | Defines which internal modifications are supported vs unsupported and how they affect supportability; product-specific DO/DON'T guidance and edge cases. |
| [Tag resources using Azure Policy](https://learn.microsoft.com/en-us/azure/openshift/howto-tag-resources) | configuration | 0.70 | Involves creating JSON policy definitions/assignments and remediation for ARO-managed resource groups, with specific parameters and behavior. |
| [Understand managed identities](https://learn.microsoft.com/en-us/azure/openshift/howto-understand-managed-identities) | security | 0.70 | An article on understanding managed identities in ARO is likely to include product-specific security configuration details: which managed identities are created, how they are scoped, required role assignments, and how ARO components use them to access Azure resources. These are concrete IAM patterns and role/scope configurations unique to ARO, fitting the security sub-skill. This goes beyond generic managed identity concepts. |
| [Update pull secret for a cluster](https://learn.microsoft.com/en-us/azure/openshift/howto-add-update-pull-secret) | configuration | 0.70 | How-to for adding/updating Red Hat pull secrets on existing Azure Red Hat OpenShift clusters, including product-specific commands/fields and configuration steps that go beyond generic knowledge. |
| [Use Admin Kubeconfig](https://learn.microsoft.com/en-us/azure/openshift/howto-kubeconfig) | configuration | 0.70 | Provides concrete, product-specific procedure and CLI usage to regain access to Azure Red Hat OpenShift clusters via Admin Kubeconfig when certain components are down. |
| [Use Azure Container registry](https://learn.microsoft.com/en-us/azure/openshift/howto-use-acr-with-aro) | integrations | 0.70 | The page explains how to use Azure Container Registry from an Azure Red Hat OpenShift cluster, including storing Docker credentials in Kubernetes secrets and using image pull secrets in pod specs. This is a product-specific integration pattern with concrete resource types and configuration steps, not just conceptual guidance. |
| [Use the built-in container registry](https://learn.microsoft.com/en-us/azure/openshift/built-in-container-registry) | configuration | 0.70 | The page describes configuring the integrated container image registry for Azure Red Hat OpenShift 4, which typically involves product-specific configuration objects (such as image registry settings in cluster configuration), secret names, and parameter values unique to ARO’s built-in registry. This is concrete, product-specific configuration guidance rather than a generic overview. |
| [Configure Resource Health alerts](https://learn.microsoft.com/en-us/azure/openshift/howto-monitor-alerts) | configuration | 0.68 | Configuring Azure Monitor/Resource Health alerts for ARO clusters generally involves specific signal names, metric or activity log definitions, and alert rule configuration parameters (conditions, scopes, resource types). These are product-specific configuration details rather than conceptual monitoring guidance. |
| [Deploy an Open Liberty/WebSphere Liberty Java app](https://learn.microsoft.com/en-us/azure/openshift/howto-deploy-java-liberty-app) | deployment | 0.68 | Uses Azure Marketplace offer to provision ARO plus Liberty operators and images; includes product-specific deployment wiring and options. |
| [Secure OpenShift with Azure Front Door](https://learn.microsoft.com/en-us/azure/openshift/howto-secure-openshift-with-front-door) | security | 0.68 | Describes securing ARO access via Azure Front Door Premium with product-specific configuration; likely includes concrete security settings and integration parameters. |
| [Back up applications](https://learn.microsoft.com/en-us/azure/openshift/back-up-applications-hosted) | configuration | 0.65 | Details creating backup resources, schedules, and storage locations for Azure Blob; includes product-specific OADP configuration fields. |
| [Create a cluster with customizations](https://learn.microsoft.com/en-us/azure/openshift/howto-create-custom-hosted-cluster) | configuration | 0.65 | Describes full cluster creation via CLI/Bicep including network, identities, role assignments, and node pool configuration; likely includes specific parameter names and allowed values. |
| [Create a cluster with managed identities](https://learn.microsoft.com/en-us/azure/openshift/howto-create-openshift-cluster) | configuration | 0.65 | Article focuses on creating clusters with managed identities vs service principals; likely includes specific configuration parameters and constraints unique to Azure Red Hat OpenShift identity setup. |
| [Frequently asked questions](https://learn.microsoft.com/en-us/azure/openshift/openshift-faq) | limits-quotas | 0.65 | Service FAQs for managed platforms commonly include specific cluster limits, supported regions/SKUs, version support, and constraints (for example, max nodes per cluster, supported VM sizes). These numeric and capability constraints are expert, product-specific knowledge that go beyond generic OpenShift understanding. |
| [Responsibility matrix](https://learn.microsoft.com/en-us/azure/openshift/responsibility-matrix) | decision-making | 0.65 | Responsibility matrix defines who owns which operational tasks; this is decision guidance for roles and processes specific to the service. |
| [Restore applications](https://learn.microsoft.com/en-us/azure/openshift/restore-applications-hosted) | configuration | 0.65 | Explains restore workflows, including CR configuration and options for same/different clusters or regions; uses product-specific restore parameters. |
| [Upgrade a cluster](https://learn.microsoft.com/en-us/azure/openshift/howto-upgrade-cluster) | configuration | 0.65 | Describes y-stream and z-stream upgrades, version skew constraints, and CLI parameters; includes product-specific version compatibility rules and upgrade configuration. |
| [Use spot nodes](https://learn.microsoft.com/en-us/azure/openshift/howto-spot-nodes) | configuration | 0.65 | Describes how to configure ARO to use Spot VMs, which will involve product-specific settings and parameters beyond generic Spot VM usage. |
| [Create a backup of a cluster application with Velero](https://learn.microsoft.com/en-us/azure/openshift/howto-create-a-backup) | deployment | 0.64 | Product-specific backup procedure using Velero on ARO, including required components and configuration; oriented to operational deployment/DR patterns. |
| [Create a private cluster](https://learn.microsoft.com/en-us/azure/openshift/howto-create-private-cluster-4x) | deployment | 0.60 | Private cluster creation typically involves specific deployment and networking requirements (CLI version constraints, environment prep) that are product-specific deployment details. |
| [Deploy a cluster with an ARM template or Bicep](https://learn.microsoft.com/en-us/azure/openshift/quickstart-openshift-arm-bicep-template) | deployment | 0.60 | ARM/Bicep deployment article likely includes deployment-specific parameters and constraints for Azure Red Hat OpenShift clusters, which are product-specific deployment patterns. |
| [Use GPU workloads](https://learn.microsoft.com/en-us/azure/openshift/howto-gpu-workloads) | integrations | 0.60 | GPU workload enablement requires specific driver, node, and scheduling configuration parameters unique to ARO/OpenShift. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Overview of OVN-Kubernetes](https://learn.microsoft.com/en-us/azure/openshift/concepts-ovn-kubernetes) | 0.45 | High-level overview of OVN-Kubernetes as network provider; likely conceptual without detailed parameter tables or numeric thresholds. |
| [Support lifecycle](https://learn.microsoft.com/en-us/azure/openshift/support-lifecycle-hosted) | 0.40 | Support lifecycle and versions; mostly timelines and version support policy, not configuration, limits, or troubleshooting details as defined. |
| [Support lifecycle for Azure Red Hat OpenShift 4](https://learn.microsoft.com/en-us/azure/openshift/support-lifecycle) | 0.40 | Support lifecycle and version policy; mostly timelines and support windows, not configuration, limits, or troubleshooting mappings. |
| [Upgrade a cluster](https://learn.microsoft.com/en-us/azure/openshift/howto-upgrade) | 0.40 | Update procedure for clusters; summary suggests step-by-step lifecycle operations without explicit error mappings, limits, or config tables. |
| [Use Confidential Containers to protect sensitive data](https://learn.microsoft.com/en-us/azure/openshift/confidential-containers-overview) | 0.40 | Primarily an overview of confidential containers benefits and concepts; no clear indication of concrete configuration parameters, limits, or error mappings. |
| [Connect to a cluster quickly](https://learn.microsoft.com/en-us/azure/openshift/connect-hosted-control-planes-cluster) | 0.35 | Quickstart to request temporary admin credentials and connect; mostly procedural without deep config tables or error mappings. |
| [Create a cluster](https://learn.microsoft.com/en-us/azure/openshift/create-cluster) | 0.35 | Quickstart for creating a standard architecture cluster; primarily procedural without detailed config matrices or product-specific constraints. |
| [Connect to a cluster](https://learn.microsoft.com/en-us/azure/openshift/connect-cluster) | 0.30 | Quickstart for connecting to a standard architecture cluster; basic access steps without deep configuration or troubleshooting content. |
| [Create a default cluster](https://learn.microsoft.com/en-us/azure/openshift/quickstart-create-default-hosted-cluster) | 0.30 | Quickstart for creating a default cluster; primarily step-by-step tutorial without detailed config matrices or limits. |
| [Delete a cluster](https://learn.microsoft.com/en-us/azure/openshift/delete-cluster) | 0.30 | Quickstart for deleting a cluster; mostly procedural steps, no clear indication of detailed constraints or configuration references. |
| [Delete a cluster](https://learn.microsoft.com/en-us/azure/openshift/delete-hosted-control-planes-cluster) | 0.30 | Describes deleting a cluster and related resources; straightforward operations without detailed limits, configs, or troubleshooting content. |
| [Deploy a JBoss EAP Java app](https://learn.microsoft.com/en-us/azure/openshift/howto-deploy-java-jboss-enterprise-application-platform-app) | 0.30 | Quickstart/tutorial for deploying JBoss EAP on Azure Red Hat OpenShift via the portal. It focuses on step-by-step setup using a Marketplace offer, not on limits, configuration matrices, error codes, or product-specific parameter tables. No clear expert-only limits, quotas, or specialized configuration references are indicated. |
| [Overview of OADP](https://learn.microsoft.com/en-us/azure/openshift/overview-openshift-data-protection) | 0.30 | Overview of OADP and its role; conceptual explanation of backup/restore without detailed configuration tables or limits. |
| [Upgrade a cluster with managed identities enabled](https://learn.microsoft.com/en-us/azure/openshift/howto-upgrade-aro-openshift-cluster) | 0.30 | This is an upgrade how-to for clusters with managed identities. It is likely a procedural tutorial (using web console or MUO) without configuration matrices, limits, or detailed diagnostic mappings. It describes lifecycle operations rather than expert-only configuration parameters or troubleshooting details. |
| [Overview of egress lockdown](https://learn.microsoft.com/en-us/azure/openshift/concepts-egress-lockdown) | 0.20 | Described as an overview of egress lockdown. The summary focuses on conceptual explanation of required domains/URLs and purpose, without clear indication of detailed endpoint lists, tables, or configuration parameters. Likely high-level architecture/behavior rather than expert configuration data. |
| [Set up OpenShift Virtualization](https://learn.microsoft.com/en-us/azure/openshift/howto-create-openshift-virtualization) | 0.20 | Page appears to be a how-to/tutorial for enabling and using OpenShift Virtualization on Azure Red Hat OpenShift, without clear evidence of detailed limits, configuration parameter tables, error-code-based troubleshooting, or other product-specific expert references as defined. Based on the available summary, it reads as a usage guide rather than a deep reference for limits, configuration matrices, or decision criteria. |
| [What's new with Azure Red Hat OpenShift?](https://learn.microsoft.com/en-us/azure/openshift/azure-redhat-openshift-release-notes) | 0.20 | Release notes summary page; likely version/news oriented without structured limits, configs, or troubleshooting matrices. |
| [About Azure Red Hat OpenShift](https://learn.microsoft.com/en-us/azure/openshift/intro-openshift) | 0.10 | High-level introduction and benefits of Azure Red Hat OpenShift; no detailed limits, configs, or error mappings. |
| [Networking](https://learn.microsoft.com/en-us/azure/openshift/concepts-networking) | - | Networking article is an overview with diagrams and endpoint lists but no specific configuration tables, limits, or product-unique patterns with quantified guidance. |
