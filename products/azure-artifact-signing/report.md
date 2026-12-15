---
generated_at: '2026-12-15'
category_descriptions:
  security: Managing signing certificates securely, RBAC roles and resources, identity
    validation lifecycle, and using Artifact Signing to sign Windows code integrity
    policies and control access.
  decision-making: Pricing and SKU selection for Azure Artifact Signing and guidance
    to migrate from DGSSv2, including plan changes and transition steps.
  configuration: Configuring diagnostic settings for Artifact Signing, enabling and
    routing logs to destinations like Log Analytics, Storage, and Event Hubs for monitoring
    and analysis.
  integrations: Configuring Artifact Signing with supported tools and workflows (e.g.,
    CI/CD systems, package managers), including setup steps and patterns for integrating
    signing into build and release pipelines.
skill_description: Expert knowledge for Azure Artifact Signing development including
  decision making, security, configuration, and integrations & coding patterns. Use
  when managing signing certs, RBAC, DGSSv2 migration, diagnostics/logs, or CI/CD
  signing integrations, and other Azure Artifact Signing related development tasks.
use_when: Use when managing signing certs, RBAC, DGSSv2 migration, diagnostics/logs,
  or CI/CD signing integrations, and other Azure Artifact Signing related development
  tasks.
confusable_not_for: Not for Azure Key Vault (use azure-key-vault), Azure Artifacts
  (use azure-artifacts), Azure Information Protection (use azure-information-protection).
---
# Azure Artifact Signing Crawl Report

## Summary

- **Total Pages**: 14
- **Fetched**: 14
- **Fetch Failed**: 0
- **Classified**: 9
- **Unclassified**: 5

### Incremental Update
- **New Pages**: 0
- **Updated Pages**: 2
- **Unchanged**: 12
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-artifact-signing/azure-artifact-signing.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| configuration | 1 | 7.1% |
| decision-making | 2 | 14.3% |
| integrations | 1 | 7.1% |
| security | 5 | 35.7% |
| *(Unclassified)* | 5 | 35.7% |

## Changes

### Updated Pages

- [Artifact Signing certificate management](https://learn.microsoft.com/en-us/azure/artifact-signing/concept-certificate-management)
  - Updated: 2026-10-01T11:42:00.000Z → 2026-11-24T23:14:00.000Z
- [Frequently asked questions about Artifact Signing](https://learn.microsoft.com/en-us/azure/artifact-signing/faq)
  - Updated: 2026-10-27T22:17:00.000Z → 2026-11-20T23:21:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Assign roles in Artifact Signing](https://learn.microsoft.com/en-us/azure/artifact-signing/tutorial-assign-roles) | security | 0.80 | Tutorial explicitly about assigning roles using Azure RBAC for Artifact Signing. It will list specific RBAC role names and scopes tied to Artifact Signing resources, which is product-specific security and access configuration. |
| [Access signed transactions in Artifact Signing](https://learn.microsoft.com/en-us/azure/artifact-signing/how-to-sign-history) | configuration | 0.70 | Explains diagnostic settings and routing to Storage, Event Hubs, and Log Analytics; typically includes resource log categories and configuration options specific to Artifact Signing. |
| [Artifact Signing certificate management](https://learn.microsoft.com/en-us/azure/artifact-signing/concept-certificate-management) | security | 0.70 | The page describes product-specific certificate attributes and lifecycle behavior for Azure Artifact Signing, including short-lived certificates, certificate profile-specific EKU values, timestamp countersignatures, and Microsoft's revocation and threat monitoring actions. These are concrete, service-specific security and certificate management details that go beyond generic X.509 knowledge and qualify as expert knowledge about how this Azure service secures artifacts. |
| [Device Guard Signing Service Migration](https://learn.microsoft.com/en-us/azure/artifact-signing/how-to-device-guard-signing-service-migration) | decision-making | 0.70 | Migration-focused article with concrete requirements (Azure tenant ID, subscription ID, new EKU) and steps; fits migration/upgrade decision and planning guidance. |
| [Renew or delete Artifact Signing identity validation](https://learn.microsoft.com/en-us/azure/artifact-signing/how-to-renew-identity-validation) | security | 0.70 | How-to guidance for renewing and deleting Artifact Signing Identity Validations, likely including product-specific roles (Artifact Signing Identity Verifier) and permission requirements that are not generic knowledge. |
| [Sign a CI policy by using Artifact Signing](https://learn.microsoft.com/en-us/azure/artifact-signing/how-to-sign-ci-policy) | security | 0.70 | The article is a how-to for signing CI (code integrity) policies using Azure Artifact Signing. It contains product-specific security configuration steps and parameters (e.g., how to prepare and submit CI policy files, required signing operations, and service-specific options) that are unique to this service and not just conceptual security guidance, fitting the security sub-skill. |
| [Artifact Signing resources and roles](https://learn.microsoft.com/en-us/azure/artifact-signing/concept-resources-roles) | security | 0.65 | Introduces Artifact Signing-specific resources and roles, including the Identity Verifier role; contains product-specific role semantics and access patterns. |
| [Set up signing integrations to use Artifact Signing](https://learn.microsoft.com/en-us/azure/artifact-signing/how-to-signing-integrations) | integrations | 0.65 | How-to article focused on setting up specific signing integrations. Likely includes integration-specific configuration steps, parameter names, and possibly settings unique to Artifact Signing integrations, which qualify as product-specific integration patterns beyond generic tutorials. |
| [Change the account SKU (pricing tier)](https://learn.microsoft.com/en-us/azure/artifact-signing/how-to-change-sku) | decision-making | 0.60 | Discusses changing between Basic and Premium tiers; SKU selection and change behavior are product-specific decision details, even if pricing is external. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Revoke a certificate profile in Artifact Signing](https://learn.microsoft.com/en-us/azure/artifact-signing/how-to-cert-revocation) | 0.45 | Covers revoking certificate profiles and implications; mainly procedural and conceptual without detailed config tables or error-code-based troubleshooting. |
| [Artifact Signing trust models](https://learn.microsoft.com/en-us/azure/artifact-signing/concept-trust-models) | 0.30 | Conceptual explanation of trust models and scenarios; appears architectural/conceptual without quantified thresholds, matrices, or config tables. |
| [Set up Artifact Signing](https://learn.microsoft.com/en-us/azure/artifact-signing/quickstart) | 0.20 | Quickstart for setting up Artifact Signing focuses on step-by-step creation of resources via portal/CLI; description indicates a basic getting-started guide without detailed limits, configuration parameter tables, security role lists, or troubleshooting error mappings. |
| [What is the Artifact Signing service?](https://learn.microsoft.com/en-us/azure/artifact-signing/overview) | 0.20 | High-level overview of Artifact Signing; describes purpose and benefits but does not include concrete limits, configuration parameters, roles, or other product-specific technical details. |
| [Frequently asked questions about Artifact Signing](https://learn.microsoft.com/en-us/azure/artifact-signing/faq) | - | FAQ content is described only at a high level without indication of specific error codes, limits, configuration parameters, or other detailed technical mappings. It appears to be general Q&A/overview rather than expert, product-specific troubleshooting, configuration, or security guidance. |
