---
generated_at: '2026-12-15'
category_descriptions:
  best-practices: Best practices for data prep, vector/hybrid search, pgvector and
    Apache AGE tuning, Query Store config/usage, autovacuum tuning, and planned failover
    in Azure HorizonDB.
  integrations: Patterns and SQL functions for integrating HorizonDB with AI tools
    (LangChain, orchestration), vector/BM25 search, embeddings, ranking, knowledge
    graphs, and Azure Storage data pipelines.
  configuration: 'Configuring HorizonDB clusters: AI models, backups/restore, extensions,
    logging/monitoring, networking/firewalls, and detailed PostgreSQL parameter tuning
    (performance, WAL, memory, replication).'
  deployment: 'Guides for deploying HorizonDB: building a semantic search app and
    migrating data from PostgreSQL and Oracle using dumps and Azure Database Migration
    Service.'
  architecture-patterns: 'Patterns for building HorizonDB apps: graph-augmented RAG,
    hybrid BM25+vector search, durable SQL workflows, AI pipelines for AGE graphs,
    and HA/failover architectures.'
  decision-making: Guidance on choosing optimal vector index types for HorizonDB workloads
    and designing business continuity, backup, and disaster recovery strategies for
    HorizonDB deployments.
  limits-quotas: Maintenance windows, reader node limits, quota increase requests,
    and how HorizonDB compute SKUs affect limits and PostgreSQL defaults
  security: 'Securing HorizonDB: auth (SCRAM, Entra, users/roles), TLS/SSL, data-at-rest
    encryption, managed identities, deletion protection, and overall security best
    practices.'
  troubleshooting: 'Diagnosing and fixing HorizonDB issues: extension management errors,
    TLS/SSL connection failures, and transaction ID wraparound detection and resolution.'
skill_description: Expert knowledge for Azure Horizondb development including troubleshooting,
  best practices, decision making, architecture & design patterns, limits & quotas,
  security, configuration, integrations & coding patterns, and deployment. Use when
  building HorizonDB vector/graph search, pgvector/AGE tuning, AI pipelines, HA failover,
  or secure auth, and other Azure Horizondb related development tasks. Not for Azure
  Cosmos DB (use azure-cosmos-db), Azure SQL Database (use azure-sql-database), Azure
  Table Storage (use azure-table-storage), Azure Blob Storage (use azure-blob-storage).
use_when: Use when building HorizonDB vector/graph search, pgvector/AGE tuning, AI
  pipelines, HA failover, or secure auth, and other Azure Horizondb related development
  tasks.
confusable_not_for: Not for Azure Cosmos DB (use azure-cosmos-db), Azure SQL Database
  (use azure-sql-database), Azure Table Storage (use azure-table-storage), Azure Blob
  Storage (use azure-blob-storage).
---
# Azure Horizondb Crawl Report

## Summary

- **Total Pages**: 146
- **Fetched**: 146
- **Fetch Failed**: 0
- **Classified**: 117
- **Unclassified**: 29

### Incremental Update
- **New Pages**: 24
- **Updated Pages**: 120
- **Unchanged**: 2
- **Deleted Pages**: 24
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-horizondb/azure-horizondb.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 5 | 3.4% |
| best-practices | 9 | 6.2% |
| configuration | 59 | 40.4% |
| decision-making | 2 | 1.4% |
| deployment | 4 | 2.7% |
| integrations | 15 | 10.3% |
| limits-quotas | 5 | 3.4% |
| security | 15 | 10.3% |
| troubleshooting | 3 | 2.1% |
| *(Unclassified)* | 29 | 19.9% |

## Changes

### New Pages

