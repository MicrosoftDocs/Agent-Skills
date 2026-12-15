---
generated_at: '2026-12-15'
category_descriptions:
  best-practices: Guidance on building, debugging, and packaging SGX enclaves with
    Azure tools, and creating enclave-aware containerized workloads on AKS for confidential
    computing.
  security: Attestation, threat models, and hardening for confidential VMs/containers/SGX,
    including guest attestation, vTPM usage, Linux image lockdown, and secure key/secret
    management.
  decision-making: 'Guidance on choosing and planning Azure confidential computing
    solutions: containers, AKS, SGX enclaves, confidential VMs/GPUs, and AMD vs Intel
    options for secure deployment architectures.'
  architecture-patterns: Designing SGX enclave apps on Azure VMs and understanding
    how confidential VM guest attestation works, including trust, measurement, and
    verification flows.
  configuration: Configuring and deploying Azure confidential VMs and AKS (SGX, containers),
    managing CMKs and secure key release, and tuning VM metadata/blob settings for
    security and compliance.
  troubleshooting: Diagnosing and fixing common errors when running confidential workloads
    on AKS nodes or SGX VMs, including deployment, attestation, performance, and configuration
    issues.
  integrations: Patterns and code samples for building and attesting confidential
    workloads (SGX, SEV-SNP, dm-verity/IMA), using Fortanix, and implementing secure
    key release with VMs and containers.
  deployment: Deploying and migrating Azure confidential VMs/VMSS, creating custom
    hardened images, setting up Intel SGX VMs, and deploying Fortanix CCM as a managed
    app.
skill_description: Expert knowledge for Azure Confidential Computing development including
  troubleshooting, best practices, decision making, architecture & design patterns,
  security, configuration, integrations & coding patterns, and deployment. Use when
  using SGX enclaves, confidential VMs/GPUs, AKS confidential containers, attestation
  APIs, or Fortanix CCM, and other Azure Confidential Computing related development
  tasks. Not for Azure Enclave (use azure-enclave), Azure Dedicated HSM (use azure-dedicated-hsm),
  Azure Cloud Hsm (use azure-cloud-hsm), Azure Attestation (use azure-attestation).
use_when: Use when using SGX enclaves, confidential VMs/GPUs, AKS confidential containers,
  attestation APIs, or Fortanix CCM, and other Azure Confidential Computing related
  development tasks.
confusable_not_for: Not for Azure Enclave (use azure-enclave), Azure Dedicated HSM
  (use azure-dedicated-hsm), Azure Cloud Hsm (use azure-cloud-hsm), Azure Attestation
  (use azure-attestation).
---
# Azure Confidential Computing Crawl Report

## Summary

- **Total Pages**: 69
- **Fetched**: 69
- **Fetch Failed**: 0
- **Classified**: 47
- **Unclassified**: 22

### Incremental Update
- **New Pages**: 0
- **Updated Pages**: 5
- **Unchanged**: 64
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-confidential-computing/azure-confidential-computing.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 1 | 1.4% |
| best-practices | 2 | 2.9% |
| configuration | 8 | 11.6% |
| decision-making | 11 | 15.9% |
| deployment | 5 | 7.2% |
| integrations | 5 | 7.2% |
| security | 13 | 18.8% |
| troubleshooting | 2 | 2.9% |
| *(Unclassified)* | 22 | 31.9% |

## Changes

### Updated Pages

