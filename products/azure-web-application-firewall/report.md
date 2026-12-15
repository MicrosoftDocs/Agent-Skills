---
generated_at: '2026-12-15'
category_descriptions:
  security: 'Configuring and tuning Azure WAF/Front Door security: bot/AI rules, DDoS,
    IP/geo rules, rule sets (DRS/CRS), CAPTCHA, governance, and log scrubbing for
    sensitive data protection.'
  configuration: Configuring Azure WAF/Front Door/Application Gateway policies, rules
    (geo, rate limit, bot, JA4, ASN), exclusions, custom responses, logging/metrics,
    and central management via Firewall Manager.
  integrations: 'Using WAF with other Azure services: integrating logs with Sentinel/Log
    Analytics, automating incident response, investigating events, and protecting
    APIM/Azure OpenAI via Front Door WAF.'
  troubleshooting: Diagnosing and fixing Azure Front Door and Application Gateway
    WAF issues, including blocked requests, misconfigured rules/policies, and common
    error scenarios.
  best-practices: Best practices for configuring and tuning Azure WAF (Front Door
    & App Gateway), reducing false positives, using geomatch, and mitigating application-layer
    DDoS attacks.
  limits-quotas: Configuring WAF rate limiting rules on Azure Front Door and setting/requesting
    upload size limits to control traffic volume and payload sizes.
  decision-making: Guidance on planning and migrating from legacy WAF configs to full
    WAF policies, and managing the lifecycle, upgrades, and versions of Azure WAF
    managed rule sets.
  deployment: How to deploy and manage Application Gateway WAF v2 using Bicep, ARM
    templates, Terraform, and upgrade existing WAF configurations to WAF policies.
skill_description: Expert knowledge for Azure Web Application Firewall development
  including troubleshooting, best practices, decision making, limits & quotas, security,
  configuration, integrations & coding patterns, and deployment. Use when configuring
  Front Door/App Gateway WAF rules, rate limits, CAPTCHA, Sentinel logging, or IaC
  deployments, and other Azure Web Application Firewall related development tasks.
  Not for Azure Application Gateway (use azure-application-gateway), Azure Front Door
  (use azure-front-door), Azure Firewall (use azure-firewall), Azure DDoS Protection
  (use azure-ddos-protection).
use_when: Use when configuring Front Door/App Gateway WAF rules, rate limits, CAPTCHA,
  Sentinel logging, or IaC deployments, and other Azure Web Application Firewall related
  development tasks.
confusable_not_for: Not for Azure Application Gateway (use azure-application-gateway),
  Azure Front Door (use azure-front-door), Azure Firewall (use azure-firewall), Azure
  DDoS Protection (use azure-ddos-protection).
---
# Azure Web Application Firewall Crawl Report

## Summary

- **Total Pages**: 88
- **Fetched**: 88
- **Fetch Failed**: 0
- **Classified**: 60
- **Unclassified**: 28

### Incremental Update
- **New Pages**: 2
- **Updated Pages**: 7
- **Unchanged**: 79
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-web-application-firewall/azure-web-application-firewall.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| best-practices | 4 | 4.5% |
| configuration | 22 | 25.0% |
| decision-making | 2 | 2.3% |
| deployment | 3 | 3.4% |
| integrations | 6 | 6.8% |
| limits-quotas | 2 | 2.3% |
| security | 19 | 21.6% |
| troubleshooting | 2 | 2.3% |
| *(Unclassified)* | 28 | 31.8% |

## Changes

### New Pages

- [WAF insights dashboards](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/insights)
- [Upgrade ruleset version](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/upgrade-ruleset-version)

### Updated Pages

- [WAF insights dashboards](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/insights)
  - Updated: 2026-02-22T23:13:00.000Z → 2026-11-22T12:40:00.000Z
- [Exception lists](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/front-door-exceptions)
  - Updated: 2026-11-04T23:11:00.000Z → 2026-11-11T08:00:00.000Z
- [Rate limiting](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-rate-limit)
  - Updated: 2026-10-23T22:10:00.000Z → 2026-11-11T06:19:00.000Z
