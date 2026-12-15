---
name: azure-redhat-openshift
description: Expert knowledge for Azure Red Hat OpenShift development including troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. Use when configuring ARO clusters, hosted control planes, Entra/OIDC auth, Azure Monitor, or Key Vault CSI, and other Azure Red Hat OpenShift related development tasks. Not for Azure Kubernetes Service (AKS) (use azure-kubernetes-service), Azure Container Apps (use azure-container-apps), Azure Virtual Machines (use azure-virtual-machines), Azure App Service (use azure-app-service).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-15"
  generator: "docs2skills/1.0.0"
---
# Azure Red Hat OpenShift Skill

This skill provides expert guidance for Azure Red Hat OpenShift. Covers troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Troubleshooting | L37-L42 | Diagnosing and resolving common Azure Red Hat OpenShift issues, plus step-by-step guidance for manually updating and managing cluster TLS/ingress certificates. |
| Best Practices | L43-L50 | Best practices for sizing and deploying ARO clusters and infra nodes, optimizing OpenShift Virtualization VMs, and keeping configurations within supported Azure/ARO limits. |
| Decision Making | L51-L57 | Guidance on choosing ARO deployment models, selecting immutable hosted cluster settings, and understanding shared responsibilities between Microsoft and customers for ARO operations. |
| Architecture & Design Patterns | L58-L62 | Planning network topology for ARO HCP clusters, including VNet design, subnets, private endpoints, connectivity options, and required ports and dependencies. |
| Limits & Quotas | L63-L70 | ARO limits, quotas, and service definitions, including FAQs, hosted control plane capabilities, and configuring multiple IPs on Azure load balancers. |
| Security | L71-L90 | Securing ARO clusters: identity & auth (Entra, OIDC, workload identities), disk/etcd encryption, NSGs & egress control, FIPS, Front Door protection, Lockbox, and credential/key rotation. |
| Configuration | L91-L124 | Configuring ARO clusters and hosted control planes: networking, storage, identities, autoscaling, logging/metrics, backups/restores, encryption, and registry/pull secret settings. |
| Integrations & Coding Patterns | L125-L136 | Patterns for connecting ARO to Azure services: ACR image pulls, workload identity, Prometheus→Azure Monitor, GPU workloads, NetApp Files storage, and Key Vault via CSI. |
| Deployment | L137-L147 | Deploying and migrating ARO clusters and apps, including private/standard setups, S2I and serverless deployment, WebSphere Liberty, Velero backup/restore, and SDN→OVN networking changes. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Manually update Azure Red Hat OpenShift certificates | https://learn.microsoft.com/en-us/azure/openshift/howto-update-certificates |
| Troubleshoot common Azure Red Hat OpenShift issues | https://learn.microsoft.com/en-us/azure/openshift/troubleshoot |

### Best Practices
| Topic | URL |
|-------|-----|
| Optimize VM deployments on OpenShift Virtualization in ARO | https://learn.microsoft.com/en-us/azure/openshift/best-practices-openshift-virtualization |
| Deploy and size infrastructure nodes in ARO | https://learn.microsoft.com/en-us/azure/openshift/howto-infrastructure-nodes |
| Deploy and manage large OpenShift clusters on Azure | https://learn.microsoft.com/en-us/azure/openshift/howto-large-clusters |
| Follow supportable configuration policies for ARO standard clusters | https://learn.microsoft.com/en-us/azure/openshift/support-policies-v4 |

### Decision Making
| Topic | URL |
|-------|-----|
| Choose between ARO standard and hosted control planes | https://learn.microsoft.com/en-us/azure/openshift/concepts-classic-hosted-control-planes-comparison |
| Select immutable ARO hosted cluster settings | https://learn.microsoft.com/en-us/azure/openshift/howto-choose-cluster-configuration |
| Understand responsibility matrix for ARO operations | https://learn.microsoft.com/en-us/azure/openshift/responsibility-matrix |

### Architecture & Design Patterns
| Topic | URL |
|-------|-----|
| Plan networking for Azure Red Hat OpenShift HCP clusters | https://learn.microsoft.com/en-us/azure/openshift/howto-plan-cluster-network |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Configure multiple IPs for ARO load balancers | https://learn.microsoft.com/en-us/azure/openshift/howto-multiple-ips |
| Review Azure Red Hat OpenShift FAQs and limits | https://learn.microsoft.com/en-us/azure/openshift/openshift-faq |
| Understand capabilities and limits of ARO hosted control planes | https://learn.microsoft.com/en-us/azure/openshift/openshift-hosted-service-definition |
| Understand Azure Red Hat OpenShift standard service definitions | https://learn.microsoft.com/en-us/azure/openshift/openshift-service-definitions |