- [Confidential enclave nodes FAQ (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-nodes-aks-faq)
  - Updated: 2026-04-30T11:20:00.000Z → 2026-11-26T06:13:00.000Z
- [Application enclave VM FAQ (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/faq-application-enclaves)
  - Updated: 2026-05-25T05:26:00.000Z → 2026-11-26T06:13:00.000Z
- [Azure confidential computing products](https://learn.microsoft.com/en-us/azure/confidential-computing/overview-azure-products)
  - Updated: 2026-10-28T22:31:00.000Z → 2026-12-09T08:00:00.000Z
- [Guest attestation design for confidential VMs](https://learn.microsoft.com/en-us/azure/confidential-computing/guest-attestation-confidential-virtual-machines-design)
  - Updated: 2026-10-04T11:43:00.000Z → 2026-12-03T12:41:00.000Z
- [Attest a Linux workload with dm-verity and IMA](https://learn.microsoft.com/en-us/azure/confidential-computing/how-to-attest-linux-workload)
  - Updated: 2026-10-04T11:43:00.000Z → 2026-12-03T12:41:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Disable virtual machine metadata blob disk](https://learn.microsoft.com/en-us/azure/confidential-computing/disable-confidential-vm-metadata-blob) | configuration | 0.80 | Provides concrete steps and background for opting out of VMMD blob in confidential VMs, including architecture details (3-blob model) and product-specific configuration actions. |
| [Guest attestation for confidential VMs](https://learn.microsoft.com/en-us/azure/confidential-computing/guest-attestation-confidential-vms) | security | 0.80 | Describes how to use guest attestation, including Intel TDX-specific notes and registration requirements; product-specific security configuration. |
| [Harden a Linux image to remove Azure guest agent](https://learn.microsoft.com/en-us/azure/confidential-computing/harden-a-linux-image-to-remove-azure-guest-agent) | security | 0.80 | Details consequences and steps for removing Azure Linux Agent, including lost capabilities; Azure-specific security and hardening configuration. |
| [Key rotation for Azure confidential VMs](https://learn.microsoft.com/en-us/azure/confidential-computing/key-rotation-offline) | configuration | 0.80 | Describes how to configure and rotate customer-managed keys via Disk Encryption Sets and managed HSM/Key Vault; includes Azure-specific configuration steps. |
| [Microsoft Defender for Cloud integration](https://learn.microsoft.com/en-us/azure/confidential-computing/guest-attestation-defender-for-cloud) | security | 0.80 | Product-specific integration of Defender for Cloud with guest attestation, including required feature installation and recommendation flows. |
| [SKR with AMD SEV-SNP based Confidential VMs](https://learn.microsoft.com/en-us/azure/confidential-computing/skr-flow-confidential-vm-sev-snp) | integrations | 0.80 | Describes integration flow between AKV, MAA, and AMD SEV-SNP confidential VMs/AKS, including remote attestation requirements; product-specific integration pattern. |
| [SKR with Confidential containers on Azure Container Instance](https://learn.microsoft.com/en-us/azure/confidential-computing/skr-flow-confidential-containers-azure-container-instance) | integrations | 0.80 | Details SKR flow for confidential containers using Direct Linux Boot and SEV-SNP, contrasting with vTPM-based flows; product-specific integration behavior. |
| [Virtual Trusted Platform Modules (TPMs) in Azure confidential VMs](https://learn.microsoft.com/en-us/azure/confidential-computing/virtual-tpms-in-azure-confidential-vm) | security | 0.80 | Details vTPM behavior in confidential VMs, TPM 2.0 compliance, and protected memory regions; product-specific security mechanism usage. |
| [Virtual machine metadata blob disk](https://learn.microsoft.com/en-us/azure/confidential-computing/virtual-machine-metablob-disk) | configuration | 0.80 | Describes product-specific behavior and changes when using VMMD with confidential VMs, including supported API/CLI/PowerShell versions and feature support; configuration-focused expert details. |
| [Attest a Linux workload with dm-verity and IMA](https://learn.microsoft.com/en-us/azure/confidential-computing/how-to-attest-linux-workload) | security | 0.75 | How-to for attesting Linux workloads using dm-verity, IMA, vTPM, and Azure Attestation will contain concrete, product-specific security configuration steps, measurement patterns, and attestation parameters unique to Azure confidential computing. |
| [Build confidential computing solutions](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-computing-solutions) | decision-making | 0.75 | Provides product-specific guidance on when to use lift-and-shift VMs vs specialized enclave designs, with recommendations for most workloads; focused on selecting approaches across Azure confidential options. |
| [Container solutions overview](https://learn.microsoft.com/en-us/azure/confidential-computing/choose-confidential-containers-offerings) | decision-making | 0.75 | Explicitly a selection guide for confidential container offerings, helping choose between options based on workload and security posture. This is service-comparison and choice guidance, fitting decision-making. |
| [Create a Hardened Virtual Machine Scale Set (VMSS) via Azure CLI](https://learn.microsoft.com/en-us/azure/confidential-computing/vmss-deployment-from-hardened-linux-image) | deployment | 0.75 | Explains VMSS deployment implications when Azure guest agents are removed, including lost functionality; product-specific deployment constraints and patterns. |
| [Deploy confidential computing solutions](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-computing-deployment-models) | decision-making | 0.75 | Compares AMD SEV-SNP, Intel TDX VMs, and confidential containers with trade-offs in security, portability, and operations; helps choose between deployment models. |
| [Fortanix Confidential Computing Manager Node Agent](https://learn.microsoft.com/en-us/azure/confidential-computing/how-to-fortanix-confidential-computing-manager-node-agent) | integrations | 0.75 | Shows how to convert and run container images with Fortanix CCM and Node Agent on Azure confidential computing, including product-specific parameters and integration patterns. |
| [Harden a Linux image to remove sudo users](https://learn.microsoft.com/en-us/azure/confidential-computing/harden-the-linux-image-to-remove-sudo-users) | security | 0.75 | Provides concrete steps to create admin-less images and discusses security impact; product-specific hardening pattern for confidential VMs. |
| [AKS add-on (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-nodes-aks-addon) | configuration | 0.70 | Describes the AKS confcom plugin daemon set, how it is registered and used; likely includes specific configuration options and parameters for managing confidential computing features on SGX VMs. |
| [Application enclave with Intel SGX DCSv2/DCsv3 nodes (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-nodes-aks-overview) | decision-making | 0.70 | Specialized guidance on when to use Intel SGX enclave-based AKS nodes versus AMD SEV-SNP confidential VM node pools, including scenario-specific recommendations for enclave workloads. |
| [Attesting application enclaves (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/attestation) | security | 0.70 | Covers attestation for SGX enclaves, a security-specific process with Azure-specific mechanisms and configuration details for verifying enclave integrity. |
| [Azure confidential VM options](https://learn.microsoft.com/en-us/azure/confidential-computing/virtual-machine-options) | decision-making | 0.70 | Product-specific comparison of AMD SEV-SNP vs Intel TDX confidential VM options; guides selection between TEEs for different workloads. |
| [Confidential containers AKS security policy](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-containers-aks-security-policy) | security | 0.70 | Explains the security policy and self-protection model for AKS Confidential Containers, tied to AMD SEV-SNP and pod isolation. This is product-specific security behavior and policy detail. |
| [Confidential containers with Intel SGX enclaves (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-containers-enclaves) | decision-making | 0.70 | Specialized guidance on when to choose Intel SGX-based confidential containers versus AKS confidential VM node pools or ACI; provides scenario-based recommendations unique to Azure confidential computing. |
| [Confidential enclave nodes FAQ (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-nodes-aks-faq) | troubleshooting | 0.70 | As an AKS + confidential computing FAQ, this page is likely organized around specific questions and answers about Intel SGX-based confidential nodes, including product-specific behaviors, constraints, and resolutions. Such FAQs typically include expert details like supported VM sizes, SGX driver/enclave requirements, and AKS-specific caveats, which map best to troubleshooting (symptom → explanation → resolution) rather than generic concepts. |
| [Create a Confidential VM through ARM template](https://learn.microsoft.com/en-us/azure/confidential-computing/quick-create-confidential-vm-arm) | configuration | 0.70 | ARM template quickstart for confidential VMs will define resource properties and parameters (JSON schema fields, allowed values, and required settings for AMD SEV-SNP or Intel TDX), which are product-specific configuration details. |
| [Create a custom image for a confidential VM](https://learn.microsoft.com/en-us/azure/confidential-computing/how-to-create-custom-image-confidential-vm) | deployment | 0.70 | CLI-based procedure for building custom images for confidential VMs, including requirements like supported Ubuntu images; deployment-specific constraints. |
| [Deploying Intel Software Guard Extensions (SGX) VMs (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/virtual-machine-solutions-sgx) | deployment | 0.70 | Specialized deployment guidance for SGX VMs, including CLI commands to list SGX VM sizes by region and availability, which is deployment-specific and Azure-specific. |
| [Fortanix Confidential Computing Manager](https://learn.microsoft.com/en-us/azure/confidential-computing/how-to-fortanix-confidential-computing-manager) | deployment | 0.70 | Step-by-step deployment of Fortanix Confidential Computing Manager as a managed application in Azure, including Azure- and product-specific deployment requirements and wiring. |
| [Guest attestation design for confidential VMs](https://learn.microsoft.com/en-us/azure/confidential-computing/guest-attestation-confidential-virtual-machines-design) | security | 0.70 | Design-detail article for guest attestation on confidential VMs is security-focused and likely includes product-specific attestation flows, trust models, and configuration details (claims, policies, TPM/TEE interactions) that go beyond generic security concepts. |
| [How to migrate nested confidential VMs from one region to another](https://learn.microsoft.com/en-us/azure/confidential-computing/migrate-nested-confidential-vms) | deployment | 0.70 | Stepwise migration process for nested confidential VMs, including quota checks and image capture; product-specific deployment/migration pattern. |
| [SKR Policy Examples](https://learn.microsoft.com/en-us/azure/confidential-computing/skr-policy-examples) | configuration | 0.70 | Page focuses on SKR policy examples tied to Microsoft Azure Attestation claims and references specific policy grammar; this implies detailed, product-specific configuration of SKR policies rather than just conceptual content. |
| [Secret & key management](https://learn.microsoft.com/en-us/azure/confidential-computing/secret-key-management) | security | 0.70 | Describes how confidential computing-enabled services use hardware root-of-trust keys, attestation, and in-TEE encryption; contains product-specific security patterns beyond generic key management. |
| [Use sample app with guest attestation](https://learn.microsoft.com/en-us/azure/confidential-computing/guest-attestation-example) | integrations | 0.70 | Shows how to integrate workloads with guest attestation APIs using sample code; includes API usage patterns specific to this feature. |
| [Use virtual TPMs in Azure confidential VMs](https://learn.microsoft.com/en-us/azure/confidential-computing/how-to-leverage-virtual-tpms-in-azure-confidential-vms) | security | 0.70 | How-to for using vTPM benefits after establishing trust; includes product-specific secure usage patterns on Linux confidential VMs. |
| [About Azure confidential GPUs](https://learn.microsoft.com/en-us/azure/confidential-computing/gpu-options) | decision-making | 0.65 | Explains the specific AMD/NVIDIA-based confidential GPU SKU and how CPU and GPU TEEs interact, informing when to choose this option. |
| [About Azure confidential VMs](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-vm-overview) | decision-making | 0.65 | Product-specific description of protection levels, key management options, and configuration-dependent behavior; helps decide configurations (for example, Microsoft-managed vs customer-managed keys) for confidential VMs. |
| [App enclaves overview (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/application-development) | best-practices | 0.65 | Covers specialized tools and libraries for enclave-aware development on Intel SGX, including which SDKs/frameworks to use for specific deployment stacks, which is product-specific implementation guidance. |
| [Application enclave VM FAQ (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/faq-application-enclaves) | troubleshooting | 0.65 | This FAQ focuses on running confidential workloads on Intel SGX Azure VMs and is likely to contain expert, product-specific information such as enclave configuration requirements, SGX-related error messages, supported scenarios, and how to resolve common issues. The Q&A format and focus on practical problems align best with the troubleshooting sub-skill, rather than conceptual or marketing content. |
| [Attestation](https://learn.microsoft.com/en-us/azure/confidential-computing/attestation-solutions) | security | 0.65 | Details Microsoft-specific attestation approaches and when to use them; product-specific security/attestation configuration guidance. |
| [Confidential AKS worker nodes](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-node-pool-aks) | decision-making | 0.65 | Provides product-specific guidance on when to use AKS confidential VM node pools with AMD SEV-SNP versus other confidential VM options; includes scenario-based recommendations rather than just conceptual overview. |
| [Confidential containers (preview)](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-containers) | decision-making | 0.65 | Describes when to use confidential containers, how they differ from standard containers, and provides product-specific guidance on scenarios and trade-offs for Azure confidential containers. |
| [Confidential containers with Azure Container Instances](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-containers) | decision-making | 0.65 | Same page as index 1; includes Azure-specific guidance on when to choose confidential containers and how they protect workloads, going beyond generic container concepts. |
| [Create a Confidential VM through Azure CLI](https://learn.microsoft.com/en-us/azure/confidential-computing/quick-create-confidential-vm-azure-cli) | configuration | 0.65 | Quickstart for creating confidential VMs via Azure CLI is likely to include specific CLI commands, parameter names, and required values unique to confidential VMs (such as SKU, security type, and policy-related flags), which fits configuration-focused expert knowledge. |
| [Enclave development overview (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-computing-enclaves) | architecture-patterns | 0.65 | Specialized guidance on how to design and build workloads using SGX enclaves, including what to place inside enclaves and how to structure applications, which is an Azure-specific architecture pattern. |
| [Enclave-aware containers (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/enclave-aware-containers) | best-practices | 0.65 | Advanced enclave-aware development guidance for AKS with Intel SGX enclaves; likely includes product-specific coding and configuration patterns that go beyond generic enclave concepts. |
| [FAQ for confidential VMs](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-vm-faq) | security | 0.65 | FAQ pages for confidential VMs typically include product-specific security and platform behavior details (for example, which SKUs support SEV-SNP/TDX, what protections are enabled, how keys and vTPM are handled, and constraints unique to confidential VMs). These are not generic concepts and represent expert knowledge about how Azure implements confidential computing and its security model, so security is the closest sub-skill fit. |
| [Open-source projects for enclave development (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/enclave-development-oss) | integrations | 0.65 | Describes how to use specific open-source solutions and tools to develop SGX applications on Azure, which is an integration-focused, product-specific coding and tooling pattern. |
| [Confidential containers on AKS](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-containers-on-aks-preview) | configuration | 0.60 | Describes enabling pod-level isolation with Confidential Containers on AKS, which implies AKS- and feature-specific configuration steps and parameters beyond generic Kubernetes knowledge. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Confidential AI](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-ai) | 0.40 | High-level overview of confidential AI and Responsible AI principles; does not indicate specific configuration parameters or detailed decision tables. |
| [Create an Intel SGX VM through the Azure portal (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/quick-create-portal) | 0.40 | Portal quickstart for creating Intel SGX VMs; summary suggests step-by-step creation without detailed limits, configuration matrices, or troubleshooting mappings. |
| [Deploy application enclave nodes on AKS (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-enclave-nodes-aks-get-started) | 0.40 | Quickstart focused on step-by-step CLI deployment; summary does not indicate detailed configuration tables, limits, or specialized troubleshooting content. |
| [Multi-party and cleanroom collaboration](https://learn.microsoft.com/en-us/azure/confidential-computing/multi-party-data) | 0.40 | Overview of multi-party data analytics approaches and ecosystem; likely descriptive without detailed configs, limits, or decision matrices. |
| [Use cases and scenarios](https://learn.microsoft.com/en-us/azure/confidential-computing/use-cases-scenarios) | 0.40 | Describes scenarios and use cases conceptually; no concrete decision matrices, limits, or product-specific configs. |
| [Create a Confidential VM through the Azure portal](https://learn.microsoft.com/en-us/azure/confidential-computing/quick-create-confidential-vm-portal) | 0.30 | Quickstart tutorial for creating a confidential VM via portal; primarily step-by-step instructions without detailed configuration tables or limits. |
| [Create an Intel SGX VM through Azure Marketplace (specialized)](https://learn.microsoft.com/en-us/azure/confidential-computing/quick-create-marketplace) | 0.30 | Quickstart for deploying Intel SGX VMs; focused on basic deployment flow rather than detailed configuration matrices or limits. |
| [Duality Technologies](https://learn.microsoft.com/en-us/azure/confidential-computing/partner-pages/duality-technologies) | 0.30 | Partner solution overview page for Duality Technologies; likely marketing and high-level description rather than detailed technical limits, configuration, or troubleshooting content. |
| [Overview](https://learn.microsoft.com/en-us/azure/confidential-computing/partner-pages/partner-pages-index) | 0.30 | Partner index/marketing-style page listing confidential computing partners and their solutions; primarily overview/marketing content without detailed technical guidance. |
| [SKR with Azure Confidential Computing Concept](https://learn.microsoft.com/en-us/azure/confidential-computing/concept-skr-attestation) | 0.30 | Conceptual overview of Secure Key Release and attestation with Azure Key Vault and Confidential Computing; no clear evidence of detailed configuration parameters, limits, error codes, or policy tables from the provided summary. |
| [About Fortanix](https://learn.microsoft.com/en-us/azure/confidential-computing/partner-pages/fortanix) | 0.20 | Partner solution marketing page for Fortanix; separate how-to articles cover technical details instead. |
| [Acompany](https://learn.microsoft.com/en-us/azure/confidential-computing/partner-pages/acompany) | 0.20 | Partner solution marketing page; description suggests high-level product info without detailed Azure-specific configuration or limits. |
| [Anjuna](https://learn.microsoft.com/en-us/azure/confidential-computing/partner-pages/anjuna) | 0.20 | Partner solution marketing page for Anjuna; likely conceptual and sales-focused rather than detailed technical guidance. |
| [Azure Confidential Clean Room](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-clean-rooms) | 0.20 | Describes what Azure Confidential Clean Rooms are and typical scenarios; summary does not indicate concrete configuration settings, quotas, or troubleshooting details. |
| [Azure confidential computing products](https://learn.microsoft.com/en-us/azure/confidential-computing/overview-azure-products) | 0.20 | Portfolio/overview comparing Azure confidential computing products; likely high-level service descriptions and availability, without detailed limits, configs, error codes, or decision matrices with quantified criteria. |
| [Decentriq](https://learn.microsoft.com/en-us/azure/confidential-computing/partner-pages/decentriq) | 0.20 | Partner solution marketing page for Decentriq; no evidence of detailed Azure configuration or limits. |
| [Edgeless](https://learn.microsoft.com/en-us/azure/confidential-computing/partner-pages/edgeless) | 0.20 | Partner solution marketing page for Edgeless; appears to be high-level solution description. |
| [Opaque](https://learn.microsoft.com/en-us/azure/confidential-computing/partner-pages/opaque) | 0.20 | Partner solution marketing page for Opaque; no indication of specific Azure configuration or limits. |
| [Trusted compute base (TCB)](https://learn.microsoft.com/en-us/azure/confidential-computing/trusted-compute-base) | 0.10 | Conceptual explanation of Trusted Computing Base; no product-specific configuration, limits, or decision matrices. |
| [Trusted execution environment (TEE)](https://learn.microsoft.com/en-us/azure/confidential-computing/trusted-execution-environment) | 0.10 | Explains what a TEE is and how it works conceptually; lacks concrete product-specific parameters or decisions. |
| [What is confidential computing?](https://learn.microsoft.com/en-us/azure/confidential-computing/overview) | 0.10 | High-level conceptual overview of confidential computing and TEEs without product-specific limits, configs, or error details. |
| [BeeKeeperAI](https://learn.microsoft.com/en-us/azure/confidential-computing/partner-pages/beekeeperai) | - | Partner/marketing-style overview of BeeKeeperAI EscrowAI platform using Azure confidential computing; no concrete limits, configuration parameters, error codes, or decision matrices with quantified trade-offs. |