- [Application DDoS protection](https://learn.microsoft.com/en-us/azure/web-application-firewall/application-ddos-protection)
  - Updated: 2026-10-22T08:00:00.000Z → 2026-11-11T08:00:00.000Z
- [FAQ](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-waf-faq)
  - Updated: 2026-09-24T17:11:00.000Z → 2026-11-29T06:11:00.000Z
- [FAQ](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-faq)
  - Updated: 2026-10-23T22:10:00.000Z → 2026-11-24T18:15:00.000Z
- [Exception lists](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-exceptions)
  - Updated: 2026-07-06T22:04:00.000Z → 2026-11-11T08:00:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Request size limits](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-waf-request-size-limits) | limits-quotas | 0.90 | Describes exact request and file upload size limits, lower/upper boundaries, and controls (including disabling max size enforcement) for Application Gateway WAF, which are precise numeric constraints and behaviors not generally known from training. |
| [Service tag matching](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/service-tag-match-condition) | security | 0.83 | Page explains how to configure WAF custom rules using the ServiceTagMatch operator, including required match variables (SocketAddr or RemoteAddr) and how service tags map to Azure service IP prefixes. These are specific RBAC-like network identity constructs and configuration parameters unique to Azure Front Door WAF, making this expert security configuration knowledge. |
| [Best practices](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/best-practices) | best-practices | 0.80 | Explicitly labeled as best practices for Azure WAF on Application Gateway V2. Such pages typically include product-specific DOs/DON’Ts, configuration recommendations, and gotchas unique to WAF on Application Gateway, matching the best-practices sub-skill. |
| [Exception lists](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-exceptions) | configuration | 0.80 | The page focuses on how to configure WAF exception lists in a WAF policy for Application Gateway, including product-specific settings and patterns for exclusions. This is detailed configuration guidance (specific exception constructs, how they interact with rules, and where to apply them) rather than conceptual overview, so it fits the configuration sub-skill and contains expert, service-specific configuration knowledge. |
| [Exclusion lists](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-waf-configuration) | configuration | 0.80 | Explains how to configure exclusion lists in WAF policies; includes specific fields and behaviors for excluding parts of requests, which are product-specific settings. |
| [Rate limiting](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-rate-limit) | limits-quotas | 0.80 | Rate limiting behavior (counting by socket IP, country/region, AS number, JA4 fingerprint) is product-specific and includes detailed mechanics of how limits are applied, which qualifies as expert knowledge about limits/quotas. |
| [Best practices](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-best-practices) | best-practices | 0.78 | The page is explicitly a best-practices guide for Azure Web Application Firewall on Azure Front Door Premium, containing product-specific DOs and DON'Ts and configuration recommendations unique to this service, which qualify as expert operational guidance beyond generic WAF knowledge. |
| [Custom rules overview](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-custom-rules) | security | 0.78 | Page details Azure Front Door WAF custom rules, including rule types (match vs rate limit), priority semantics, match conditions, and actions. These are concrete, product-specific security configuration patterns (how to structure and apply WAF rules) that an LLM wouldn’t reliably infer without documentation, so it fits the security sub-skill. |
| [Managed rules overview](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-drs) | security | 0.78 | Page lists specific WAF Default Rule Set (DRS) rule groups and individual rules for Azure Front Door, including rule IDs and their security purposes. These are product-specific security configurations and mappings that go beyond generic WAF knowledge and qualify as expert security configuration details. |
| [Policy settings](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-policy-settings) | configuration | 0.78 | Describes specific WAF policy-level settings (scope, state, mode, blocked-response behavior, redirect URIs) and their allowed values/behaviors for Azure Front Door. This is product-specific configuration detail beyond generic WAF concepts. |
| [Tuning](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-tuning) | best-practices | 0.76 | Provides concrete tuning actions, log review guidance, and handling of false positives specific to Azure Front Door WAF and its Microsoft-managed rule set. These are product-specific operational best practices rather than generic WAF advice. |
| [Automated detection and response](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/automated-detection-response-with-sentinel) | integrations | 0.75 | Describes deploying playbooks and detection templates; includes Sentinel rule configurations and automation steps specific to WAF events. |
| [Configure IP restrictions](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-configure-ip-restriction) | security | 0.75 | Describes how to configure IP-based access control rules in Azure Front Door WAF using portal/CLI/PowerShell/ARM, including CIDR-based IP lists and rule behavior. These are product-specific security configuration steps and patterns, not just generic networking concepts. |
| [Configure WAF v2 custom rule - PowerShell](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/configure-waf-custom-rules) | configuration | 0.75 | Shows PowerShell configuration of custom rules including actions, match conditions, and operators; includes concrete example (User-Agent 'evilbot') that illustrates product-specific rule syntax. |
| [Configure exclusion lists](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-exclusion-configure) | configuration | 0.75 | Step-by-step configuration of exclusion lists for an existing endpoint, including specific fields and rule parameters; product-specific configuration guidance. |
| [Create rate limiting rules](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/rate-limiting-configure) | configuration | 0.75 | How-to for configuring rate limit custom rules, including thresholds and actions; product-specific configuration parameters and semantics. |
| [Using Microsoft Sentinel with Web Application Firewall](https://learn.microsoft.com/en-us/azure/web-application-firewall/waf-sentinel) | integrations | 0.75 | Shows how to use Sentinel workbooks and Log Analytics with WAF; includes product-specific integration steps and configuration of data sources. |
| [HTTP DDoS protection](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/http-ddos-ruleset) | security | 0.72 | Page describes Azure Front Door WAF’s HTTP DDoS ruleset behavior and configuration specifics (how it baselines traffic per client IP, bot classification, country/region handling, and automated protection model). These are product-specific security controls and behaviors that go beyond generic WAF/DDoS concepts and qualify as expert security configuration knowledge. |
| [Secure your Azure Web Application Firewall](https://learn.microsoft.com/en-us/azure/web-application-firewall/secure-web-application-firewall) | security | 0.72 | Page focuses on securing Azure Web Application Firewall deployments with concrete, product-specific security recommendations (network security, IAM, data protection, logging, compliance, recovery). This aligns with security sub-skill guidance, and such WAF-specific hardening steps and configurations are more detailed than generic security concepts an LLM would know. |
| [AS number matching](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/asn-match-condition) | configuration | 0.70 | Describes how to configure AS Number (ASN) match conditions in WAF custom rules, including specific match variable names, operators, and usage patterns unique to Azure Front Door Premium; this is detailed configuration guidance rather than just conceptual explanation. |
| [Associate a policy with an existing Application Gateway](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/associate-waf-policy-existing-gateway) | configuration | 0.70 | Describes constraints (same region/subscription) and steps to bind a WAF policy to an existing gateway; product-specific configuration behavior. |
| [Client fingerprint matching](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/client-fingerprint-match-condition) | configuration | 0.70 | Provides product-specific details on using the JA4 client fingerprint as a match variable in WAF custom rules, including required operator settings and how TLS fingerprinting is applied in Azure Front Door; these are concrete configuration parameters and patterns. |
| [Configure WAF policy - PowerShell](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-custom-rules-powershell) | configuration | 0.70 | Describes how to configure WAF policies with custom rules and the Azure-managed Default Rule Set, including tier-specific behavior (Standard vs Premium) and rule-set enablement. This is product-specific configuration guidance rather than a generic tutorial, and likely includes concrete rule parameters and settings unique to Azure Front Door WAF. |
| [Configure bot protection](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-policy-configure-bot-protection) | configuration | 0.70 | Shows how to enable bot protection rules on Premium tier; involves specific rule set names, actions, and configuration parameters unique to this product. |
| [Configure bot protection](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/bot-protection) | configuration | 0.70 | Step-by-step configuration of bot protection rule set via portal; includes specific rule set options and actions, which are product-specific security configuration details. |
| [Configure custom response](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-configure-custom-response-code) | configuration | 0.70 | Explains how to configure custom response status codes and messages for Azure Front Door WAF using portal/PowerShell/CLI, including product-specific response behavior and parameters. |
| [Configure custom response](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/configure-custom-response-code) | configuration | 0.70 | Page describes specific WAF configuration options for custom response codes and bodies (status code values, message behavior) in Azure Application Gateway; this is product-specific configuration rather than generic concepts. |
| [Configure rate limit](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-rate-limit-configure) | configuration | 0.70 | Contains detailed, product-specific configuration steps and parameters for creating and associating WAF rate-limit rules via portal, PowerShell, CLI, and Bicep, including how to set thresholds and grouping options; this is configuration-focused expert knowledge beyond generic rate limiting concepts. |
| [Configure sensitive data masking](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-sensitive-data-protection-configure-frontdoor) | security | 0.70 | Provides detailed configuration steps for log scrubbing on Front Door WAF, including how to define rules to mask sensitive data; this is specific security configuration for the product. |
| [Configure sensitive data masking](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/waf-sensitive-data-protection-configure) | security | 0.70 | Step-by-step configuration of the WAF log scrubbing feature, including how to define rules to mask sensitive fields; this is detailed, product-specific security configuration. |
| [Detect new threats using Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/web-application-firewall/waf-new-threat-detection) | integrations | 0.70 | Focuses on using Sentinel analytics with WAF to detect threats; includes specific queries, rules, or integration patterns unique to this combo. |
| [Exception lists](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/front-door-exceptions) | security | 0.70 | Page describes how to configure WAF exception lists in Azure Front Door, including product-specific policy behavior and exception configuration details that go beyond generic WAF concepts. |
| [Exclusion lists](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-exclusion) | security | 0.70 | Page describes detailed, product-specific WAF exclusion configuration for Azure Front Door (e.g., which request attributes/fields can be excluded, how to tune rules for specific scenarios like Entra ID tokens). This is concrete security configuration guidance with specific setting names and behaviors that go beyond generic WAF concepts. |
| [FAQ](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-faq) | troubleshooting | 0.70 | Azure Front Door WAF FAQ content commonly covers detailed questions about policy scopes, managed rule behavior, rate limiting specifics, and supported features. These answers provide product-specific guidance on diagnosing and resolving configuration and behavior issues (for example, why a request is blocked or how a rule applies), matching the troubleshooting sub-skill with expert, service-specific knowledge. |
| [FAQ](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-waf-faq) | troubleshooting | 0.70 | FAQ pages for WAF on Application Gateway typically include product-specific behaviors, error/symptom explanations, and clarifications (for example, how certain rules trigger, how exclusions work, and what specific messages mean). These are organized as Q&A that map scenarios/symptoms to causes and resolutions, which fits the troubleshooting pattern more than generic overview content. |
| [IPv6 geo-based custom rules (preview)](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/custom-rules-geo-based-ipv6) | security | 0.70 | Page describes product-specific WAF behavior for IPv6 geo-based custom rules, including preview feature registration, dual-stack requirements, and validation behavior. These are concrete, configuration-level security details (how geomatch works with IPv6, prerequisites, and behavior) that go beyond generic concepts and would not be reliably known from training data. |
| [JavaScript challenge](https://learn.microsoft.com/en-us/azure/web-application-firewall/waf-javascript-challenge) | configuration | 0.70 | Explains JS challenge feature, availability by platform/tier, and how it is configured as an action; includes product-specific settings and constraints. |
| [Log Analytics](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/log-analytics) | integrations | 0.70 | Shows how to use Log Analytics with WAF logs, including workspace setup and queries; integration-specific patterns and query usage. |
| [Managed rules overview](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-crs-rulegroups-rules) | security | 0.70 | Lists specific Azure-managed WAF rule sets, rule groups, and individual rules (CRS/DRS) with product-specific identifiers and configuration behavior, which are detailed security configuration references beyond generic WAF knowledge. |
| [Monitoring and logging](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-monitor) | configuration | 0.70 | Details how to integrate WAF logs with Azure Monitor and configure diagnostics; includes specific settings and categories. |
| [Resource logs](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/web-application-firewall-logs) | configuration | 0.70 | Explains how to turn on and route WAF logs, including log categories and destinations; product-specific logging configuration parameters. |
| [Upgrade to WAF policy](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/upgrade-ag-waf-policy) | deployment | 0.70 | Contains product-specific upgrade guidance tied to a deprecation timeline (exact retirement dates, SKU-specific behavior, and required migration path from inline WAF configuration to WAF policy). This is concrete, time-bound operational guidance that an LLM wouldn't reliably infer from training data and is directly related to how and when to change deployment/configuration for production environments. |
| [CAPTCHA challenge](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/captcha-challenge) | security | 0.68 | Page is about Azure Front Door WAF’s CAPTCHA feature, which is a product-specific security control. It likely includes detailed configuration options (policy/rule settings, conditions for triggering CAPTCHA, integration with WAF rules) that go beyond generic CAPTCHA concepts and are unique to this service, fitting the security sub-skill. No evidence of numeric limits, decision matrices, or troubleshooting focus. |
| [Managed ruleset support policy](https://learn.microsoft.com/en-us/azure/web-application-firewall/ruleset-support-policy) | decision-making | 0.68 | Ruleset support policy pages typically include version-specific support timelines, upgrade paths, and extended support details that guide when to move between ruleset versions. This is expert, product-specific decision guidance about choosing and upgrading WAF managed rulesets, not just conceptual info. |
| [Protect Azure OpenAI](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/protect-azure-open-ai) | security | 0.68 | Gives product-specific guidance on using Azure Front Door WAF to protect Azure OpenAI APIs against OWASP, CVEs, and bot attacks. Contains concrete security configuration and usage patterns tailored to this integration scenario. |
| [AI bot ruleset (preview)](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/ai-bot-ruleset) | security | 0.65 | Page explains the AI bot ruleset in Azure Front Door WAF, including how to categorize AI crawlers/agents and configure actions (allow, block, log, challenge), which is product-specific security and access-control configuration. |
| [Geo-filtering](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-geo-filtering) | configuration | 0.65 | Shows how to define custom access rules by country/region; involves specific match variables and allowed values for geo-filtering in WAF policies. |
| [Microsoft Security Copilot](https://learn.microsoft.com/en-us/azure/web-application-firewall/waf-copilot) | integrations | 0.65 | Describes integration between WAF and Security Copilot, including how WAF logs are surfaced and queried; product-specific integration behavior. |
| [Monitoring and logging](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-waf-metrics) | configuration | 0.65 | Covers specific WAF metrics exposed via Azure Monitor and how to configure them; includes metric names and monitoring configuration details. |
| [Protect APIs hosted in APIM](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/protect-api-hosted-apim-by-waf) | integrations | 0.65 | Integration scenario between APIM and Front Door WAF; typically includes configuration steps, headers, and routing patterns specific to this integration. |
| [Sensitive data protection overview](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-sensitive-data-protection-frontdoor) | security | 0.65 | Explains how Front Door WAF log scrubbing protects sensitive data and notes product-specific behavior (e.g., IP retention in internal logs), which is concrete security behavior/configuration knowledge. |
| [Sensitive data protection overview](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/waf-sensitive-data-protection) | security | 0.65 | Describes a security-focused feature (log scrubbing) with product-specific behavior and requirements (content-type and body type matching, how data is masked), which is concrete security configuration guidance. |
| [Use Azure Policy](https://learn.microsoft.com/en-us/azure/web-application-firewall/shared/waf-azure-policy) | security | 0.65 | Describes using Azure Policy definitions and assignments to enforce WAF configurations; includes security/governance settings and compliance behaviors specific to WAF resources. |
| [Use geomatch custom rules to enhance network security](https://learn.microsoft.com/en-us/azure/web-application-firewall/geomatch-custom-rules-examples) | best-practices | 0.65 | Shows practical examples of geomatch custom rules and how to use them to enhance security; contains product-specific recommendations and patterns for rule design. |
| [Configure a geo-filtering WAF policy](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-tutorial-geo-filtering) | configuration | 0.60 | Tutorial uses PowerShell to define a geo-filtering policy (for example, allow only US); includes specific policy and rule configuration parameters. |
| [Configure policies using Firewall Manager](https://learn.microsoft.com/en-us/azure/web-application-firewall/shared/manage-policies) | configuration | 0.60 | Explains associating WAF policies to Application Gateway or Front Door via Firewall Manager; involves product-specific management and configuration flows. |
| [Create Web Application Firewall v2 - ARM template](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/quick-create-template) | deployment | 0.60 | Quickstart ARM template for WAF v2 defines infrastructure and WAF configuration in JSON; contains resource types and properties specific to WAF deployment, which are product-specific deployment knowledge. |
| [Create Web Application Firewall v2 - Bicep](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/quick-create-bicep) | deployment | 0.60 | Bicep-based quickstart for WAF v2 includes resource definitions and parameters specific to deploying WAF on Application Gateway, which are deployment-focused and product-specific. |
| [Upgrade ruleset version](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/upgrade-ruleset-version) | security | 0.60 | Page covers upgrading the Azure-managed Default Rule Set version for Front Door WAF, including handling rule overrides, exclusions, and exceptions—product-specific security configuration and migration guidance. |
| [Upgrade using PowerShell](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/migrate-policy) | decision-making | 0.60 | Scripted upgrade path from legacy WAF config/custom-rules-only policies to full WAF policies; provides migration considerations and when to upgrade for new features. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Custom rules overview](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview) | 0.40 | Overview of WAF v2 custom rules; describes capabilities and actions (block/allow/log) but not detailed rule syntax tables or numeric criteria. |
| [Customize managed rules - Azure CLI](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-customize-waf-rules-cli) | 0.40 | CLI customization guide; tutorial-style instructions without detailed numeric limits, config matrices, or troubleshooting mappings. |
| [Customize managed rules - Azure PowerShell](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-customize-waf-rules-powershell) | 0.40 | PowerShell customization guide; similar to portal version, focused on procedure, not exhaustive configuration parameters or limits. |
| [Customize managed rules - Azure portal](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-customize-waf-rules-portal) | 0.40 | Portal-based customization guide; likely shows how to enable/disable rules but summary suggests tutorial-style content rather than full config reference. |
| [WAF policy overview](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/policy-overview) | 0.40 | Overview of WAF policies (global, per-site, per-URI); conceptual explanation of associations, no detailed config parameters or numeric thresholds. |
| [Application DDoS protection](https://learn.microsoft.com/en-us/azure/web-application-firewall/application-ddos-protection) | 0.30 | Primarily a conceptual overview of using WAF with Front Door or Application Gateway for L7 DDoS protection; does not expose specific configuration parameters, limits, or error codes beyond general concepts. |
| [Bot protection overview](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/bot-protection-overview) | 0.30 | Bot protection overview; explains purpose and high-level behavior, but summary lacks specific configuration parameters or thresholds. |
| [Configure per-site policies](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/per-site-policies) | 0.30 | PowerShell-based guide for per-site WAF policies; focuses on association patterns, not expert-level config tables or numeric constraints. |
| [Create a WAF policy](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/create-waf-policy-ag) | 0.30 | How to create WAF policies and associate them; procedural and conceptual, not a detailed configuration or limits document. |
| [Custom rule examples](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/create-custom-waf-rules) | 0.30 | The page is primarily a how-to/tutorial for creating WAF v2 custom rules with example conditions. It doesn’t emphasize configuration tables, limits, security role matrices, or troubleshooting mappings with error codes; it’s general usage guidance that an LLM can infer from product knowledge. |
| [Geomatch custom rules](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/geomatch-custom-rules) | 0.30 | Article is described as an overview of geomatch custom rules and how to select Geo location as a match type and choose countries/regions. The summary suggests high-level feature explanation without detailed configuration tables, limits, or error mappings, so it does not clearly meet any expert-knowledge sub-skill criteria. |
| [HTTP DDoS protection](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/ddos-ruleset) | 0.30 | The summary indicates a conceptual description of the HTTP DDoS ruleset for Application Gateway WAF, focusing on what it is and why it exists. There is no evidence of specific numeric limits, configuration parameter tables, error codes, or decision matrices. Without concrete values, settings, or troubleshooting mappings, it does not meet the criteria for any expert-knowledge sub-skill type. |
| [Rate limiting](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/rate-limiting-overview) | 0.30 | The provided summary indicates a conceptual overview of WAF rate limiting (what it is, why to use it) without exposing specific numeric thresholds, configuration parameter tables, or detailed limits/quotas. Without evidence of exact rate values, tiers, or configuration settings, it does not meet the expert-knowledge criteria for limits-quotas, configuration, or other sub-skill types. |
| [Upgrade ruleset version](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/upgrade-ruleset-version) | 0.30 | Summary indicates general guidance to run the latest DRS/CRS ruleset and describes protections and benefits, but does not show specific rule IDs, version matrices, or configuration parameters in the provided text. It reads as conceptual/maintenance guidance rather than detailed configuration, limits, or troubleshooting content. |
| [WAF engine](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/waf-engine) | 0.30 | High-level description of the WAF engine and features; no concrete limits, configs, or error mappings. |
| [Create WAF - Azure CLI](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/tutorial-restrict-web-traffic-cli) | 0.20 | Azure CLI tutorial to enable WAF; summary indicates procedural content without expert-level limits, quotas, or config tables. |
| [Create WAF - Azure PowerShell](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/tutorial-restrict-web-traffic-powershell) | 0.20 | PowerShell tutorial to restrict web traffic; focuses on how-to steps, not detailed config matrices, limits, or troubleshooting mappings. |
| [Create WAF - Azure portal](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-web-application-firewall-portal) | 0.20 | Portal tutorial for creating an Application Gateway with WAF; typical step-by-step guidance, not configuration reference or limits. |
| [Create Web Application Firewall v2 - Terraform](https://learn.microsoft.com/en-us/azure/web-application-firewall/quickstart-web-application-firewall-terraform) | 0.20 | Terraform quickstart for WAF v2 on Application Gateway; primarily deployment example, not a comprehensive configuration or limits reference. |
| [WAF insights dashboards](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/insights) | 0.20 | Similar to index 0 but for Azure Front Door. Explains how to access and use WAF Insights, focusing on monitoring and investigation concepts. Does not include specific limits/quotas, error codes, configuration parameter tables, or security role details. Content is high-level and not aligned with the expert, product-specific patterns required for the defined sub-skill types. |
| [WAF insights dashboards](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/insights) | 0.20 | Primarily a conceptual/usage overview of WAF Insights workbook for Application Gateway. Describes tabs and how to open/use the workbook, but no specific limits, error codes, configuration parameter tables, RBAC roles, or product-specific diagnostic mappings. Lacks the detailed, numeric, or configuration-focused expert knowledge required by any sub-skill type. |
| [Web Application Firewall on Application Gateway for Containers](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/waf-application-gateway-for-containers-overview) | 0.20 | High-level overview of WAF on Application Gateway for Containers; no specific limits, configs, rules, or error details. |
| [Web Application Firewall on Azure Front Door](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/afds-overview) | 0.20 | Overview of Azure WAF on Front Door describing concepts like policies, scopes, rules, modes, and actions without detailed configuration tables, numeric limits, or product-specific error/diagnostic mappings. |
| [Web Application Firewall on Azure CDN](https://learn.microsoft.com/en-us/azure/web-application-firewall/cdn/cdn-overview) | 0.15 | Overview of WAF on Azure CDN; mostly conceptual plus a preview deprecation note, without detailed limits or configuration matrices. |
| [Create WAF policy - portal](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-create-portal) | 0.10 | Tutorial for creating a WAF policy via the Azure portal; step-by-step guidance but no indication of detailed configuration parameter tables, limits/quotas, or specialized troubleshooting information. |
| [Support and troubleshooting](https://learn.microsoft.com/en-us/azure/web-application-firewall/support-help) | 0.10 | Page is about where to get help and support for Azure WAF, not technical troubleshooting content. It does not list specific error codes, diagnostic steps, configuration parameters, limits, or other product-specific expert details. |
| [Web Application Firewall on Application Gateway](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/ag-overview) | 0.10 | Overview of WAF on Application Gateway describing purpose and rule set source; lacks concrete configuration tables, numeric limits, or troubleshooting mappings. |
| [What is Azure Web Application Firewall?](https://learn.microsoft.com/en-us/azure/web-application-firewall/overview) | 0.10 | High-level introduction to Azure Web Application Firewall with conceptual description of protections; no specific limits, configuration parameters, error codes, or decision matrices. |
