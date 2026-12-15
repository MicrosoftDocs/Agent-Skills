---
generated_at: '2026-12-15'
category_descriptions:
  limits-quotas: ACI CPU/memory sizing, service behavior limits, subscription quotas,
    standby pool constraints, and virtual network scenarios/capacity for container
    instances.
  configuration: 'Configuring ACI container groups and serverless sandboxes: networking,
    DNS, env vars, probes, GPUs, volumes, logging/monitoring, restart/standby pools,
    and runtime command/entrypoint control.'
  integrations: Using sandbox REST, gateway, and gRPC APIs to run commands in serverless
    sandboxes, generate clients from protobuf, and integrate ACI sandboxes into your
    applications.
  security: 'Securing ACI: sandbox traffic control, TLS/HTTPS, encryption, secrets/images,
    identities/RBAC, registry access, secure mounts, DNS protection, and Azure Policy.'
  architecture-patterns: Design patterns for giving ACI containers static inbound/outbound
    IPs using Application Gateway, firewalls, and NAT Gateway for controlled, predictable
    network egress/ingress.
  best-practices: 'Guidance on designing and running ACI workloads reliably: resource
    sizing, networking, storage, security, scaling, image management, and operational
    best practices.'
  troubleshooting: Diagnosing ACI issues via logs/events, understanding standby pool
    health, and interpreting provisioning/runtime states to troubleshoot deployment
    and container failures.
  deployment: Using GitHub Actions to build, push, and automatically deploy container
    images to Azure Container Instances, including workflow YAML setup and authentication
    configuration.
  decision-making: Guidance on cost-optimizing ACI with Spot containers and using
    prediction-based sizing to configure and right-size Azure Container Instances
    standby pools.
skill_description: Expert knowledge for Azure Container Instances development including
  troubleshooting, best practices, decision making, architecture & design patterns,
  limits & quotas, security, configuration, integrations & coding patterns, and deployment.
  Use when configuring ACI container groups, VNET networking, sandbox APIs, GitHub
  Actions deploy, or Spot containers, and other Azure Container Instances related
  development tasks. Not for Azure Container Apps (use azure-container-apps), Azure
  Kubernetes Service (AKS) (use azure-kubernetes-service), Azure Virtual Machines
  (use azure-virtual-machines), Azure Batch (use azure-batch).
use_when: Use when configuring ACI container groups, VNET networking, sandbox APIs,
  GitHub Actions deploy, or Spot containers, and other Azure Container Instances related
  development tasks.
confusable_not_for: Not for Azure Container Apps (use azure-container-apps), Azure
  Kubernetes Service (AKS) (use azure-kubernetes-service), Azure Virtual Machines
  (use azure-virtual-machines), Azure Batch (use azure-batch).
---
# Azure Container Instances Crawl Report

## Summary

- **Total Pages**: 94
- **Fetched**: 94
- **Fetch Failed**: 0
- **Classified**: 63
- **Unclassified**: 31

### Incremental Update
- **New Pages**: 10
- **Updated Pages**: 14
- **Unchanged**: 70
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-container-instances/azure-container-instances.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 2 | 2.1% |
| best-practices | 1 | 1.1% |
| configuration | 31 | 33.0% |
| decision-making | 2 | 2.1% |
| deployment | 1 | 1.1% |
| integrations | 3 | 3.2% |
| limits-quotas | 5 | 5.3% |
| security | 14 | 14.9% |
| troubleshooting | 4 | 4.3% |
| *(Unclassified)* | 31 | 33.0% |

## Changes

### New Pages

- [Overview](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes)
- [Quickstart: Create your first serverless sandbox](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-quickstart)
- [Save and restore a sandbox](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-tutorial-save-restore)
- [Connect sandboxes to a virtual network](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-tutorial-virtual-network)
- [Control outbound traffic with Agent Grid](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-tutorial-agent-grid)
- [Access Azure resources with an agent identity](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-tutorial-agent-identity)
- [Run workloads in an enclave](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-tutorial-enclave)
- [REST and gateway API reference](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-api-reference)
- [Sandbox gateway protobuf reference](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-gateway-proto)
- [Azure file share using managed identity](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-volume-azure-files-managed-identity)

### Updated Pages

