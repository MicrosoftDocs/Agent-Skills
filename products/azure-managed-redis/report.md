---
generated_at: '2026-12-15'
category_descriptions:
  integrations: 'Client integration patterns for Azure Managed Redis: language SDKs
    (.NET, Go, Node, Python), Entra ID auth, ASP.NET caching, data import/export,
    tools, and semantic routing.'
  architecture-patterns: 'Internal design of Azure Managed Redis: cluster topology,
    sharding, persistence, networking, and how architecture impacts performance, scaling,
    and reliability.'
  best-practices: Best practices for connecting to, scaling, tuning, and operating
    Azure Managed Redis, including client usage, Kubernetes hosting, memory/perf optimization,
    failover, and common FAQs.
  decision-making: Guidance on choosing Azure Managed Redis tiers, clustering, reliability,
    modules, and configuration, plus comparing legacy/Redis Enterprise and planning
    migration and deployment strategies.
  troubleshooting: 'Diagnosing and fixing Azure Managed Redis issues: client and connectivity
    errors, data loss, capacity and performance problems, latency/timeouts, and using
    Redis diagnostic commands.'
  configuration: 'Configuring Azure Managed Redis instances: settings, persistence,
    networking (Private Link), maintenance windows, monitoring, metrics/logs, alerts,
    Grafana, PowerShell, and Azure CLI management.'
  security: 'Securing Azure Managed Redis: ACLs, Entra ID auth, firewall rules, disk
    encryption CMKs, TLS config, security best practices, and Azure Policy compliance.'
  deployment: Deploying and scaling Managed Redis, setting up geo-replication, and
    migrating from Azure Cache for Redis or Redis Enterprise using portal, CLI, ARM,
    and Bicep tools.
skill_description: Expert knowledge for Azure Managed Redis development including
  troubleshooting, best practices, decision making, architecture & design patterns,
  security, configuration, integrations & coding patterns, and deployment. Use when
  using Azure Managed Redis clusters, Entra ID auth, Private Link, geo-replication,
  or migration from legacy Redis, and other Azure Managed Redis related development
  tasks. Not for Azure Cache for Redis (use azure-cache-redis).
use_when: Use when using Azure Managed Redis clusters, Entra ID auth, Private Link,
  geo-replication, or migration from legacy Redis, and other Azure Managed Redis related
  development tasks.
confusable_not_for: Not for Azure Cache for Redis (use azure-cache-redis).
---
# Azure Managed Redis Crawl Report

## Summary

- **Total Pages**: 85
- **Fetched**: 85
- **Fetch Failed**: 0
- **Classified**: 72
- **Unclassified**: 13

### Incremental Update
- **New Pages**: 3
- **Updated Pages**: 10
- **Unchanged**: 72
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-managed-redis/azure-managed-redis.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 1 | 1.2% |
| best-practices | 13 | 15.3% |
| configuration | 12 | 14.1% |
| decision-making | 14 | 16.5% |
| deployment | 8 | 9.4% |
| integrations | 9 | 10.6% |
| security | 7 | 8.2% |
| troubleshooting | 8 | 9.4% |
| *(Unclassified)* | 13 | 15.3% |

## Changes

### New Pages