### Security
| Topic | URL |
|-------|-----|
| Configure required managed identities and roles for ARO HCP | https://learn.microsoft.com/en-us/azure/openshift/concepts-managed-identities |
| Configure Microsoft Entra auth for ARO via CLI | https://learn.microsoft.com/en-us/azure/openshift/configure-azure-ad-cli |
| Configure Microsoft Entra auth for ARO via portal | https://learn.microsoft.com/en-us/azure/openshift/configure-azure-ad-ui |
| Use custom Network Security Groups with ARO | https://learn.microsoft.com/en-us/azure/openshift/howto-bring-nsg |
| Encrypt ARO OS disks with customer-managed keys | https://learn.microsoft.com/en-us/azure/openshift/howto-byok |
| Configure external OIDC authentication for ARO hosted clusters | https://learn.microsoft.com/en-us/azure/openshift/howto-configure-external-authentication |
| Create service principal for Azure Red Hat OpenShift deployment | https://learn.microsoft.com/en-us/azure/openshift/howto-create-service-principal |
| Configure applications with ARO workload identity | https://learn.microsoft.com/en-us/azure/openshift/howto-deploy-configure-application |
| Enable FIPS compliance on Azure Red Hat OpenShift | https://learn.microsoft.com/en-us/azure/openshift/howto-enable-fips-openshift |
| Reconcile federated identity for ARO managed workloads | https://learn.microsoft.com/en-us/azure/openshift/howto-reconcile-federated-identity-credentials |
| Restrict and allow egress traffic for ARO clusters | https://learn.microsoft.com/en-us/azure/openshift/howto-restrict-egress |
| Rotate customer-managed etcd encryption keys on ARO HCP | https://learn.microsoft.com/en-us/azure/openshift/howto-rotate-encryption-key |
| Secure Azure Red Hat OpenShift apps with Azure Front Door | https://learn.microsoft.com/en-us/azure/openshift/howto-secure-openshift-with-front-door |
| Rotate Microsoft Entra service principal credentials for ARO | https://learn.microsoft.com/en-us/azure/openshift/howto-service-principal-credential-rotation |
| Configure and use managed identities in Azure Red Hat OpenShift | https://learn.microsoft.com/en-us/azure/openshift/howto-understand-managed-identities |
| Control Microsoft support access to ARO with Azure Lockbox | https://learn.microsoft.com/en-us/azure/openshift/howto-use-lockbox |