- [Frequently asked questions](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-faq)
  - Updated: 2025-11-17T08:00:00.000Z → 2026-11-12T08:00:00.000Z
- [YAML](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-reference-yaml)
  - Updated: 2026-07-25T08:00:00.000Z → 2026-12-01T23:03:00.000Z
- [Azure Policy built-ins](https://learn.microsoft.com/en-us/azure/container-instances/policy-reference)
  - Updated: 2025-11-17T08:00:00.000Z → 2026-11-20T23:05:00.000Z
- [FAQ](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-faq)
  - Updated: 2026-10-29T17:04:00.000Z → 2026-12-03T18:05:00.000Z
- [About Azure Container Instances](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-overview)
  - Updated: 2026-07-25T08:00:00.000Z → 2026-11-18T07:04:00.000Z
- [Virtual nodes on Azure Container Instances](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-virtual-nodes)
  - Updated: 2025-11-17T08:00:00.000Z → 2026-11-10T07:04:00.000Z
- [Use GPU resources (preview)](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-gpu)
  - Updated: 2025-11-21T05:55:00.000Z → 2026-11-17T08:00:00.000Z
- [Configure container group egress with NAT gateway](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-nat-gateway)
  - Updated: 2025-11-17T08:00:00.000Z → 2026-11-17T08:00:00.000Z
- [Overview](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-overview)
  - Updated: 2025-11-17T08:00:00.000Z → 2026-11-12T08:00:00.000Z
- [Create a standby pool](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-create)
  - Updated: 2025-11-17T08:00:00.000Z → 2026-11-12T08:00:00.000Z
- [Request a container from a standby pool](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-request-container)
  - Updated: 2025-11-17T08:00:00.000Z → 2026-11-11T08:00:00.000Z
- [Update or delete a standby pool](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-update-delete)
  - Updated: 2025-11-17T08:00:00.000Z → 2026-11-06T08:00:00.000Z
- [Get pool and container details](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-get-details)
  - Updated: 2025-11-17T08:00:00.000Z → 2026-11-17T23:04:00.000Z
- [Understand standby pool health](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-health-state)
  - Updated: 2025-11-17T08:00:00.000Z → 2026-11-12T08:00:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Resources and Quota Limits](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-resource-and-quota-limits) | limits-quotas | 0.95 | Explicitly documents compute, memory, and storage limits per container group, by region and OS, with concrete numeric values; this is time-sensitive expert data not reliably known from training. |