- [Develop with SQLAlchemy](https://learn.microsoft.com/en-us/azure/horizondb/ai/vector-search-with-python)
- [Knowledge graph construction with AI Pipelines](https://learn.microsoft.com/en-us/azure/horizondb/graph/knowledge-graph-ai-pipelines)
- [Build a knowledge graph with AI Pipelines](https://learn.microsoft.com/en-us/azure/horizondb/graph/build-knowledge-graph-ai-pipelines)
- [PostgreSQL to Azure HorizonDB using DMS](https://learn.microsoft.com/en-us/azure/horizondb/migrate/how-to-migrate-postgresql-using-database-migration-service)
- [Oracle to Azure HorizonDB using DMS](https://learn.microsoft.com/en-us/azure/horizondb/migrate/how-to-migrate-oracle-to-horizondb)
- [SKU-dependent parameters](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-sku-dependent)
- [Microsoft Entra authentication](https://learn.microsoft.com/en-us/azure/horizondb/security/security-microsoft-entra-authentication)
- [User-assigned managed identities](https://learn.microsoft.com/en-us/azure/horizondb/security/security-user-assigned-managed-identities)
- [Configure Microsoft Entra authentication](https://learn.microsoft.com/en-us/azure/horizondb/security/security-microsoft-entra-how-to-configure)
- [Configure data encryption](https://learn.microsoft.com/en-us/azure/horizondb/security/security-configure-data-encryption)
- [Monitor metrics](https://learn.microsoft.com/en-us/azure/horizondb/monitor/concepts-monitoring)
- [Overview](https://learn.microsoft.com/en-us/azure/horizondb/monitor/concepts-logging)
- [Configure and access logs](https://learn.microsoft.com/en-us/azure/horizondb/monitor/how-to-configure-and-access-logs)
- [Private endpoints](https://learn.microsoft.com/en-us/azure/horizondb/network/concepts-network-private-link)
- [Restore to a paired region](https://learn.microsoft.com/en-us/azure/horizondb/backup-restore/how-to-restore-paired-region)
- [Migrate to the ai schema](https://learn.microsoft.com/en-us/azure/horizondb/ai/migrate-ai-schema)
- [Legacy AI functions](https://learn.microsoft.com/en-us/azure/horizondb/ai/legacy-ai-functions)
- [AI search (ai.search)](https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-search)
- [What is Azure HorizonDB?](https://learn.microsoft.com/en-us/azure/horizondb/overview/overview)
- [Limits in Azure HorizonDB](https://learn.microsoft.com/en-us/azure/horizondb/overview/limits-in-azure-horizondb)
- *...and 4 more*

### Updated Pages

- [Vector search (pgvector)](https://learn.microsoft.com/en-us/azure/horizondb/ai/vector-search-pgvector)
  - Updated: 2026-07-07T08:00:00.000Z → 2026-11-11T08:00:00.000Z
- [Full-text search (pg_textsearch)](https://learn.microsoft.com/en-us/azure/horizondb/ai/full-text-search)
  - Updated: 2026-07-07T08:00:00.000Z → 2026-11-17T19:48:00.000Z
- [Hybrid search](https://learn.microsoft.com/en-us/azure/horizondb/ai/hybrid-search)
  - Updated: 2026-09-04T08:00:00.000Z → 2026-11-17T19:48:00.000Z
- [Tutorial - Build a semantic search application](https://learn.microsoft.com/en-us/azure/horizondb/ai/build-semantic-search-app)
  - Updated: 2026-07-07T08:00:00.000Z → 2026-11-17T19:48:00.000Z
- [Optimize pgvector performance](https://learn.microsoft.com/en-us/azure/horizondb/ai/optimize-pgvector-performance)
  - Updated: 2026-07-07T08:00:00.000Z → 2026-11-11T08:00:00.000Z
- [Scalable vector indexing with DiskANN](https://learn.microsoft.com/en-us/azure/horizondb/ai/vector-index-diskann)
  - Updated: 2026-09-29T11:08:00.000Z → 2026-12-08T08:00:00.000Z
- [Index selection guide](https://learn.microsoft.com/en-us/azure/horizondb/ai/vector-index-selection-guide)
  - Updated: 2026-07-07T08:00:00.000Z → 2026-11-11T08:00:00.000Z
- [Semantic reranking](https://learn.microsoft.com/en-us/azure/horizondb/ai/semantic-rank-function)
  - Updated: 2026-07-07T08:00:00.000Z → 2026-11-17T19:48:00.000Z
- [GraphRAG for knowledge graph enhanced search](https://learn.microsoft.com/en-us/azure/horizondb/ai/graph-rag)
  - Updated: 2026-07-07T08:00:00.000Z → 2026-11-17T19:48:00.000Z
- [Build a knowledge graph from unstructured text](https://learn.microsoft.com/en-us/azure/horizondb/ai/build-knowledge-graph)
  - Updated: 2026-07-07T08:00:00.000Z → 2026-11-17T19:48:00.000Z
- [Overview](https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-agents)
  - Updated: 2026-07-07T08:00:00.000Z → 2026-11-11T08:00:00.000Z
- [Integrate with LLM orchestration frameworks](https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-frameworks)
  - Updated: 2026-07-07T08:00:00.000Z → 2026-11-17T19:48:00.000Z
- [Develop with LangChain](https://learn.microsoft.com/en-us/azure/horizondb/ai/develop-with-langchain)
  - Updated: 2026-07-07T08:00:00.000Z → 2026-12-11T23:10:00.000Z
- [Samples](https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-samples)
  - Updated: 2026-07-07T08:00:00.000Z → 2026-11-11T08:00:00.000Z
- [Graph data capabilities with Apache AGE](https://learn.microsoft.com/en-us/azure/horizondb/graph/age-overview)
  - Updated: 2026-06-02T18:59:00.000Z → 2026-11-11T08:00:00.000Z
- [Performance best practices for Apache AGE](https://learn.microsoft.com/en-us/azure/horizondb/graph/age-performance)
  - Updated: 2026-06-02T18:59:00.000Z → 2026-11-17T19:48:00.000Z
- [Overview](https://learn.microsoft.com/en-us/azure/horizondb/development/vs-code-extension/vs-code-overview)
  - Updated: 2026-06-12T22:15:00.000Z → 2026-11-11T08:00:00.000Z
- [Quickstart](https://learn.microsoft.com/en-us/azure/horizondb/development/vs-code-extension/vs-code-connect)
  - Updated: 2026-06-02T18:59:00.000Z → 2026-11-17T19:48:00.000Z
- [Configure GitHub Copilot](https://learn.microsoft.com/en-us/azure/horizondb/development/vs-code-extension/vs-code-github-copilot)
  - Updated: 2026-06-02T18:59:00.000Z → 2026-11-17T19:48:00.000Z
- [Durable execution with pg_durable](https://learn.microsoft.com/en-us/azure/horizondb/development/durable-functions)
  - Updated: 2026-06-12T22:15:00.000Z → 2026-12-14T23:06:00.000Z
- *...and 100 more*

### Deleted Pages

- ~~Add or remove replicas~~ (https://learn.microsoft.com/en-us/azure/horizondb/configure-maintain/how-to-add-remove-replica)
- ~~What is Azure HorizonDB?~~ (https://learn.microsoft.com/en-us/azure/horizondb/overview)
- ~~Connect clusters to parameter groups~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/how-to-parameter-groups-connect)
- ~~Create parameter groups~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/how-to-parameter-groups-create)
- ~~Delete parameter groups~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/how-to-parameter-groups-delete)
- ~~Identify parameter group connected to a cluster~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/how-to-parameter-groups-identify-connected-cluster)
- ~~List parameter groups~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/how-to-parameter-groups-list)
- ~~List clusters connected to parameter groups~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/how-to-parameter-groups-list-connected)
- ~~Update parameter groups~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/how-to-parameter-groups-update)
- ~~List parameter group versions~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/how-to-parameter-groups-versions)
- ~~Adaptive autovacuum~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-adaptive-autovacuum)
- ~~Developer Options~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-developer-options)
- ~~File Locations~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-file-locations)
- ~~Migration~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-migration)
- ~~PgBouncer~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-pgbouncer)
- ~~Process Title~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-process-title)
- ~~Replication / Master Server~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-replication-master-server)
- ~~Replication / Primary Server~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-replication-primary-server)
- ~~Resource Usage / Background Writer~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-resource-usage-background-writer)
- ~~Resource Usage / Kernel Resources~~ (https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-resource-usage-kernel-resources)
- *...and 4 more*

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Autovacuum](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-autovacuum) | configuration | 0.90 | Explicitly an article that lists autovacuum parameters with template values and attributes for PostgreSQL 17/18 in HorizonDB; contains parameter names, default values, and writability/dynamic flags. |
| [Client Connection Defaults / Locale and Formatting](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-client-connection-defaults-locale-formatting) | configuration | 0.90 | Lists client connection / locale and formatting parameters with template values and attributes; detailed configuration table specific to HorizonDB’s PostgreSQL versions. |
| [Client Connection Defaults / Other Defaults](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-client-connection-defaults-defaults) | configuration | 0.90 | Provides a table of client connection default parameters and template values; product-specific configuration details for PostgreSQL 17/18 in HorizonDB. |
| [Client Connection Defaults / Shared Library Preloading](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-client-connection-defaults-shared-library-preload) | configuration | 0.90 | Lists shared library preloading parameters with template values and attributes; detailed configuration options not generally known to LLMs for this service. |
| [Client Connection Defaults / Statement Behavior](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-client-connection-defaults-statement-behavior) | configuration | 0.90 | Article includes statement behavior parameters with template values and attributes; configuration table content qualifies as expert product-specific settings. |
| [Connections and Authentication / Connection Settings](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-connections-authentication-connection-settings) | configuration | 0.90 | Lists connection settings parameters with template values and attributes; detailed configuration options for HorizonDB’s PostgreSQL engine. |
| [Connections and Authentication / TCP Settings](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-connections-authentication-tcp-settings) | configuration | 0.90 | Lists TCP settings parameters with template values and attributes; detailed network configuration for HorizonDB compute pools. |
| [Limits in Azure HorizonDB](https://learn.microsoft.com/en-us/azure/horizondb/overview/limits-in-azure-horizondb) | limits-quotas | 0.90 | Explicitly described as listing compute resource and local SSD cache limits for Intel/AMD SKUs; will contain numeric vCPU, memory, and cache values in tables. |
| [Query Tuning / Genetic Query Optimizer](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-query-tuning-genetic-query-optimizer) | configuration | 0.90 | Genetic query optimizer parameters page lists tuning settings with template values; specialized query optimization configuration for HorizonDB. |
| [Query Tuning / Other Planner Options](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-query-tuning-planner-options) | configuration | 0.90 | Other planner options parameters are enumerated with template values; detailed query planner configuration specific to HorizonDB’s PostgreSQL versions. |
| [Query Tuning / Planner Cost Constants](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-query-tuning-planner-cost-constants) | configuration | 0.90 | Planner cost constants parameters page lists cost-related settings with template values; detailed configuration for query cost estimation. |
| [Query Tuning / Planner Method Configuration](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-query-tuning-planner-method-configuration) | configuration | 0.90 | Planner method configuration parameters are listed with template values and attributes; detailed control over which query methods the planner uses. |
| [Prevent and resolve transaction ID wraparound](https://learn.microsoft.com/en-us/azure/horizondb/troubleshoot/how-to-prevent-resolve-wraparound) | troubleshooting | 0.86 | Incident-focused article mapping wraparound warnings and PostgreSQL messages to stepwise recovery actions; highly product-specific troubleshooting guidance. |
| [Reporting and Logging / What to Log](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-reporting-logging-what-log) | configuration | 0.86 | Page is a parameter reference for 'what to log' in Azure HorizonDB/PostgreSQL 17/18, listing specific GUC parameter names, allowed values, defaults, and attributes. This is product-specific configuration detail not generally known to LLMs. |
| [Reporting and Logging / When to Log](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-reporting-logging-when-log) | configuration | 0.86 | Reference for 'when to log' parameters with detailed tables of configuration options, defaults, and behaviors for PostgreSQL 17/18 in HorizonDB. This is expert, product-specific configuration data. |
| [Reporting and Logging / Where to Log](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-reporting-logging-where-log) | configuration | 0.86 | Lists 'where to log' parameters with specific names, values, and version-specific attributes. This is a configuration catalog unique to Azure HorizonDB. |
| [Resource Usage / Asynchronous Behavior](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-resource-usage-asynchronous-behavior) | configuration | 0.86 | Provides detailed parameter tables for asynchronous behavior (e.g., background workers) with defaults and allowed ranges for PostgreSQL 17/18 on HorizonDB. This is configuration-focused expert knowledge. |
| [Resource Usage / Cost-Based Vacuum Delay](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-resource-usage-cost-based-vacuum-delay) | configuration | 0.86 | Contains specific PostgreSQL cost-based vacuum delay parameters, their defaults, units, and attributes as implemented in Azure HorizonDB. This is detailed configuration reference. |
| [Resource Usage / Disk](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-resource-usage-disk) | configuration | 0.86 | Lists disk-related resource usage parameters with explicit values and attributes for PostgreSQL 17/18 in HorizonDB. This is product-specific configuration data. |
| [Resource Usage / Memory](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-resource-usage-memory) | configuration | 0.86 | Provides tables of memory-related GUC parameters, defaults, and allowed ranges for Azure HorizonDB clusters. This is detailed configuration information. |
| [Write-Ahead Log / Archiving](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-write-ahead-log-archiving) | configuration | 0.86 | Write-Ahead Log archiving parameter reference with specific names, defaults, and allowed values for PostgreSQL 17/18 in Azure HorizonDB. This is expert configuration data. |
| [Write-Ahead Log / Checkpoints](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-write-ahead-log-checkpoints) | configuration | 0.86 | Lists checkpoint-related WAL parameters with detailed configuration values and attributes, specific to HorizonDB’s PostgreSQL implementation. |
| [Write-Ahead Log / Recovery](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-write-ahead-log-recovery) | configuration | 0.86 | Provides recovery-related WAL parameter tables with defaults and allowed ranges for PostgreSQL 17/18 in HorizonDB. This is configuration-focused expert knowledge. |
| [Write-Ahead Log / Settings](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-write-ahead-log-settings) | configuration | 0.86 | Reference for general Write-Ahead Log settings parameters, including specific values and attributes unique to Azure HorizonDB’s environment. |
| [Connections and Authentication / SSL](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-connections-authentication-ssl) | security | 0.85 | SSL parameters page contains specific security-related settings and template values; clearly product-specific security configuration. |
| [Customized Options](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-customized-options) | configuration | 0.85 | Customized options page lists product-specific parameters (including pg_durable) with template values; these are HorizonDB-specific configuration options. |
| [Error Handling](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-error-handling) | configuration | 0.85 | Error handling parameters are listed with template values and attributes; provides detailed configuration for how HorizonDB/PostgreSQL handles errors. |
| [Index selection guide](https://learn.microsoft.com/en-us/azure/horizondb/ai/vector-index-selection-guide) | decision-making | 0.85 | Compares flat, IVFFlat, HNSW, and DiskANN with guidance based on dataset size, recall, update rate, and filter selectivity; fits service-specific decision-making with trade-offs and recommendations. |
| [Intelligent Tuning](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-intelligent-tuning) | configuration | 0.85 | Intelligent tuning parameters page lists specific tuning-related settings with template values; product-specific configuration for performance tuning. |
| [Lock Management](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-lock-management) | configuration | 0.85 | Lock management parameters are enumerated with template values and attributes; detailed configuration for concurrency control in HorizonDB. |
| [Metrics](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-metrics) | configuration | 0.85 | Metrics parameters page lists monitoring-related settings with template values; product-specific configuration for metrics behavior. |
| [Performance best practices for Apache AGE](https://learn.microsoft.com/en-us/azure/horizondb/graph/age-performance) | best-practices | 0.85 | Explicit performance best-practices for AGE in HorizonDB, based on benchmarking; likely includes specific planner settings, index strategies, and configuration values not generally known. |
| [Preset Options](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-preset-options) | configuration | 0.85 | Preset options parameters are listed with template values and attributes; detailed configuration options for HorizonDB’s PostgreSQL engine. |
| [Replication / Sending Servers](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-replication-sending-servers) | configuration | 0.85 | Replication / sending servers parameters page lists replication-related settings with template values; product-specific replication configuration. |
| [Replication / Standby Servers](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-replication-standby-servers) | configuration | 0.85 | Standby servers parameters are enumerated with template values and attributes; detailed configuration for standby replication behavior. |
| [Replication / Subscribers](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-replication-subscribers) | configuration | 0.85 | Subscribers parameters page lists replication subscriber settings with template values; detailed configuration for logical/physical subscription behavior. |
| [Statistics / Cumulative Query and Index Statistics](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-statistics-cumulative-query-index-statistics) | configuration | 0.84 | Reference for statistics parameters controlling cumulative query/index metrics, with explicit parameter names, defaults, and attributes for PostgreSQL 17/18 on HorizonDB. |
| [Statistics / Monitoring](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-statistics-monitoring) | configuration | 0.84 | Lists monitoring-related statistics parameters with detailed configuration values and version-specific behavior, which is expert configuration knowledge. |
| [Troubleshoot TLS connection failures](https://learn.microsoft.com/en-us/azure/horizondb/security/security-tls-troubleshoot) | troubleshooting | 0.83 | Explicitly a troubleshooting article for TLS failures; likely maps specific error messages or codes to causes and fixes after certificate rotation. |
| [AI search (ai.search)](https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-search) | integrations | 0.82 | ai.search() reference includes function signature, parameters, RRF behavior, and reranking options, which are detailed, product-specific integration and configuration knowledge. |
| [Monitor and tune autovacuum](https://learn.microsoft.com/en-us/azure/horizondb/troubleshoot/how-to-autovacuum-monitor-tune) | best-practices | 0.82 | Covers monitoring and tuning autovacuum with HorizonDB-specific guidance, including safe configuration values, metrics, and edge cases around transaction ID wraparound. |
| [Request a quota increase](https://learn.microsoft.com/en-us/azure/horizondb/configure-maintain/how-to-request-quota-increase) | limits-quotas | 0.82 | Explains default quotas/limits for HorizonDB resources and how to request increases. Such pages typically list specific numeric limits per resource and region, which are expert limits/quotas knowledge. |
| [Allow extensions](https://learn.microsoft.com/en-us/azure/horizondb/extensions/how-to-allow-extensions) | configuration | 0.80 | Describes how to add extensions to the allow list via parameter groups, referencing specific parameters like azure.extensionsallowed and version-specific allowed names. This is detailed configuration guidance. |
| [Configure Microsoft Entra authentication](https://learn.microsoft.com/en-us/azure/horizondb/security/security-microsoft-entra-how-to-configure) | security | 0.80 | Step-by-step configuration of Entra auth for HorizonDB, including specific settings, role requirements, and supported modes. This is detailed security configuration guidance. |
| [Connect clients with TLS](https://learn.microsoft.com/en-us/azure/horizondb/security/security-tls-how-to-connect) | security | 0.80 | How-to TLS connection guidance usually contains concrete connection parameters, SSL/TLS settings, and product-specific configuration steps for clients. |
| [Connections and Authentication / Authentication](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-connections-authentication-authentication) | security | 0.80 | Authentication parameters page lists specific settings controlling auth behavior with template values; these are product-specific security configuration parameters. |
| [Develop with SQLAlchemy](https://learn.microsoft.com/en-us/azure/horizondb/ai/vector-search-with-python) | integrations | 0.80 | Describes using pgvector-python and SQLAlchemy to declare vector columns and DiskANN indexes; includes ORM model patterns and index options specific to HorizonDB’s DiskANN support. |
| [Legacy AI functions](https://learn.microsoft.com/en-us/azure/horizondb/ai/legacy-ai-functions) | integrations | 0.80 | Reference for legacy functions includes exact SQL signatures, parameter types, and compatibility behavior that are product-specific integration details. |
| [Migrate to the ai schema](https://learn.microsoft.com/en-us/azure/horizondb/ai/migrate-ai-schema) | configuration | 0.80 | Migration guide details argument changes, return values, and version-specific behavior, which are concrete configuration/API differences unique to HorizonDB. |
| [Optimize pgvector performance](https://learn.microsoft.com/en-us/azure/horizondb/ai/optimize-pgvector-performance) | best-practices | 0.80 | Explicitly about limitations and tradeoffs of pgvector and performance tuning; likely includes concrete index settings, partitioning strategies, and configuration values specific to HorizonDB. |
| [Oracle to Azure HorizonDB using DMS](https://learn.microsoft.com/en-us/azure/horizondb/migrate/how-to-migrate-oracle-to-horizondb) | deployment | 0.80 | Describes offline Oracle-to-HorizonDB migration via DMS with portal-based configuration; includes product-specific migration steps and constraints for deployment. |
| [Possible errors when managing extensions](https://learn.microsoft.com/en-us/azure/horizondb/extensions/errors-extensions) | troubleshooting | 0.80 | Explicitly describes possible errors when managing extensions. Likely includes specific error messages/codes, causes, and resolutions unique to HorizonDB’s extension model. |
| [PostgreSQL to Azure HorizonDB using DMS](https://learn.microsoft.com/en-us/azure/horizondb/migrate/how-to-migrate-postgresql-using-database-migration-service) | deployment | 0.80 | Step-by-step migration using Azure Database Migration Service, including supported sources and HorizonDB-specific migration flow; fits deployment/migration patterns with product-specific guidance. |
| [Version and Platform Compatibility / Other Platforms and Clients](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-version-platform-compatibility-platforms-clients) | configuration | 0.80 | Provides parameter tables for 'other platforms and clients' compatibility in HorizonDB, including specific settings and defaults. This is configuration reference. |
| [Version and Platform Compatibility / Previous PostgreSQL Versions](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-version-platform-compatibility-postgresql-versions) | configuration | 0.80 | Lists parameters related to compatibility with previous PostgreSQL versions, with explicit values and attributes in HorizonDB. This is detailed configuration guidance. |
| [AI functions (azure_ai)](https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-functions) | integrations | 0.78 | Overview of AI functions in a specific extension likely includes function signatures, arguments, and return types that are product-specific API details. |
| [Configure data encryption](https://learn.microsoft.com/en-us/azure/horizondb/security/security-configure-data-encryption) | security | 0.78 | Configuration of service-managed vs customer-managed keys, including constraints like immutability after creation, is concrete security configuration guidance. |
| [Connect with SCRAM authentication](https://learn.microsoft.com/en-us/azure/horizondb/security/security-connect-scram) | security | 0.78 | SCRAM connectivity for HorizonDB is security-specific and likely includes product-specific connection strings, parameters, and client configuration details that go beyond generic SCRAM concepts. |
| [Function reference](https://learn.microsoft.com/en-us/azure/horizondb/extensions/reference-azure-storage-extension) | integrations | 0.78 | Function reference for the Azure Storage extension, listing function names, parameters, behaviors, and constraints (e.g., how accounts/keys are stored and updated). This is product-specific API/integration detail. |
| [Generate vector embeddings in SQL](https://learn.microsoft.com/en-us/azure/horizondb/ai/generate-vector-embeddings) | integrations | 0.78 | Describes ai.embed() function usage, including arguments, model registration, and embedding behavior, which are product-specific API details. |
| [Load libraries](https://learn.microsoft.com/en-us/azure/horizondb/extensions/how-to-load-libraries) | configuration | 0.78 | Explains how to load libraries via shared_preload_libraries and references allowed library names per PostgreSQL version. This is specific configuration parameter usage in HorizonDB. |
| [Microsoft Entra authentication](https://learn.microsoft.com/en-us/azure/horizondb/security/security-microsoft-entra-authentication) | security | 0.78 | Explains how Entra authentication works with HorizonDB, including authentication modes, admin roles, and key limitations. Contains product-specific security behavior and constraints beyond generic Entra knowledge. |
| [SKU-dependent parameters](https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-sku-dependent) | limits-quotas | 0.78 | Describes PostgreSQL parameters whose defaults vary by HorizonDB SKU (vCPU/memory). Likely includes tables mapping SKUs to default values, which are tier-specific limits/config defaults not known to LLMs. This fits limits-quotas (tier-specific defaults) more than generic configuration. |
| [User-assigned managed identities](https://learn.microsoft.com/en-us/azure/horizondb/security/security-user-assigned-managed-identities) | security | 0.78 | Describes how UMIs interact with HorizonDB, including supported scenarios and how features use identities to access other Azure resources. This is product-specific identity/security configuration guidance. |
| [AI model management](https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-model-management) | configuration | 0.76 | AIMM article describes provisioning, configuration options, and constraints for embedding/generation/reranking models, which are detailed product-specific settings. |
| [List by name](https://learn.microsoft.com/en-us/azure/horizondb/extensions/concepts-extensions-versions) | configuration | 0.76 | Lists all extensions/modules available in HorizonDB, per PostgreSQL version, and references configuration requirements. This catalog of supported extensions and version mapping is product-specific configuration/compatibility data. |
| [List by version of PostgreSQL](https://learn.microsoft.com/en-us/azure/horizondb/extensions/concepts-extensions-by-engine) | configuration | 0.76 | Provides a table comparing which extensions/modules are supported by each PostgreSQL version in HorizonDB. This is detailed compatibility/configuration information. |
| [Query Store best practices](https://learn.microsoft.com/en-us/azure/horizondb/monitor/concepts-query-store-best-practices) | best-practices | 0.76 | Explicit best-practices article; likely includes recommended settings, thresholds, and gotchas specific to HorizonDB’s Query Store implementation. |
| [Develop with LangChain](https://learn.microsoft.com/en-us/azure/horizondb/ai/develop-with-langchain) | integrations | 0.75 | Focuses on using LangChain with HorizonDB; likely includes concrete code, connection configuration, and AI function usage that are product-specific. |
| [AI pipelines](https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-pipelines) | integrations | 0.74 | Pipeline implementation article describes specific *_step() functions, state/retry semantics, and configuration parameters for HorizonDB AI pipelines. |
| [Add firewall rules](https://learn.microsoft.com/en-us/azure/horizondb/network/how-to-network-cluster-public-access-add-firewall) | configuration | 0.74 | Firewall rule configuration for HorizonDB includes specific rule fields (start/end IP, name, description) and service-specific behavior for Azure services. |
| [Restore to a paired region](https://learn.microsoft.com/en-us/azure/horizondb/backup-restore/how-to-restore-paired-region) | configuration | 0.73 | Describes geo-restore requirements, timing (one-hour replication), and constraints on restore points, which are concrete HorizonDB-specific backup/restore behaviors. |
| [Access control](https://learn.microsoft.com/en-us/azure/horizondb/security/security-access-control) | security | 0.72 | Explains how to use PostgreSQL roles and Azure features to control permissions in HorizonDB. Likely includes specific role mappings, recommended patterns, and product-specific access management details. |
| [Configure and access logs](https://learn.microsoft.com/en-us/azure/horizondb/monitor/how-to-configure-and-access-logs) | configuration | 0.72 | How-to for configuring diagnostic settings and accessing logs; likely includes specific setting names, categories, and workspace configuration parameters. |
| [Manage database users](https://learn.microsoft.com/en-us/azure/horizondb/security/security-manage-database-users) | security | 0.72 | Describes how to create users within a HorizonDB cluster, likely including specific SQL patterns, role assignments, and interactions with Azure RBAC. This is product-specific security/user management guidance. |
| [Restore to a custom restore point](https://learn.microsoft.com/en-us/azure/horizondb/backup-restore/how-to-restore-custom-restore-point) | configuration | 0.72 | PITR article explains restore mechanics, snapshot/WAL replay behavior, and constraints on restore points, which are product-specific backup/restore configuration details. |
| [Update firewall rules](https://learn.microsoft.com/en-us/azure/horizondb/network/how-to-network-cluster-public-access-update-firewall) | configuration | 0.72 | Covers updating rule name, start/end IP, and description; includes concrete configuration fields and constraints for HorizonDB firewall rules. |
| [Update trusted root certificate for Java](https://learn.microsoft.com/en-us/azure/horizondb/security/security-update-trusted-root-java) | security | 0.72 | Java TLS client certificate update guidance is security-focused and likely includes exact keystore commands, certificate locations, and HorizonDB-specific trust chain details. |
| [Add or remove nodes](https://learn.microsoft.com/en-us/azure/horizondb/configure-maintain/how-to-add-remove-replica) | limits-quotas | 0.70 | Explicitly states a maximum of 15 reader nodes per cluster and discusses zone-based HA implications; includes concrete numeric limit and HA behavior specific to the product. |
| [Build a knowledge graph from unstructured text](https://learn.microsoft.com/en-us/azure/horizondb/ai/build-knowledge-graph) | integrations | 0.70 | Tutorial for converting text into a graph using AI functions and Apache AGE; likely includes concrete pipeline steps, function calls, and graph schema patterns specific to HorizonDB. |
| [Build a knowledge graph with AI Pipelines](https://learn.microsoft.com/en-us/azure/horizondb/graph/build-knowledge-graph-ai-pipelines) | integrations | 0.70 | Step-by-step guide for building a graph from nested JSON; likely includes concrete pipeline configuration, graph schema, and ingestion patterns unique to HorizonDB. |
| [Configure](https://learn.microsoft.com/en-us/azure/horizondb/extensions/how-to-configure-azure-storage-extension) | configuration | 0.70 | Explains how to configure the Azure Storage extension, likely including specific parameters (account names, keys, options) and required settings unique to this extension in HorizonDB. |
| [Configure high availability](https://learn.microsoft.com/en-us/azure/horizondb/high-availability/how-to-configure-high-availability) | configuration | 0.70 | How-to for enabling/disabling HA, including node placement and zone options, is concrete configuration guidance unique to HorizonDB. |
| [Data preparation for AI](https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-data-preparation) | best-practices | 0.70 | Data preparation guidance for a specific platform likely includes concrete chunking, embedding, and indexing patterns tailored to HorizonDB’s AI features. |
| [Durable execution with pg_durable](https://learn.microsoft.com/en-us/azure/horizondb/development/durable-functions) | architecture-patterns | 0.70 | Describes long-running, fault-tolerant workflows with retries, scheduling, signals, and HTTP calls inside HorizonDB; likely includes orchestration patterns and configuration unique to pg_durable. |
| [Full-text search (pg_textsearch)](https://learn.microsoft.com/en-us/azure/horizondb/ai/full-text-search) | integrations | 0.70 | Describes pg_textsearch extension usage with BM25 ranking in HorizonDB, likely including specific SQL functions, index options, and configuration parameters unique to this environment. |
| [GraphRAG for knowledge graph enhanced search](https://learn.microsoft.com/en-us/azure/horizondb/ai/graph-rag) | architecture-patterns | 0.70 | Describes combining knowledge graphs, vector search, and LLM reasoning; likely includes HorizonDB-specific graph/vector integration patterns and when to use them. |
| [List and filter parameters](https://learn.microsoft.com/en-us/azure/horizondb/parameters/how-to-parameters-list-and-filter) | configuration | 0.70 | Focused on listing configured parameter values and filtering by source/type; will expose product-specific parameter names and effective values, which are configuration details beyond generic PostgreSQL knowledge. |
| [Migrate using dump and restore](https://learn.microsoft.com/en-us/azure/horizondb/migrate/how-to-migrate-dump-restore) | deployment | 0.70 | Covers pg_dump/pg_restore usage targeting HorizonDB, with bash commands and format-specific restore procedures; includes concrete deployment/migration steps beyond generic knowledge. |
| [Monitor metrics](https://learn.microsoft.com/en-us/azure/horizondb/monitor/concepts-monitoring) | configuration | 0.70 | Monitoring concepts page for a specific service typically lists metric names, dimensions, and usage patterns that are product-specific configuration/usage details. |
| [Overview](https://learn.microsoft.com/en-us/azure/horizondb/extensions/concepts-storage-extension) | integrations | 0.70 | Describes a specific integration between HorizonDB and Azure Storage, including SQL-based access patterns and supported formats. As an extension-based integration, it contains product-specific integration behavior beyond generic ETL concepts. |
| [Private endpoints](https://learn.microsoft.com/en-us/azure/horizondb/network/concepts-network-private-link) | configuration | 0.70 | Private endpoint article describes how HorizonDB integrates with Private Link, including endpoint properties, DNS behavior, and cluster-specific constraints. |
| [Query Store](https://learn.microsoft.com/en-us/azure/horizondb/monitor/concepts-query-store) | configuration | 0.70 | Query Store feature description for HorizonDB likely includes configuration options, retention settings, and product-specific behavior beyond generic PostgreSQL knowledge. |
| [Scalable vector indexing with DiskANN](https://learn.microsoft.com/en-us/azure/horizondb/ai/vector-index-diskann) | configuration | 0.70 | Describes pg_diskann extension with capabilities like max dimensions and advanced filtering; likely includes index build parameters, supported ranges, and HorizonDB-specific constraints. |
| [Security overview](https://learn.microsoft.com/en-us/azure/horizondb/security/security-overview) | security | 0.70 | Security overview for HorizonDB that likely includes product-specific recommendations (network isolation, identity setup, backup/restore patterns) and references to Azure RBAC roles or settings. Focused on security configuration and best practices. |
| [Semantic reranking](https://learn.microsoft.com/en-us/azure/horizondb/ai/semantic-rank-function) | integrations | 0.70 | Focuses on ai.rank() function; likely includes function signature, parameters, and usage patterns unique to HorizonDB’s AI extension. |
| [TLS overview](https://learn.microsoft.com/en-us/azure/horizondb/security/security-tls) | security | 0.70 | TLS article for a specific service typically includes supported protocol versions, cipher requirements, and HorizonDB-specific certificate handling details. |
| [Vector search (pgvector)](https://learn.microsoft.com/en-us/azure/horizondb/ai/vector-search-pgvector) | integrations | 0.70 | Likely includes HorizonDB-specific SQL, extension enablement steps, and pgvector configuration details (column types, index definitions, operator classes) that go beyond generic pgvector knowledge. |
| [Delete firewall rules](https://learn.microsoft.com/en-us/azure/horizondb/network/how-to-network-cluster-public-access-delete-firewall) | configuration | 0.68 | Describes how to remove firewall rules; while simple, it’s still product-specific configuration behavior for HorizonDB networking. |
| [List firewall rules](https://learn.microsoft.com/en-us/azure/horizondb/network/how-to-network-cluster-public-access-list-firewall) | configuration | 0.68 | Explains how to enumerate firewall rules; likely includes specific API/CLI commands and response schema for HorizonDB. |
| [Overview](https://learn.microsoft.com/en-us/azure/horizondb/monitor/concepts-logging) | configuration | 0.68 | Describes resource log categories, KQL tables, prerequisites, and retention/cost behavior, which are product-specific logging configuration details. |
| [Scheduled maintenance](https://learn.microsoft.com/en-us/azure/horizondb/configure-maintain/concepts-maintenance) | limits-quotas | 0.68 | Describes system-managed maintenance windows, timing, and service impact. HorizonDB maintenance docs typically include specific window durations, scheduling rules, and constraints on operations during maintenance—service-specific limits/constraints not known to LLMs. |
| [Perform failover](https://learn.microsoft.com/en-us/azure/horizondb/high-availability/how-to-perform-failover) | best-practices | 0.66 | Describes failover behavior, client impact, and retry logic recommendations; includes product-specific operational guidance and best practices. |
| [Data encryption overview](https://learn.microsoft.com/en-us/azure/horizondb/security/security-data-encryption) | security | 0.65 | Service-specific description of encryption at rest, including what components are encrypted and how keys are managed, is product-specific security knowledge. |
| [Hybrid search](https://learn.microsoft.com/en-us/azure/horizondb/ai/hybrid-search) | architecture-patterns | 0.65 | Covers hybrid search patterns combining BM25 and vector search with ai.search; likely includes product-specific query patterns, fusion strategies, and trade-offs for HorizonDB workloads. |
| [Integrate with LLM orchestration frameworks](https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-frameworks) | integrations | 0.65 | Describes integration with Microsoft Agent Framework, Semantic Kernel, LangChain, etc.; likely includes connection patterns, configuration snippets, and HorizonDB-specific integration details. |
| [Knowledge graph construction with AI Pipelines](https://learn.microsoft.com/en-us/azure/horizondb/graph/knowledge-graph-ai-pipelines) | architecture-patterns | 0.65 | Describes how AI Pipelines transform various data types into a property graph with ontology and sink behavior; likely includes HorizonDB-specific pipeline stages and mapping patterns. |
| [Overview](https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-search-overview) | best-practices | 0.65 | Retrieval foundations article likely provides concrete guidance on when to use vector vs full-text vs hybrid search, with HorizonDB-specific indexing and performance tips. |
| [Protect against accidental deletion](https://learn.microsoft.com/en-us/azure/horizondb/configure-maintain/how-to-enable-deletion-protection) | security | 0.65 | Describes using Azure Resource Manager management locks (Delete, ReadOnly) specifically for HorizonDB resources, including control-plane behavior overriding user permissions—product-specific security configuration guidance. |
| [Public access](https://learn.microsoft.com/en-us/azure/horizondb/network/concepts-network-public) | configuration | 0.65 | Public access overview for a specific service usually details endpoint formats, allowed IP rules, and constraints unique to HorizonDB. |
| [Backup and restore](https://learn.microsoft.com/en-us/azure/horizondb/backup-restore/concepts-backup-restore) | configuration | 0.64 | Backup concepts article likely includes retention options, geo-redundancy settings, and HorizonDB-specific backup behavior. |
| [Query Store usage scenarios](https://learn.microsoft.com/en-us/azure/horizondb/monitor/concepts-query-store-scenarios) | best-practices | 0.64 | Usage scenarios typically provide concrete, product-specific guidance on when and how to use Query Store for performance tracking and troubleshooting. |
| [Special considerations](https://learn.microsoft.com/en-us/azure/horizondb/extensions/concepts-extensions-considerations) | best-practices | 0.64 | Describes special considerations when using certain extensions/modules in HorizonDB. Likely includes product-specific gotchas and constraints (e.g., unsupported patterns, performance or maintenance impacts) that go beyond generic PostgreSQL knowledge. |
| [Overview](https://learn.microsoft.com/en-us/azure/horizondb/network/how-to-network) | configuration | 0.63 | Networking configuration article likely includes specific connectivity modes, options, and HorizonDB-specific parameters for public and private access. |
| [High availability](https://learn.microsoft.com/en-us/azure/horizondb/high-availability/concepts-high-availability-failover) | architecture-patterns | 0.62 | Describes HorizonDB-specific HA architecture, zone redundancy, and failover behavior, which are product-specific design patterns and trade-offs. |
| [Business continuity](https://learn.microsoft.com/en-us/azure/horizondb/backup-restore/concepts-business-continuity) | decision-making | 0.60 | Business continuity overview for a specific service typically discusses which features to use in which failure scenarios, guiding technology and configuration choices. |
| [Tutorial - Build a semantic search application](https://learn.microsoft.com/en-us/azure/horizondb/ai/build-semantic-search-app) | deployment | 0.60 | Hands-on tutorial for semantic search with DiskANN and reranking; likely contains concrete HorizonDB-specific steps, index creation, and pipeline configuration beyond generic LLM knowledge. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Parameters](https://learn.microsoft.com/en-us/azure/horizondb/parameters/concepts-parameters) | 0.50 | Conceptual description of parameters and parameter groups; summary points to another page for actual values. |
| [Scale compute](https://learn.microsoft.com/en-us/azure/horizondb/configure-maintain/how-to-scale-compute) | 0.50 | Step-by-step scaling instructions and mention of near-zero downtime; likely operational guidance but not detailed limits or parameter tables. |
| [Use pg_partman](https://learn.microsoft.com/en-us/azure/horizondb/configure-maintain/how-to-use-pg-partman) | 0.48 | Tutorial on enabling and using pg_partman to partition tables. While useful, it’s mainly step-by-step usage and performance concepts rather than HorizonDB-specific configuration tables or limits. |
| [Create extensions](https://learn.microsoft.com/en-us/azure/horizondb/extensions/how-to-create-extensions) | 0.45 | How-to guide for creating extensions; mostly procedural steps and generic SQL CREATE EXTENSION usage, with no detailed parameter tables or quotas beyond the allow list already covered elsewhere. |
| [Drop extensions](https://learn.microsoft.com/en-us/azure/horizondb/extensions/how-to-drop-extensions) | 0.45 | How-to guide for dropping extensions; mostly generic SQL and portal steps, not deep expert configuration or limits. |
| [Update extensions](https://learn.microsoft.com/en-us/azure/horizondb/extensions/how-to-update-extensions) | 0.45 | How-to guide for updating extensions; likely procedural and generic, without detailed product-specific configuration tables or limits. |
| [View installed extensions](https://learn.microsoft.com/en-us/azure/horizondb/extensions/how-to-view-installed-extensions) | 0.42 | Describes how to view installed extensions and versions; primarily operational steps, not detailed configuration parameters or quotas. |
| [Configure GitHub Copilot](https://learn.microsoft.com/en-us/azure/horizondb/development/vs-code-extension/vs-code-github-copilot) | 0.40 | Quickstart for GitHub Copilot integration; appears focused on basic usage rather than detailed configuration parameters or constraints. |
| [Connect with Java](https://learn.microsoft.com/en-us/azure/horizondb/connectivity/connect-java) | 0.40 | Java/JDBC quickstart and REST API usage are tutorial-style; no indication of detailed parameter constraints or limits beyond generic usage. |
| [Connect with Python](https://learn.microsoft.com/en-us/azure/horizondb/connectivity/connect-python) | 0.40 | Python quickstart shows basic connection and CRUD; uses standard PostgreSQL authentication without HorizonDB-specific configuration tables. |
| [Connection endpoints](https://learn.microsoft.com/en-us/azure/horizondb/connectivity/concepts-connection-endpoints) | 0.40 | Describes endpoint concepts and where to find them; summary does not indicate detailed configuration parameters or limits. |
| [Create and manage parameter groups](https://learn.microsoft.com/en-us/azure/horizondb/parameters/configure-parameter-groups-portal) | 0.40 | Portal how-to for creating and assigning parameter groups; likely procedural without listing all parameters and their allowed values. |
| [Overview](https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-agents) | 0.40 | High-level explanation of AI agents and why databases matter; appears conceptual without detailed configuration, limits, or product-specific patterns. |
| [Overview](https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-overview) | 0.40 | High-level overview of AI capabilities; mostly conceptual and marketing-style, without detailed configuration tables or error mappings. |
| [Overview](https://learn.microsoft.com/en-us/azure/horizondb/configure-maintain/concepts-compute-replicas) | 0.40 | Conceptual explanation of compute nodes and scaling dimensions; summary does not show numeric thresholds or configuration tables. |
| [Parameter groups](https://learn.microsoft.com/en-us/azure/horizondb/parameters/concepts-parameter-groups) | 0.40 | Explains what parameter groups are and when to use them; no explicit indication of detailed parameter tables or numeric ranges. |
| [Quickstart](https://learn.microsoft.com/en-us/azure/horizondb/extensions/quickstart-azure-storage-extension) | 0.40 | Quickstart examples for Azure Storage extension are tutorial-style usage, not a parameter/limits reference. Likely generic code samples and steps rather than expert configuration tables or quotas. |
| [Samples](https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-samples) | 0.40 | Appears to be a catalog of use cases and sample apps; likely more marketing/overview than detailed technical configuration or limits. |
| [Quickstart](https://learn.microsoft.com/en-us/azure/horizondb/development/vs-code-extension/vs-code-connect) | 0.35 | Quickstart for connecting and running queries in VS Code; likely step-by-step usage without deep product-specific configuration or limits. |
| [Connection libraries](https://learn.microsoft.com/en-us/azure/horizondb/connectivity/concepts-connection-libraries) | 0.30 | Lists libraries and drivers; likely a compatibility list without deep configuration tables or product-specific patterns. |
| [Create a HorizonDB cluster](https://learn.microsoft.com/en-us/azure/horizondb/configure-maintain/quickstart-create-cluster) | 0.30 | Quickstart for creating a cluster; primarily step-by-step portal/ARM usage, not detailed configuration matrices or limits. |
| [Extensions and modules](https://learn.microsoft.com/en-us/azure/horizondb/extensions/concepts-extensions) | 0.30 | Conceptual overview of extensions and modules; no detailed configuration tables, limits, or product-specific parameters beyond generic PostgreSQL extension concepts. |
| [Graph data capabilities with Apache AGE](https://learn.microsoft.com/en-us/azure/horizondb/graph/age-overview) | 0.30 | Overview of Apache AGE capabilities; summary suggests conceptual description without detailed performance settings, limits, or configuration tables. |
| [Overview](https://learn.microsoft.com/en-us/azure/horizondb/development/vs-code-extension/vs-code-overview) | 0.30 | VS Code extension overview; summary suggests conceptual description of capabilities without detailed configuration tables or constraints. |
| [Release notes for Azure HorizonDB](https://learn.microsoft.com/en-us/azure/horizondb/release-notes/release-notes) | 0.30 | Release notes list features and changes but not organized as limits, configuration tables, or troubleshooting mappings. |
| [Reset local administrator password](https://learn.microsoft.com/en-us/azure/horizondb/security/security-reset-admin-password) | 0.30 | Described as step-by-step password reset; likely a basic portal or CLI walkthrough without product-unique parameters or security roles. |
| [Version policy](https://learn.microsoft.com/en-us/azure/horizondb/overview/version-policy) | 0.30 | Versioning policy is likely conceptual (support windows, upgrade cadence) without numeric limits or detailed configuration parameters. |
| [Connect and query](https://learn.microsoft.com/en-us/azure/horizondb/connectivity/how-to-connect-query-guide) | 0.20 | Navigation page linking to quickstarts; conceptual description of endpoints and compatibility, not detailed expert configuration. |
| [What is Azure HorizonDB?](https://learn.microsoft.com/en-us/azure/horizondb/overview/overview) | 0.20 | High-level product overview without numeric limits, configuration tables, or detailed patterns; mostly conceptual and marketing-style description. |