### Configuration
| Topic | URL |
|-------|-----|
| Back up ARO hosted applications with OADP to Azure Blob | https://learn.microsoft.com/en-us/azure/openshift/back-up-applications-hosted |
| Configure built-in container registry for Azure Red Hat OpenShift | https://learn.microsoft.com/en-us/azure/openshift/built-in-container-registry |
| Configure cluster-wide HTTP/HTTPS proxy in ARO | https://learn.microsoft.com/en-us/azure/openshift/cluster-wide-proxy-configure |
| Configure DNS forwarding on Azure Red Hat OpenShift | https://learn.microsoft.com/en-us/azure/openshift/dns-forwarding |
| Configure pull secrets for private registries in ARO | https://learn.microsoft.com/en-us/azure/openshift/how-to-add-pull-secrets |
| Enable and view user-workload metrics in ARO hosted console | https://learn.microsoft.com/en-us/azure/openshift/howto-access-workload-metrics |
| Manage Red Hat pull secrets on ARO clusters | https://learn.microsoft.com/en-us/azure/openshift/howto-add-update-pull-secret |
| Configure capacity reservations via machine sets in ARO | https://learn.microsoft.com/en-us/azure/openshift/howto-capacity-reservations |
| Enable jumbo MTU for ARO cluster networks | https://learn.microsoft.com/en-us/azure/openshift/howto-change-maximum-transmission-unit |
| Configure cluster autoscaler for ARO hosted control planes | https://learn.microsoft.com/en-us/azure/openshift/howto-cluster-auto-scaling |
| Configure Azure File StorageClass on ARO | https://learn.microsoft.com/en-us/azure/openshift/howto-configure-azure-file-storageclass |
| Configure Azure Files StorageClass on ARO HCP | https://learn.microsoft.com/en-us/azure/openshift/howto-configure-azure-files-hosted-cluster |
| Configure immutable image digest mirrors in ARO | https://learn.microsoft.com/en-us/azure/openshift/howto-configure-cluster-immutable-images |
| Create Azure Files StorageClass on ARO 4 | https://learn.microsoft.com/en-us/azure/openshift/howto-create-a-storageclass |
| Configure custom ARO hosted control planes cluster via CLI/Bicep | https://learn.microsoft.com/en-us/azure/openshift/howto-create-custom-hosted-cluster |
| Create ARO hosted node pools with encryption options | https://learn.microsoft.com/en-us/azure/openshift/howto-create-hosted-node-pool |
| Configure managed identities for standard OpenShift clusters | https://learn.microsoft.com/en-us/azure/openshift/howto-create-openshift-cluster |
| Configure custom DNS resolvers for ARO clusters | https://learn.microsoft.com/en-us/azure/openshift/howto-custom-dns |
| Enable and route ARO HCP control plane logs | https://learn.microsoft.com/en-us/azure/openshift/howto-enable-control-plane-logs |
| Use Admin Kubeconfig for ARO cluster access | https://learn.microsoft.com/en-us/azure/openshift/howto-kubeconfig |
| Scale and configure ARO hosted node pools | https://learn.microsoft.com/en-us/azure/openshift/howto-manage-hosted-node-pools |
| Configure Azure Resource Health alerts for ARO clusters | https://learn.microsoft.com/en-us/azure/openshift/howto-monitor-alerts |
| Configure Prometheus persistent storage on ARO | https://learn.microsoft.com/en-us/azure/openshift/howto-prometheus-persistence |
| Update workload and cluster identities in Azure Red Hat OpenShift | https://learn.microsoft.com/en-us/azure/openshift/howto-replace-cluster-identity |
| Segregate Azure Red Hat OpenShift worker subnets | https://learn.microsoft.com/en-us/azure/openshift/howto-segregate-machinesets |
| Configure Azure Spot VMs in ARO clusters | https://learn.microsoft.com/en-us/azure/openshift/howto-spot-nodes |
| Tag ARO managed resources using Azure Policy | https://learn.microsoft.com/en-us/azure/openshift/howto-tag-resources |
| Upgrade ARO hosted control planes and node pools safely | https://learn.microsoft.com/en-us/azure/openshift/howto-upgrade-cluster |
| Restore ARO hosted applications from OADP backups | https://learn.microsoft.com/en-us/azure/openshift/restore-applications-hosted |
| Install and configure OADP on ARO hosted clusters | https://learn.microsoft.com/en-us/azure/openshift/set-up-openshift-data-protection |

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Configure ACR image pulls via managed identity in ARO | https://learn.microsoft.com/en-us/azure/openshift/howto-configure-acr-managed-identity |
| Deploy ARO workloads using Azure Workload Identity | https://learn.microsoft.com/en-us/azure/openshift/howto-deploy-configure-application-with-workload-identity |
| Forward ARO hosted Prometheus metrics to Azure Monitor | https://learn.microsoft.com/en-us/azure/openshift/howto-forward-metrics-azure-monitor |
| Run NVIDIA GPU workloads on Azure Red Hat OpenShift | https://learn.microsoft.com/en-us/azure/openshift/howto-gpu-workloads |
| Configure Azure NetApp Files storage for ARO | https://learn.microsoft.com/en-us/azure/openshift/howto-netapp-files |
| Send ARO Prometheus metrics to Azure Monitor via remote write | https://learn.microsoft.com/en-us/azure/openshift/howto-remotewrite-prometheus |
| Integrate Azure Container Registry with Azure Red Hat OpenShift | https://learn.microsoft.com/en-us/azure/openshift/howto-use-acr-with-aro |
| Integrate Azure Key Vault secrets with ARO via CSI | https://learn.microsoft.com/en-us/azure/openshift/howto-use-key-vault-secrets |

### Deployment
| Topic | URL |
|-------|-----|
| Back up Azure Red Hat OpenShift apps with Velero | https://learn.microsoft.com/en-us/azure/openshift/howto-create-a-backup |
| Create ARO application restore using Velero | https://learn.microsoft.com/en-us/azure/openshift/howto-create-a-restore |
| Deploy private Azure Red Hat OpenShift standard clusters | https://learn.microsoft.com/en-us/azure/openshift/howto-create-private-cluster-4x |
| Deploy WebSphere Liberty on Azure Red Hat OpenShift | https://learn.microsoft.com/en-us/azure/openshift/howto-deploy-java-liberty-app |
| Deploy applications from source to ARO using S2I | https://learn.microsoft.com/en-us/azure/openshift/howto-deploy-with-s2i |
| Deploy serverless applications on Azure Red Hat OpenShift | https://learn.microsoft.com/en-us/azure/openshift/howto-deploy-with-serverless |
| Migrate ARO networking from SDN to OVN-Kubernetes | https://learn.microsoft.com/en-us/azure/openshift/howto-sdn-to-ovn |
| Deploy standard OpenShift clusters with ARM or Bicep | https://learn.microsoft.com/en-us/azure/openshift/quickstart-openshift-arm-bicep-template |