| [Sandbox gateway protobuf reference](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-gateway-proto) | integrations | 0.90 | Provides full sandboxgateway.proto definition and a C# CLI walkthrough for generating a gRPC client to interact with sandboxes. Contains detailed service/ RPC definitions, message types, and usage patterns that are specific to ACI sandbox gateway integration. |
| [Troubleshoot common issues](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-troubleshooting) | troubleshooting | 0.90 | Page is explicitly a troubleshooting guide for Azure Container Instances, organized around common issues when deploying/managing containers, with specific symptoms and resolutions that are product-specific. |
| [YAML](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-reference-yaml) | configuration | 0.90 | YAML reference pages list all configuration properties, parameter names, allowed values, and defaults for container groups in ACI. This is product-specific configuration detail organized as a reference, matching the configuration sub-skill. |
| [Azure file share using managed identity](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-volume-azure-files-managed-identity) | security | 0.85 | Explains using user-assigned managed identity for Azure Files SMB mounts in ACI, referencing OAuth token, Kerberos ticket, and RBAC-based access. This is product-specific security and identity configuration, likely including role names and identity setup details. |
| [Big Containers](https://learn.microsoft.com/en-us/azure/container-instances/big-containers) | limits-quotas | 0.85 | Describes Big Containers capabilities with explicit numeric maximums (e.g., up to 31 vCPU and 240 GB/180 GB); these are product-specific limits. |
| [Deploy using a managed identity](https://learn.microsoft.com/en-us/azure/container-instances/using-azure-container-registry-mi) | security | 0.85 | Details configuring managed identities for ACI to access ACR, including behavior with private endpoints; contains product-specific identity and access configuration patterns. |
| [REST and gateway API reference](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-api-reference) | integrations | 0.85 | API reference for AI agents group, sandbox management, and gateway gRPC APIs, including specific API version (2026-08-01-preview), endpoints, request/response schemas, and parameters. This is product-specific integration knowledge with concrete API details. |
| [Access Azure resources with an agent identity](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-tutorial-agent-identity) | security | 0.80 | Tutorial covers assigning Microsoft Entra Agent ID to individual sandboxes, using managed identities, and accessing Azure resources without secrets. Contains product-specific identity configuration behavior (metadata endpoint access differences) that qualifies as expert security knowledge. |
| [Configure permissions](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-configure-permissions) | security | 0.80 | Contains specific RBAC role and permission requirements for standby pools, including scopes and scenarios where extra permissions are needed. |
| [Deploy using a service principal](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-using-azure-container-registry) | security | 0.80 | Shows how to configure ACI to pull from ACR using a Microsoft Entra service principal and Key Vault; includes product-specific security configuration (service principal usage, roles/permissions) beyond generic concepts. |
| [Run workloads in an enclave](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-tutorial-enclave) | configuration | 0.80 | Details enclave behavior: separate Hyper-V micro VM, vsock communication (AF_VSOCK, hostCID 2, port 5090), aci.hostbridge.peersandbox.v1.PeerSandboxService, sandboxctl usage, and enclave resource constraints. These are highly specific configuration and runtime details unique to ACI sandboxes. |
| [Azure file share](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-volume-azure-files) | configuration | 0.75 | Provides ACI-specific volume mount configuration (share names, storage account keys, mount paths) and constraints for persisting state. |
| [Control outbound traffic with Agent Grid](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-tutorial-agent-grid) | security | 0.75 | Describes using Azure Agent Grid with serverless sandboxes, SPIFFE workload identities, default-deny outbound traffic, and FQDN policies. These are product-specific security and network control mechanisms with configuration details unique to this service. |
| [Create a standby pool](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-create) | configuration | 0.75 | Guides creation of container group profiles and standby pools, and references configuring role permissions. This implies detailed resource properties, profile schema, and required RBAC roles for the standby pool resource provider—product-specific configuration knowledge. |
| [Monitoring data reference](https://learn.microsoft.com/en-us/azure/container-instances/monitor-azure-container-instances-reference) | configuration | 0.75 | Reference for all ACI monitoring signals (metrics, logs, dimensions), including names and meanings, which are product-specific configuration/usage details. |
| [Use a managed identity](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-managed-identity) | security | 0.72 | Page describes how to enable and use managed identities specifically for Azure Container Instances, including product-specific identity configuration details and authentication patterns to other Azure services, which fall under security-focused configuration and are not purely conceptual. |
| [Best practices and considerations](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-best-practices-and-considerations) | best-practices | 0.70 | Explicitly a best practices article; likely includes ACI-specific recommendations, gotchas, and configuration guidance beyond generic container advice. |
| [Cloned Git repo](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-volume-gitrepo) | configuration | 0.70 | Shows how to configure ACI gitRepo volumes to clone repositories into containers, including Linux-only limitations and config fields. |
| [Configure DNS name reuse](https://learn.microsoft.com/en-us/azure/container-instances/how-to-reuse-dns-names) | security | 0.70 | Focuses on DNS name reuse policy to avoid subdomain takeover; includes ACI-specific configuration and security considerations. |
| [Configure container group egress with NAT gateway](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-nat-gateway) | configuration | 0.70 | Describes configuring container group egress through NAT gateway with static public IP. This requires specific networking and ACI configuration parameters (subnet, NAT gateway association, egress behavior) that are product-specific and go beyond generic concepts. |
| [Configure custom DNS settings for container group](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-custom-dns) | configuration | 0.70 | Shows YAML fields and CLI usage for setting DNS servers and search domains for ACI container groups, including platform-specific behavior. |
| [Configure liveness probes](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-liveness-probe) | configuration | 0.70 | Provides ACI-specific probe configuration fields (HTTP/TCP/exec, intervals, thresholds) in YAML/CLI, mapping Kubernetes-like probes to ACI. |
| [Configure monitoring and alerts](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pools-monitor-pool-events) | configuration | 0.70 | The page describes how to integrate Azure Container Instances standby pools with Azure Log Analytics, including product-specific configuration steps and settings for capturing and analyzing standby pool events. This is concrete, service-specific monitoring configuration rather than a conceptual overview, but it doesn't focus on limits, troubleshooting error codes, or architecture decisions. |
| [Configure readiness probes](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-readiness-probe) | configuration | 0.70 | Details readiness probe configuration options and fields for ACI container groups, including behavior and parameters. |
| [Connect sandboxes to a virtual network](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-tutorial-virtual-network) | configuration | 0.70 | Shows how to connect AI agents groups to delegated subnets, assign private IPs, and reach private resources. Involves specific resource relationships and configuration steps for ACI sandboxes and VNets that are product-specific. |
| [Empty directory](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-volume-emptydir) | configuration | 0.70 | Explains ACI-specific emptyDir volume configuration and Linux-only constraints, including how containers share ephemeral storage. |
| [Enable SSL endpoint in sidecar](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-container-group-ssl) | security | 0.70 | Gives a concrete sidecar TLS pattern, including container group configuration, ports, and Nginx setup to terminate SSL for ACI workloads. |
| [Enable automatic HTTPS with Caddy as reverse proxy](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-container-group-automatic-ssl) | security | 0.70 | Details a product-specific sidecar pattern with Caddy, ACME/Let’s Encrypt integration, and container group configuration for automatic HTTPS. |
| [Encrypt deployment data](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-encrypt-data) | security | 0.70 | Explains ACI data encryption behavior and how to configure customer-managed keys; includes security configuration specific to ACI. |
| [Frequently asked questions](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-faq) | limits-quotas | 0.70 | FAQ for standby pools includes specific constraints such as allowed name length (3–24 characters) and likely other numeric limits or behavioral constraints unique to ACI standby pools, which are not general knowledge. |
| [Get container logs and events](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-get-logs) | troubleshooting | 0.70 | Provides ACI-specific commands (az container logs, az container attach) and portal locations to access logs/events for diagnosing container issues. |
| [Get pool and container details](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-get-details) | configuration | 0.70 | Explains how to get information about standby pools and contained container groups. This likely includes specific API endpoints, response fields, and status values unique to the standby pool feature, which are configuration/inspection details not covered by generic knowledge. |
| [Logging with Azure Monitor logs](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-log-analytics) | configuration | 0.70 | Page describes how to configure Azure Container Instances to send logs to Azure Monitor/Log Analytics, including required workspace ID/key and container group settings. These are product-specific configuration parameters rather than generic concepts. |
| [Overview](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes) | configuration | 0.70 | Describes core concepts, APIs, and capabilities of serverless sandboxes including AI agents groups and micro VMs. Preview feature details and API-centric configuration patterns are product-specific and not broadly known; likely includes specific resource types, properties, and configuration behaviors. |
| [Run a setup container (init)](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-init-container) | configuration | 0.70 | Shows ARM template schema and property names for defining init containers in ACI container groups, which are detailed configuration options specific to the service. |
| [Save and restore a sandbox](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-tutorial-save-restore) | configuration | 0.70 | Tutorial explains how snapshots work for serverless sandboxes, including where state is stored (managed resource group storage account) and how to restore single/multiple sandboxes. These are product-specific configuration behaviors and APIs not generally known from training. |
| [Secret](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-volume-secret) | security | 0.70 | Describes ACI-specific secret volume configuration, Linux-only restriction, and patterns for securely providing sensitive data to containers. |
| [Security considerations](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-image-security) | security | 0.70 | Security considerations article; likely includes ACI-specific recommendations, possibly RBAC roles, secret handling patterns, and image security guidance beyond generic security theory. |
| [Set environment variables (env)](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-environment-variables) | configuration | 0.70 | Shows concrete CLI/PowerShell/portal parameters and YAML schema fields for setting environment variables in ACI, including property names and usage patterns that are product-specific. |
| [Set restart policy for run-once tasks](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-restart-policy) | configuration | 0.70 | Explains ACI restart policy options for run-once tasks with specific configuration values and behavior; this is a product-specific setting that controls container lifecycle and billing. |
| [Understand standby pool health](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-health-state) | troubleshooting | 0.70 | Focuses on understanding health state via the Standby Pool runtime view API, including instance counts, provisioning state, and health status. This is symptom/health-state oriented and likely maps specific status values to operational meaning, fitting troubleshooting/diagnostics patterns. |
| [Use GPU resources (preview)](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-gpu) | configuration | 0.70 | Page describes how to add GPU resources via YAML and ARM templates, which implies specific resource properties (GPU SKUs, counts, parameter names) unique to ACI GPU support. This is product-specific configuration detail rather than generic container guidance. |
| [Use config maps](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-config-map) | configuration | 0.70 | Describes ACI-specific config map properties and update behavior, with concrete configuration fields and patterns distinct from generic environment variable usage. |
| [View an instance's state](https://learn.microsoft.com/en-us/azure/container-instances/container-state) | troubleshooting | 0.70 | The article catalogs all possible provisioning, container, and container group state values for Azure Container Instances, explains what each state indicates, and where they appear in the platform. These state names and their precise meanings are product-specific operational details that LLMs are unlikely to fully know from training. While not organized strictly as symptom→cause→fix, this state mapping is core troubleshooting knowledge for diagnosing why a container is stuck or failing. |
| [About Azure Container Instances Spot containers](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-spot-containers-overview) | decision-making | 0.65 | Spot containers overview with quantified discount (up to 70%) and trade-offs for interruptible workloads; helps decide when to choose Spot vs regular ACI. |
| [Azure Policy built-ins](https://learn.microsoft.com/en-us/azure/container-instances/policy-reference) | security | 0.65 | Lists specific built-in Azure Policy definitions for ACI, including policy names and links to definitions. These are product-specific security/compliance controls and RBAC-related governance artifacts, fitting the security sub-skill. |
| [Deploy with GitHub Actions](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-github-action) | deployment | 0.65 | Details a GitHub Actions workflow for ACI, including action inputs and deployment parameters; product-specific CI/CD deployment configuration. |
| [Execute a command (exec)](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-exec) | configuration | 0.65 | Includes ACI-specific CLI commands, parameters, and patterns for exec into running containers, which are concrete operational details not just conceptual guidance. |
| [Expose static IP with App Gateway](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-application-gateway) | architecture-patterns | 0.65 | Describes a specific architecture pattern combining ACI, VNet, and Application Gateway to provide static public IP, with concrete resource wiring and constraints. |
| [Quickstart: Create your first serverless sandbox](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-ai-sandboxes-quickstart) | integrations | 0.65 | Quickstart focuses on using Azure Resource Manager REST API plus sandbox management and gateway APIs to create and interact with sandboxes. Involves product-specific API endpoints, parameters, and usage patterns that qualify as integration/coding patterns beyond generic REST usage. |
| [Request a container from a standby pool](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-request-container) | configuration | 0.65 | Describes the process and API/CLI steps to request a container group from a standby pool, which likely includes specific request parameters and resource states unique to ACI standby pools, plus required permissions for the resource provider. |
| [Set container startup command (entrypoint)](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-start-command) | configuration | 0.65 | Provides ACI-specific configuration fields and CLI parameters to override the default entrypoint/command, which are concrete config patterns beyond generic Docker knowledge. |
| [Update or delete a standby pool](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-update-delete) | configuration | 0.65 | Covers updating and deleting standby pools, implying specific API operations, fields that can be modified, and constraints. Also references role permissions for the standby pool resource provider, which is product-specific configuration detail. |
| [Update running containers](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-update) | configuration | 0.65 | Describes how ACI handles updates via redeploy, which properties can be changed, and side effects such as container restarts. |
| [Use Azure Firewall for ingress and egress](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-egress-ip-address) | architecture-patterns | 0.65 | Provides a concrete pattern using Azure Firewall and UDRs to control egress IP for ACI, including routing configuration and service-specific constraints. |
| [Utilize predictive pooling (preview)](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-prediction-results) | decision-making | 0.65 | Shows how to interpret prediction metrics from runtime view APIs to adjust pool size, providing quantitative guidance for capacity decisions. |
| [Viewing logs in Azure portal](https://learn.microsoft.com/en-us/azure/container-instances/viewing-logs-in-portal) | configuration | 0.65 | Shows portal-based configuration and workspace linkage for ACI logs, including which blades and options to use for Log Analytics integration. |
| [Virtual networking](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-virtual-network-concepts) | limits-quotas | 0.65 | Describes scenarios and explicitly calls out limitations for deploying container groups into virtual networks; these typically include concrete constraints (such as supported subnets, IP ranges, or feature limits) that qualify as expert numeric/constraint knowledge. |
| [FAQ](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-faq) | limits-quotas | 0.60 | Service FAQ pages for ACI typically include concrete limits (CPU/memory caps, region support, restart behavior, image constraints) and other numeric or tightly scoped behaviors that are not generic conceptual content, aligning best with limits-quotas among the available categories. |
| [Monitor CPU and memory usage](https://learn.microsoft.com/en-us/azure/container-instances/monitor-azure-container-instances) | configuration | 0.60 | Same as index 31: service-specific guidance on enabling and using Azure Monitor metrics and logs for ACI. |
| [Monitor Container Instances](https://learn.microsoft.com/en-us/azure/container-instances/monitor-azure-container-instances) | configuration | 0.60 | Describes how ACI integrates with Azure Monitor, including which metrics/logs are emitted and how to enable them, which is service-specific monitoring configuration. |
| [Stop and start containers](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-stop-start) | configuration | 0.60 | Explains ACI-specific restart policy behavior, commands, and the IP address change caveat when restarting container groups. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Deploy a confidential container group - Resource Manager](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-tutorial-deploy-confidential-containers-cce-arm) | 0.45 | Tutorial for confidential container ARM template; likely focused on a specific example rather than a full configuration matrix of enforcement policy options. |
| [Resource Manager templates](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-samples-rm) | 0.45 | Template samples index; links to examples but itself is a navigation/collection page without detailed config tables or limits. |
| [Attestation in Confidential containers](https://learn.microsoft.com/en-us/azure/container-instances/confidential-containers-attestation-concepts) | 0.40 | Attestation concepts; mostly conceptual explanation of attestation in confidential computing, not ACI-specific configuration or error-code troubleshooting. |
| [Deploy a confidential container group - Portal](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-tutorial-deploy-confidential-container-default-portal) | 0.40 | Portal tutorial for confidential containers; mostly step-by-step UI instructions, not a detailed security configuration reference. |
| [Deploy in a virtual network](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-vnet) | 0.40 | CLI-based how-to for deploying container groups into a virtual network; primarily a procedural tutorial without a structured configuration reference or numeric limits table. |
| [Enclaves for confidential containers (preview)](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-enclaves) | 0.40 | The page explains how to run an enclave pod next to a confidential container group and communicate with it, but the summary suggests a tutorial-style, conceptual description of enclaves and preview caveats. There is no clear indication of configuration parameter tables, numeric limits, error codes, or product-specific diagnostic mappings that would qualify as expert knowledge under the defined sub-skill types. |
| [NGroups Rolling Update](https://learn.microsoft.com/en-us/azure/container-instances/container-instance-ngroups/container-instances-rolling-update) | 0.40 | Rolling update intro for NGroups; likely conceptual or procedural, not a detailed configuration or limits reference. |
| [Overview](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-standby-pool-overview) | 0.40 | Appears to be an overview of standby pools, their purpose, and high-level behavior. The summary does not show numeric limits, detailed configuration tables, or error codes; mainly conceptual description of pre-provisioned container groups. |
| [Deploy a Spot container group - Azure CLI](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-tutorial-deploy-spot-containers-cli) | 0.35 | CLI tutorial for Spot containers; example deployment, not a full limits table or decision matrix. |
| [Deploy a Spot container group - Portal](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-tutorial-deploy-spot-containers-portal) | 0.35 | Portal tutorial for Spot containers; basic deployment steps, not detailed quotas or configuration matrices. |
| [Deploy a container instance - ARM template](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-quickstart-template) | 0.35 | ARM template quickstart; example-focused, not a full configuration matrix or decision/troubleshooting guide. |
| [Deploy a container instance - Bicep](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-quickstart-bicep) | 0.35 | Bicep quickstart; demonstrates a single deployment template, but not a comprehensive configuration reference or limits table. |
| [Deploy a container instance - Terraform](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-quickstart-terraform) | 0.35 | Terraform quickstart; shows how to deploy with Terraform but not detailed product-specific config tables or limits. |
| [Deploy virtual nodes on Azure Container Instances in your Azure Kubernetes Service cluster](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-tutorial-virtual-nodes-helm) | 0.35 | Tutorial deploying AKS virtual nodes; focuses on steps with portal and Helm, not detailed ACI-specific configuration references. |
| [Trigger with Azure Functions](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-tutorial-azure-function-trigger) | 0.35 | Tutorial integrating Azure Functions with ACI; shows how to trigger deployments but not detailed config parameter tables or limits. |
| [About NGroups](https://learn.microsoft.com/en-us/azure/container-instances/container-instance-ngroups/container-instances-about-ngroups) | 0.30 | Introduction to NGroups; high-level feature overview without detailed configuration parameters or numeric thresholds. |
| [Confidential container groups](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-confidential-overview) | 0.30 | The page is an overview of confidential containers on Azure Container Instances, describing scenarios, feature set, and limitations at a high level. The summary does not indicate presence of specific numeric limits, configuration tables, RBAC roles, or detailed error/diagnostic information. It appears to be conceptual background rather than expert, configuration, or troubleshooting content. |
| [Container groups](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-container-groups) | 0.30 | Introduction to container groups; conceptual explanation of what they are and scenarios, not detailed config or limits. |
| [Deploy a container instance - CLI](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-quickstart) | 0.30 | Quickstart using Azure CLI; primarily step-by-step deployment, not a catalog of limits, configs, or troubleshooting mappings. |
| [Deploy a container instance - Portal](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-quickstart-portal) | 0.30 | Portal quickstart; focuses on basic deployment steps, not detailed configuration option references or limits. |
| [Deploy a container instance - PowerShell](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-quickstart-powershell) | 0.30 | PowerShell quickstart; shows basic commands to deploy a container, without extensive config parameter tables or numeric constraints. |
| [Support Policy for ACI](https://learn.microsoft.com/en-us/azure/container-instances/azure-container-instances-support-policy) | 0.30 | Support policy content describes responsibilities and supported/unsupported scenarios but doesn't provide numeric limits, configuration tables, error-code-based troubleshooting, or other detailed technical parameters that match any sub-skill type. |
| [Virtual nodes on Azure Container Instances](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-virtual-nodes) | 0.30 | Summary indicates a conceptual/feature overview of virtual nodes, availability, and background. No mention of numeric limits, specific configuration tables, error codes, or detailed RBAC/parameters that would qualify as expert knowledge. |
| [1 - Create container image](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-tutorial-prepare-app) | 0.25 | Tutorial on preparing a container image; generic containerization steps, not ACI-specific expert configuration or limits. |
| [2 - Create container registry](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-tutorial-prepare-acr) | 0.25 | Tutorial on preparing Azure Container Registry; mostly generic ACR usage, not ACI-specific expert details. |
| [Relationship to orchestrators](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-orchestrator-relationship) | 0.25 | Conceptual relationship between ACI and orchestrators; architectural overview without quantified decision matrices or limits. |
| [About Azure Container Instances](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-overview) | 0.20 | High-level overview of Azure Container Instances capabilities (Linux/Windows, confidential, Spot, groups, orchestration). No specific limits, configs, error codes, or decision matrices. |
| [Deploy a container group - Resource Manager](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-multi-container-group) | 0.20 | Tutorial for deploying a multi-container group using an ARM template. Focuses on example template and CLI usage, not on exhaustive configuration options, limits, decision matrices, or troubleshooting mappings. Lacks the structured, product-specific expert details required for any sub-skill type. |
| [Deploy a container group - YAML](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-multi-container-yaml) | 0.20 | Tutorial-style walkthrough for deploying a multi-container group via YAML. It primarily shows step-by-step commands and an example YAML, without configuration parameter tables, limits, quotas, or product-specific best-practice guidance with quantified impact. Does not meet thresholds for configuration, integrations, or other expert-knowledge categories. |
| [3 - Deploy application](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-tutorial-deploy-app) | 0.10 | Tutorial walkthrough for deploying a container app; focuses on step-by-step usage rather than detailed limits, configs, or product-specific troubleshooting. |
| [Support and troubleshooting](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-support-help) | 0.10 | Support and help options page focused on where to get assistance, not on technical limits, configuration, troubleshooting, or other expert operational details. |