- [Configure IP firewall rules](https://learn.microsoft.com/en-us/azure/redis/firewall-rules)
- [Azure Managed Redis Agent Kit](https://learn.microsoft.com/en-us/azure/redis/agent-kit)
- [Migration using the migration agent skill](https://learn.microsoft.com/en-us/azure/redis/migrate/migrate-basic-standard-premium-with-agent-skill)

### Updated Pages

- [Custom data access permissions](https://learn.microsoft.com/en-us/azure/redis/configure-access-permissions)
  - Updated: 2026-08-18T17:12:00.000Z → 2026-12-03T12:04:00.000Z
- [Upgrade to a new version](https://learn.microsoft.com/en-us/azure/redis/how-to-upgrade)
  - Updated: 2026-08-18T17:12:00.000Z → 2026-11-17T19:52:00.000Z
- [Set up active geo-replication](https://learn.microsoft.com/en-us/azure/redis/how-to-active-geo-replication)
  - Updated: 2026-08-18T17:12:00.000Z → 2026-11-09T08:00:00.000Z
- [Explore migration options](https://learn.microsoft.com/en-us/azure/redis/migrate/migrate-basic-standard-premium-options)
  - Updated: 2026-08-18T17:12:00.000Z → 2026-11-18T19:08:00.000Z
- [Migration using tooling](https://learn.microsoft.com/en-us/azure/redis/migrate/migrate-basic-standard-premium-with-tooling)
  - Updated: 2026-08-18T17:12:00.000Z → 2026-11-18T19:08:00.000Z
- [What's new](https://learn.microsoft.com/en-us/azure/redis/whats-new)
  - Updated: 2026-08-18T17:12:00.000Z → 2026-11-18T19:08:00.000Z
- [.NET app](https://learn.microsoft.com/en-us/azure/redis/dotnet)
  - Updated: 2026-08-18T17:12:00.000Z → 2026-12-03T12:04:00.000Z
- [About Azure Managed Redis](https://learn.microsoft.com/en-us/azure/redis/overview)
  - Updated: 2026-08-18T17:12:00.000Z → 2026-11-17T19:52:00.000Z
- [Redis modules](https://learn.microsoft.com/en-us/azure/redis/redis-modules)
  - Updated: 2026-08-18T17:12:00.000Z → 2026-11-17T19:52:00.000Z
- [Enable Redis keyspace notifications](https://learn.microsoft.com/en-us/azure/redis/enable-redis-keyspace-notifications)
  - Updated: 2026-08-18T17:12:00.000Z → 2026-11-09T08:00:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Monitoring data reference](https://learn.microsoft.com/en-us/azure/redis/monitor-cache-reference) | configuration | 0.90 | Monitoring reference articles list specific metrics, dimensions, and diagnostic settings for Azure Managed Redis, which are detailed configuration parameters not generally known. |
| [Troubleshoot client](https://learn.microsoft.com/en-us/azure/redis/troubleshoot-client) | troubleshooting | 0.90 | This article focuses on client conditions (memory pressure, traffic bursts, CPU, bandwidth, large requests) with symptom→cause→solution mappings and product-specific guidance, clearly troubleshooting content. |
| [Troubleshoot connectivity issues](https://learn.microsoft.com/en-us/azure/redis/troubleshoot-connectivity) | troubleshooting | 0.90 | Connectivity troubleshooting articles are organized by symptom and include specific error messages, diagnostic steps, and Azure-specific causes/solutions, matching the troubleshooting criteria. |
| [Troubleshoot data loss](https://learn.microsoft.com/en-us/azure/redis/troubleshoot-data-loss) | troubleshooting | 0.90 | Data loss troubleshooting is organized by symptoms (partial loss, expiration, complete loss) and provides causes and resolutions specific to Azure Managed Redis, clearly expert troubleshooting guidance. |
| [Choose a tier and plan capacity](https://learn.microsoft.com/en-us/azure/redis/plan-tiers-and-capacity) | decision-making | 0.86 | The article focuses on choosing between Azure Managed Redis tiers and planning capacity, connections, memory, and scaling headroom. This is tier/SKU selection guidance with trade-offs (memory vs compute, scaling limits, reserved memory, growth planning). While the summary doesn’t show exact numbers, this type of page typically includes comparison tables and quantified criteria for different tiers and capacities, which are expert, product-specific decision-making details. |
| [Troubleshoot latency and timeouts](https://learn.microsoft.com/en-us/azure/redis/troubleshoot-timeouts) | troubleshooting | 0.86 | Page is organized around latency/timeout symptoms and walks through causes (for example, client vs server timeouts, patching windows, connection multiplexer behavior) and concrete mitigations, including specific Redis commands and Azure metrics to inspect. This is product-specific troubleshooting guidance with symptom → cause → resolution flows. |
| [Configure in Azure portal](https://learn.microsoft.com/en-us/azure/redis/configure) | configuration | 0.85 | A configuration reference article for Redis will enumerate specific configuration parameters, defaults, and allowed values for Azure Managed Redis, which are detailed product-specific settings not generally known. |
| [Explore migration options](https://learn.microsoft.com/en-us/azure/redis/migrate/migrate-redis-enterprise-options) | decision-making | 0.85 | Describes multiple migration paths and recommends one, with trade-offs and criteria for choosing, clearly decision-making content. |
| [Understand differences](https://learn.microsoft.com/en-us/azure/redis/migrate/migrate-basic-standard-premium-understand) | decision-making | 0.85 | Understanding differences between Azure Cache for Redis tiers and Managed Redis is explicitly decision guidance, likely including comparison tables and criteria for migration planning. |
| [Understand differences](https://learn.microsoft.com/en-us/azure/redis/migrate/migrate-redis-enterprise-understand) | decision-making | 0.85 | This article explains key differences and minimal changes required, providing comparison and guidance for migration decisions, matching decision-making criteria. |
| [Troubleshoot Redis server](https://learn.microsoft.com/en-us/azure/redis/troubleshoot-server) | troubleshooting | 0.84 | Content focuses on diagnosing server-side issues like memory pressure, high CPU, long-running commands, and bandwidth limits, using Redis commands and Azure monitoring. It maps specific symptoms to likely causes and prescribes targeted fixes, which matches the troubleshooting pattern with expert, product-specific diagnostic steps. |
| [Best practices for the Flash Optimized tier](https://learn.microsoft.com/en-us/azure/redis/best-practices-flash-optimized) | best-practices | 0.80 | Explicitly described as best practices; likely includes SKU sizes, configuration recommendations, and common issues for this tier. |
| [Choose a clustering policy](https://learn.microsoft.com/en-us/azure/redis/choose-clustering-policy) | decision-making | 0.80 | The article compares OSS, Enterprise, and Non-clustered clustering policies and explains how to choose the right one before provisioning. This is product-specific option selection guidance with trade-offs between clustering policies, matching the decision-making sub-skill. |
| [Client libraries best practices](https://learn.microsoft.com/en-us/azure/redis/best-practices-client-libraries) | best-practices | 0.80 | Client library best-practices article covers clustering policies, connection handling, and common issues specific to this service. |
| [Configure disk encryption](https://learn.microsoft.com/en-us/azure/redis/how-to-encryption) | security | 0.80 | Disk encryption article covers CMK/Key Vault integration, key rotation, and tier-specific encryption behavior. |
| [Connection resilience best practices](https://learn.microsoft.com/en-us/azure/redis/best-practices-connection) | best-practices | 0.80 | Connection resilience best-practices will contain concrete retry strategies, timeouts, and client configuration patterns. |
| [Custom data access permissions](https://learn.microsoft.com/en-us/azure/redis/configure-access-permissions) | security | 0.80 | Describes product-specific ACL configuration using custom access strings on access policy assignments, including preview API version details and how permissions are applied per user/service principal. This is concrete, service-specific security configuration rather than generic concepts. |
| [Microsoft Entra ID for authentication](https://learn.microsoft.com/en-us/azure/redis/entra-for-authentication) | security | 0.80 | Article covers Entra-based auth, managed identities, and token usage with specific configuration parameters and roles. |
| [Overview](https://learn.microsoft.com/en-us/azure/redis/migrate/migrate-basic-standard-premium-overview) | decision-making | 0.80 | Migration overview guides include phase-based planning, trade-offs, and recommendations for when/how to move between tiers, helping users make migration decisions with product-specific criteria. |
| [Overview](https://learn.microsoft.com/en-us/azure/redis/migrate/migrate-redis-enterprise-overview) | decision-making | 0.80 | Migration guide from Enterprise to Managed Redis includes phases and planning considerations, helping users decide how to migrate with product-specific context. |
| [Persist your cache with Redis data persistence](https://learn.microsoft.com/en-us/azure/redis/how-to-persistence) | configuration | 0.80 | Persistence configuration for Azure Managed Redis will detail specific persistence modes, settings, and constraints (RDB/AOF options, intervals, durability trade-offs) that are product-specific configuration knowledge. |
| [Plan Redis modules](https://learn.microsoft.com/en-us/azure/redis/plan-redis-modules) | decision-making | 0.80 | This page helps plan Redis module selection and explains how modules constrain tier choice, clustering policy, active geo-replication design, and client library choice. That’s product-specific guidance for choosing between options with clear implications for architecture and deployment. It provides decision criteria tied to specific capabilities and restrictions (tier support, clustering requirements, geo-replication limitations), which fits the decision-making sub-skill type. |
| [Use ASP.NET core output cache](https://learn.microsoft.com/en-us/azure/redis/aspnet-core-output-cache-provider) | integrations | 0.80 | This article explains configuration of Redis output caching middleware, including specific ASP.NET Core options and Azure Cache for Redis settings, which are concrete integration and coding patterns. |
| [Advanced troubleshooting with Redis commands](https://learn.microsoft.com/en-us/azure/redis/common-redis-commands) | troubleshooting | 0.78 | The page focuses on using Redis commands like SLOWLOG, INFO, MONITOR, and command statistics specifically in the context of Azure Managed Redis to diagnose performance and behavior issues. It describes how these commands behave on the managed service and how to interpret them for troubleshooting, which is product-specific symptom→diagnosis guidance rather than generic Redis theory. |
| [Plan reliability and durability](https://learn.microsoft.com/en-us/azure/redis/plan-reliability-and-durability) | decision-making | 0.78 | The article compares multiple Azure Managed Redis reliability features (high availability, AZ distribution, persistence, geo-replication, app-level backup) and explains how to combine them for production workloads. It provides product-specific guidance on when to use each capability and how they complement each other, which is decision-making content rather than generic concepts. While the summary doesn’t expose exact numbers, the page’s purpose is clearly to guide selection and combination of options for different failure scopes, fitting the decision-making sub-skill. |
| [Plan your configuration](https://learn.microsoft.com/en-us/azure/redis/plan-configuration) | decision-making | 0.78 | The article is described as a decision map that sequences configuration questions (tier, reservations, clustering, modules, reliability, security) before provisioning. It provides product-specific guidance on which options to choose and when, helping users make configuration decisions rather than just explaining concepts. |
| [Secure your Azure Managed Redis deployment](https://learn.microsoft.com/en-us/azure/redis/secure-azure-managed-redis) | security | 0.78 | The page focuses on concrete security recommendations for Azure Managed Redis (for example, specific RBAC/identity patterns, network and access configurations, and product-specific secure-by-default guidance). These are actionable, service-specific security configurations rather than generic concepts, fitting the 'security' sub-skill. It goes beyond high-level theory and provides detailed, product-focused security practices that an LLM is unlikely to infer purely from training. |
| [Troubleshoot insufficient capacity provisioning failures](https://learn.microsoft.com/en-us/azure/redis/troubleshoot-insufficient-capacity) | troubleshooting | 0.78 | The page focuses on diagnosing and resolving a specific provisioning failure scenario (insufficient regional capacity) for Azure Managed Redis. It describes how to identify the error, choose alternative SKUs or regions, safely retry, and gather details for support—organized around symptom → actions/solutions. These are product-specific troubleshooting steps that go beyond generic knowledge. |
| [Configure IP firewall rules](https://learn.microsoft.com/en-us/azure/redis/firewall-rules) | security | 0.75 | Covers configuring firewall rules on the redisEnterprise cluster resource with specific rule elements (name, source address prefix, IPv4/CIDR/service tags) and scope (public endpoint only). These are product-specific security configuration details beyond generic networking concepts. |
| [List of Redis metrics](https://learn.microsoft.com/en-us/azure/redis/monitor-cache-reference) | configuration | 0.75 | Monitoring data reference is a detailed catalog of metrics and logs, including names, units, and semantics unique to this product. |
| [Memory management best practice](https://learn.microsoft.com/en-us/azure/redis/best-practices-memory-management) | best-practices | 0.75 | Memory management best-practices will include product-specific behaviors, configuration options, and edge cases. |
| [Migration using the migration agent skill](https://learn.microsoft.com/en-us/azure/redis/migrate/migrate-basic-standard-premium-with-agent-skill) | decision-making | 0.75 | The migration agent skill helps assess the source cache, choose an Azure Managed Redis SKU, decide whether to copy data, and approve migration. This is explicit decision-making guidance with SKU selection and migration planning tailored to the product. |
| [Performance testing best practice](https://learn.microsoft.com/en-us/azure/redis/best-practices-performance) | best-practices | 0.75 | Performance testing article includes detailed tool usage, parameters, and patterns tailored to Azure Managed Redis. |
| [Self-service migration](https://learn.microsoft.com/en-us/azure/redis/migrate/migrate-redis-enterprise-self-service) | deployment | 0.75 | Provides step-by-step execution instructions and timing guidance for migration, which is a deployment/migration pattern specific to Azure Managed Redis. |
| [Server load management best practice](https://learn.microsoft.com/en-us/azure/redis/best-practices-server-load) | best-practices | 0.75 | Server load best-practices include specific metrics, thresholds, and monitoring patterns unique to this service. |
| [Using TLS with a managed cache](https://learn.microsoft.com/en-us/azure/redis/tls-configuration) | security | 0.75 | TLS configuration article specifies supported protocol versions and likely includes cipher suites and connection requirements. |
| [Migration using tooling](https://learn.microsoft.com/en-us/azure/redis/migrate/migrate-redis-enterprise-with-tooling) | deployment | 0.72 | Page describes a specific, product-defined migration path from Azure Cache for Redis Enterprise to Azure Managed Redis using built-in tooling, including how hostnames, access keys, and client reconnections behave post-migration. This is a concrete, product-specific deployment/migration procedure rather than a generic tutorial, and contains details about how the platform rewires the existing instance to the new Managed Redis resource. |
| [ASP.NET app](https://learn.microsoft.com/en-us/azure/redis/aspnet) | integrations | 0.70 | Contains concrete code patterns and auth configuration for ASP.NET Core with Azure Managed Redis and DefaultAzureCredential. |
| [Azure Redis FAQ](https://learn.microsoft.com/en-us/azure/redis/faq) | best-practices | 0.70 | FAQ on patterns and best practices for Azure Managed Redis and Azure Cache for Redis will include product-specific recommendations, usage patterns, and edge cases, qualifying as expert best-practices content. |
| [Connect to cache using Private Link](https://learn.microsoft.com/en-us/azure/redis/private-link) | configuration | 0.70 | Private Link articles typically include Azure-specific configuration steps, required settings, and constraints (subnet, DNS, endpoint properties) that are product-specific and not generally known. This goes beyond a conceptual overview into concrete configuration for private endpoints. |
| [Create Redis cache - ARM template](https://learn.microsoft.com/en-us/azure/redis/redis-cache-arm-provision) | deployment | 0.70 | ARM template article contains resource definitions, property names, and constraints unique to this service. |
| [Create Redis cache - Bicep](https://learn.microsoft.com/en-us/azure/redis/redis-cache-bicep-provision) | deployment | 0.70 | Bicep deployment article will include resource types, properties, and parameter schemas specific to Azure Managed Redis. |
| [Dashboards with Grafana](https://learn.microsoft.com/en-us/azure/redis/grafana-dashboards) | configuration | 0.70 | Grafana dashboards article includes specific panels, metrics, and configuration steps tied to Azure Managed Redis and Azure Monitor. |
| [Development best practice](https://learn.microsoft.com/en-us/azure/redis/best-practices-development) | best-practices | 0.70 | Explicit best-practices article for development; likely includes concrete recommendations and patterns unique to Azure Managed Redis. |
| [Enable Redis keyspace notifications](https://learn.microsoft.com/en-us/azure/redis/enable-redis-keyspace-notifications) | configuration | 0.70 | Page focuses on enabling Redis keyspace notifications in Azure Managed Redis, which typically involves specific configuration commands/parameters (like notify-keyspace-events values) and stepwise setup unique to this product’s environment. |
| [Explore migration options](https://learn.microsoft.com/en-us/azure/redis/migrate/migrate-basic-standard-premium-options) | decision-making | 0.70 | Described as an article that explores available migration options between specific tiers and Azure Managed Redis, likely including guidance on which option to choose for different environments. This is product-specific migration and option selection guidance. |
| [Failover and patching](https://learn.microsoft.com/en-us/azure/redis/failover) | best-practices | 0.70 | Failover and patching behavior for Azure Managed Redis is service-specific, including how updates are applied, what clients should expect, and recommended patterns to build resilience—these are concrete product-specific best practices. |
| [Go app](https://learn.microsoft.com/en-us/azure/redis/go-get-started) | integrations | 0.70 | Go quickstart likely contains product-specific connection strings, options, and Entra ID auth configuration. |
| [Kubernetes-hosted client applications best practices](https://learn.microsoft.com/en-us/azure/redis/best-practices-kubernetes) | best-practices | 0.70 | Kubernetes hosting best-practices will contain deployment patterns, configuration, and connectivity guidance specific to Azure Managed Redis. |
| [Manage data with client tools](https://learn.microsoft.com/en-us/azure/redis/how-to-redis-access-data) | integrations | 0.70 | Client tool usage articles for Azure Managed Redis usually include connection strings, authentication options, and tool-specific commands tailored to the service, which are concrete integration patterns. |
| [Migrate to Azure Managed Redis from other caches](https://learn.microsoft.com/en-us/azure/redis/migrate/migration-guide) | decision-making | 0.70 | This guide outlines multiple approaches to migrate from other environments to Azure Managed Redis, providing comparative guidance and criteria for choosing an approach. |
| [Migration using tooling](https://learn.microsoft.com/en-us/azure/redis/migrate/migrate-basic-standard-premium-with-tooling) | deployment | 0.70 | Details automated endpoint migration, DNS hostname switching, and validation steps for moving to Azure Managed Redis. These are product-specific deployment/migration mechanics and constraints rather than generic tutorials. |
| [Monitor Cache for Redis](https://learn.microsoft.com/en-us/azure/redis/monitor-cache) | configuration | 0.70 | Monitoring article will list specific metrics, log categories, and Azure Monitor configuration options for this service. |
| [Monitor using diagnostic settings](https://learn.microsoft.com/en-us/azure/redis/monitor-diagnostic-settings) | configuration | 0.70 | Diagnostic settings article includes resource log categories, destinations, and configuration parameters specific to Azure Managed Redis. |
| [Node.js app](https://learn.microsoft.com/en-us/azure/redis/nodejs-get-started) | integrations | 0.70 | Shows TypeScript client setup and Entra ID auth specifics for Azure Managed Redis. |
| [Python app](https://learn.microsoft.com/en-us/azure/redis/python-get-started) | integrations | 0.70 | Python quickstart will include client library usage and Entra ID connection parameters specific to this service. |
| [Scaling best practices](https://learn.microsoft.com/en-us/azure/redis/best-practices-scale) | best-practices | 0.70 | The article focuses on when and why to scale Azure Managed Redis, which is explicitly framed as best practices for this specific service. Such guidance typically includes product-specific recommendations (for example, when to scale up vs. out, how to avoid data loss or downtime, and workload-specific guidance) that go beyond generic scaling theory, fitting the best-practices category. |
| [Scheduled maintenance](https://learn.microsoft.com/en-us/azure/redis/scheduled-maintenance) | configuration | 0.70 | Scheduling maintenance windows involves specific configuration options (time ranges, recurrence, constraints) for Azure Managed Redis patching behavior, which are product-specific settings beyond generic concepts. |
| [Security controls by Azure Policy](https://learn.microsoft.com/en-us/azure/redis/security-controls-policy) | security | 0.70 | Regulatory compliance controls in Azure Policy list specific built-in policy definitions, control IDs, and mappings for Azure Cache for Redis. These are product-specific security/compliance settings that qualify as expert knowledge. |
| [Self-service migration](https://learn.microsoft.com/en-us/azure/redis/migrate/migrate-basic-standard-premium-self-service) | deployment | 0.70 | Step-by-step migration execution with timing guidance (off-business hours, connectivity blips) is a deployment-oriented pattern specific to this service’s maintenance behavior. |
| [Troubleshooting FAQs](https://learn.microsoft.com/en-us/azure/redis/monitor-troubleshoot-faq) | troubleshooting | 0.70 | Monitoring/troubleshooting FAQs typically list specific error codes, metrics, and diagnostic approaches for Azure Managed Redis, providing product-specific troubleshooting knowledge. |
| [Using Azure Functions to create a write-behind cache](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache) | integrations | 0.70 | Describes using Azure Functions triggers/bindings with Azure Managed Redis/Azure Cache for Redis; such docs include binding configuration parameters and connection settings unique to this integration. |
| [Azure Managed Redis architecture](https://learn.microsoft.com/en-us/azure/redis/architecture) | architecture-patterns | 0.65 | Architecture article contains product-specific design details and patterns not generally known from generic Redis knowledge. |
| [Change the size and tier of a cache](https://learn.microsoft.com/en-us/azure/redis/how-to-scale) | deployment | 0.65 | The page describes how to scale Azure Managed Redis across SKUs and tiers using Azure portal, PowerShell, and CLI. Such scaling docs typically include product-specific constraints (for example, which SKUs can scale in-place, restrictions on scaling directions, and timing/behavior during scaling) that are not generic knowledge. This aligns with deployment patterns and constraints for production scaling rather than just a conceptual overview. |
| [Create and manage with Azure CLI](https://learn.microsoft.com/en-us/azure/redis/scripts/create-manage-cache) | configuration | 0.65 | CLI script article will contain az redis commands, flags, and parameter details that are product-specific. |
| [Create and manage with Azure PowerShell](https://learn.microsoft.com/en-us/azure/redis/how-to-manage-redis-cache-powershell) | configuration | 0.65 | PowerShell management article likely includes specific cmdlets, parameter names, and options unique to Azure Managed Redis. |
| [Import/Export data](https://learn.microsoft.com/en-us/azure/redis/how-to-import-export-data) | integrations | 0.65 | Import/export guidance for Azure Managed Redis typically includes exact blob storage requirements, RDB snapshot handling, and configuration parameters for migration operations, which are concrete integration patterns with Azure Storage. |
| [Semantic routing](https://learn.microsoft.com/en-us/azure/redis/tutorial-semantic-router) | integrations | 0.65 | Tutorial likely includes specific RedisVL usage, vector search configuration, and integration patterns unique to this stack. |
| [Set up active geo-replication](https://learn.microsoft.com/en-us/azure/redis/how-to-active-geo-replication) | deployment | 0.65 | Describes active geo-replication grouping up to five instances into a single cache across regions and notes Azure absorbing bandwidth charges. The instance count limit and region-spanning behavior are product-specific deployment/replication constraints. |
| [Development FAQs](https://learn.microsoft.com/en-us/azure/redis/development-faq) | best-practices | 0.60 | Development FAQ likely includes product-specific coding patterns, constraints, and gotchas beyond generic Redis usage. |
| [Management FAQs](https://learn.microsoft.com/en-us/azure/redis/management-faq) | best-practices | 0.60 | Management FAQs typically contain product-specific recommendations, gotchas, and operational guidance (for scaling, patching, backups) that go beyond generic theory and qualify as best practices. |
| [Planning FAQs](https://learn.microsoft.com/en-us/azure/redis/planning-faq) | decision-making | 0.60 | Planning FAQ likely covers SKU selection, capacity planning, and scenario-based guidance specific to this service. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Azure Managed Redis Agent Kit](https://learn.microsoft.com/en-us/azure/redis/agent-kit) | 0.40 | Agent Kit page is primarily about installing an AI assistant skill set and referencing its repository; the summary doesn’t show concrete product configuration tables, limits, or troubleshooting details. |
| [Connect an AKS application to a cache](https://learn.microsoft.com/en-us/azure/redis/tutorial-aks-get-started) | 0.40 | AKS tutorial is primarily a step-by-step getting-started guide; it likely shows basic connection patterns without extensive product-specific configuration tables or constraints beyond what an LLM already knows. |
| [Redis modules](https://learn.microsoft.com/en-us/azure/redis/redis-modules) | 0.40 | Explains using Redis modules with Azure Managed Redis and mentions version/tier behavior, but summary does not show detailed configuration tables, limits, or decision matrices; likely more conceptual and feature-descriptive. |
| [Use active geo-replication with an AKS-hosted application](https://learn.microsoft.com/en-us/azure/redis/tutorial-active-replication) | 0.40 | Tutorial on active replication with AKS is a scenario walkthrough; it likely focuses on example usage rather than detailed configuration matrices or limits, so it doesn’t strongly meet expert-knowledge criteria. |
| [.NET app](https://learn.microsoft.com/en-us/azure/redis/dotnet) | 0.30 | Quickstart tutorial for connecting a .NET app to Azure Managed Redis using Entra ID; primarily step-by-step usage, not deep product-specific limits, configs tables, or troubleshooting mappings. |
| [Create an Azure Managed Redis instance](https://learn.microsoft.com/en-us/azure/redis/quickstart-create-managed-redis) | 0.30 | Quickstart for creating a cache; summary suggests basic creation and tier mention without detailed limits or configs. |
| [Save with reservations](https://learn.microsoft.com/en-us/azure/redis/reserved-pricing) | 0.30 | The reservations article explains how prepaying for Azure Managed Redis compute works and how to purchase reservations. From the summary, it appears to be conceptual and process-oriented (what reservations cover, one- vs three-year terms) without detailed technical limits, configuration parameters, or decision matrices with quantified trade-offs beyond generic cost savings. It likely doesn’t contain the kind of expert, product-specific technical details required for the defined sub-skill types. |
| [Semantic cache](https://learn.microsoft.com/en-us/azure/redis/tutorial-semantic-cache) | 0.30 | This is a tutorial on using Azure Managed Redis as a semantic cache with vector search. It appears to be scenario and code focused rather than a structured decision guide, limits table, configuration reference, or troubleshooting map, so it does not clearly match the expert-knowledge sub-skill types defined. |
| [Upgrade to a new version](https://learn.microsoft.com/en-us/azure/redis/how-to-upgrade) | 0.30 | Appears to be a procedural upgrade guide for Redis versions without clear indication of product-specific limits, configuration matrices, or detailed migration decision criteria in the summary. |
| [Vector Search](https://learn.microsoft.com/en-us/azure/redis/overview-vector-similarity) | 0.30 | Vector overview is largely conceptual; summary doesn't show concrete limits, configs, or decision matrices. |
| [Agent memory](https://learn.microsoft.com/en-us/azure/redis/tutorial-agent-memory) | 0.20 | This is a tutorial showing how to build AI agent memory using Azure Managed Redis data structures, expiration policies, and vector search. It appears to be an application pattern walkthrough rather than a configuration reference, limits table, or detailed integration settings. The description suggests general pattern guidance, not product-specific configuration tables, error mappings, or quantified best practices, so it doesn’t meet the expert-knowledge criteria for any sub-skill type. |
| [What's new](https://learn.microsoft.com/en-us/azure/redis/whats-new) | 0.20 | A 'what's new' changelog-style page; likely lists features and updates but not detailed limits, configs, error codes, or decision matrices with quantified trade-offs. |
| [About Azure Managed Redis](https://learn.microsoft.com/en-us/azure/redis/overview) | 0.10 | Service overview describing what Azure Managed Redis is and general capabilities; conceptual and marketing-style content without specific limits, configs, or decision matrices. |
