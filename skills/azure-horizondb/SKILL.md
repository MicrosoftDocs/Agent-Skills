---
name: azure-horizondb
description: Expert knowledge for Azure Horizondb development including troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. Use when building vector/hybrid search, pgvector/AGE graphs, AI pipelines, HA clusters, or semantic search apps, and other Azure Horizondb related development tasks. Not for Azure Cosmos DB (use azure-cosmos-db), Azure SQL Database (use azure-sql-database), Azure Table Storage (use azure-table-storage), Azure Blob Storage (use azure-blob-storage).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-20"
  generator: "docs2skills/1.0.0"
---
# Azure Horizondb Skill

This skill provides expert guidance for Azure Horizondb. Covers troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Troubleshooting | L37-L43 | Diagnosing and fixing HorizonDB issues: extension management errors, TLS/SSL connection failures, and transaction ID wraparound detection and resolution. |
| Best Practices | L44-L56 | Best practices for data prep, vector/hybrid search, pgvector and Apache AGE tuning, Query Store config/usage, autovacuum tuning, and planned failover in Azure HorizonDB. |
| Decision Making | L57-L63 | Guidance on choosing vector indexes, planning HorizonDB disaster recovery/backup strategies, and optimizing costs with reserved capacity options and management. |
| Architecture & Design Patterns | L64-L72 | Patterns for building HorizonDB apps: graph-augmented RAG, hybrid BM25+vector search, durable SQL workflows, AI pipelines for AGE graphs, and HA/failover architectures. |
| Limits & Quotas | L73-L81 | Maintenance windows, reader node limits, quota increase requests, and how HorizonDB compute SKUs affect limits and PostgreSQL defaults |
| Security | L82-L100 | Securing HorizonDB: auth (SCRAM, Entra, users/roles), TLS/SSL, data-at-rest encryption, managed identities, deletion protection, and overall security best practices. |
| Configuration | L101-L164 | Configuring HorizonDB clusters: AI calls, backups/restore, networking/firewalls, extensions, logging/metrics, and detailed PostgreSQL parameter tuning (performance, WAL, replication). |
| Integrations & Coding Patterns | L165-L183 | Patterns and SQL functions for integrating HorizonDB with AI tools (LangChain, orchestration), vector/BM25 search, embeddings, ranking, knowledge graphs, and Azure Storage data pipelines. |
| Deployment | L184-L190 | Guides for deploying HorizonDB: building a semantic search app, migrating PostgreSQL/Oracle via DMS, and dumping/restoring PostgreSQL data into HorizonDB. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Resolve common HorizonDB extension management errors | https://learn.microsoft.com/en-us/azure/horizondb/extensions/errors-extensions |
| Troubleshoot TLS connection failures in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/security/security-tls-troubleshoot |
| Diagnose and resolve transaction ID wraparound in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/troubleshoot/how-to-prevent-resolve-wraparound |

### Best Practices
| Topic | URL |
|-------|-----|
| Prepare data for AI apps and agents in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-data-preparation |
| Design vector and hybrid search strategies in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-search-overview |
| Optimize pgvector performance in Azure HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/optimize-pgvector-performance |
| Apply HorizonDB-specific extension usage guidelines | https://learn.microsoft.com/en-us/azure/horizondb/extensions/concepts-extensions-considerations |
| Apply Apache AGE performance best practices in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/graph/age-performance |
| Perform planned failover operations in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/high-availability/how-to-perform-failover |
| Best practices for HorizonDB Query Store configuration | https://learn.microsoft.com/en-us/azure/horizondb/monitor/concepts-query-store-best-practices |
| Apply Query Store usage scenarios in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/monitor/concepts-query-store-scenarios |
| Monitor and tune autovacuum in Azure HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/troubleshoot/how-to-autovacuum-monitor-tune |

### Decision Making
| Topic | URL |
|-------|-----|
| Select the right vector index for HorizonDB workloads | https://learn.microsoft.com/en-us/azure/horizondb/ai/vector-index-selection-guide |
| Plan business continuity strategies with HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/backup-restore/concepts-business-continuity |
| Choose and manage Azure HorizonDB reserved capacity | https://learn.microsoft.com/en-us/azure/horizondb/configure-maintain/concepts-reserved-pricing |

### Architecture & Design Patterns
| Topic | URL |
|-------|-----|
| Implement graph-augmented RAG with HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/graph-rag |
| Design hybrid BM25 and vector search in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/hybrid-search |
| Design durable SQL workflows with pg_durable in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/development/durable-functions |
| Design AI pipelines to construct AGE knowledge graphs | https://learn.microsoft.com/en-us/azure/horizondb/graph/knowledge-graph-ai-pipelines |
| High availability and failover architecture in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/high-availability/concepts-high-availability-failover |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Understand HorizonDB scheduled maintenance windows | https://learn.microsoft.com/en-us/azure/horizondb/configure-maintain/concepts-maintenance |
| Manage reader node limits in Azure HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/configure-maintain/how-to-add-remove-replica |
| Request HorizonDB quota and limit increases | https://learn.microsoft.com/en-us/azure/horizondb/configure-maintain/how-to-request-quota-increase |
| Compare compute SKU limits for Azure HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/overview/limits-in-azure-horizondb |
| Review SKU-dependent PostgreSQL defaults in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-sku-dependent |

### Security
| Topic | URL |
|-------|-----|
| Enable deletion protection for HorizonDB clusters | https://learn.microsoft.com/en-us/azure/horizondb/configure-maintain/how-to-enable-deletion-protection |
| Configure authentication parameters in Azure HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-connections-authentication-authentication |
| Manage SSL configuration parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-connections-authentication-ssl |
| Manage access control and roles in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/security/security-access-control |
| Configure data-at-rest encryption keys in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/security/security-configure-data-encryption |
| Configure SCRAM authentication for Azure HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/security/security-connect-scram |
| Understand data-at-rest encryption in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/security/security-data-encryption |
| Create and manage HorizonDB database users | https://learn.microsoft.com/en-us/azure/horizondb/security/security-manage-database-users |
| Understand Microsoft Entra auth model for HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/security/security-microsoft-entra-authentication |
| Configure Microsoft Entra authentication for HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/security/security-microsoft-entra-how-to-configure |
| Apply security best practices to HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/security/security-overview |
| TLS requirements and configuration for HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/security/security-tls |
| Configure TLS client connections to Azure HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/security/security-tls-how-to-connect |
| Update Java client trusted roots for HorizonDB TLS | https://learn.microsoft.com/en-us/azure/horizondb/security/security-update-trusted-root-java |
| Use user-assigned managed identities with HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/security/security-user-assigned-managed-identities |

### Configuration
| Topic | URL |
|-------|-----|
| Configure Azure API Management for HorizonDB azure_ai calls | https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-api-management |
| Configure AI Model Management (AIMM) in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-model-management |
| Migrate legacy azure_ai calls to the ai schema | https://learn.microsoft.com/en-us/azure/horizondb/ai/migrate-ai-schema |
| Configure DiskANN vector indexes in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/vector-index-diskann |
| Configure automated backups and retention in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/backup-restore/concepts-backup-restore |
| Perform point-in-time restore for HorizonDB clusters | https://learn.microsoft.com/en-us/azure/horizondb/backup-restore/how-to-restore-custom-restore-point |
| Geo-restore HorizonDB clusters to paired regions | https://learn.microsoft.com/en-us/azure/horizondb/backup-restore/how-to-restore-paired-region |
| Compare HorizonDB extensions by PostgreSQL engine | https://learn.microsoft.com/en-us/azure/horizondb/extensions/concepts-extensions-by-engine |
| Review available HorizonDB extensions by name | https://learn.microsoft.com/en-us/azure/horizondb/extensions/concepts-extensions-versions |
| Manage HorizonDB extension allow lists | https://learn.microsoft.com/en-us/azure/horizondb/extensions/how-to-allow-extensions |
| Configure Azure Storage extension for HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/extensions/how-to-configure-azure-storage-extension |
| Configure shared_preload_libraries in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/extensions/how-to-load-libraries |
| Enable and configure high availability for HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/high-availability/how-to-configure-high-availability |
| Configure HorizonDB logging and Log Analytics tables | https://learn.microsoft.com/en-us/azure/horizondb/monitor/concepts-logging |
| Configure and interpret HorizonDB monitoring metrics | https://learn.microsoft.com/en-us/azure/horizondb/monitor/concepts-monitoring |
| Configure and use Query Store in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/monitor/concepts-query-store |
| Send HorizonDB logs to Log Analytics and query them | https://learn.microsoft.com/en-us/azure/horizondb/monitor/how-to-configure-and-access-logs |
| Set up Private Link endpoints for HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/network/concepts-network-private-link |
| Configure public access networking for HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/network/concepts-network-public |
| Configure networking settings for Azure HorizonDB clusters | https://learn.microsoft.com/en-us/azure/horizondb/network/how-to-network |
| Add public firewall rules for HorizonDB clusters | https://learn.microsoft.com/en-us/azure/horizondb/network/how-to-network-cluster-public-access-add-firewall |
| Delete public firewall rules in Azure HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/network/how-to-network-cluster-public-access-delete-firewall |
| List existing firewall rules for HorizonDB clusters | https://learn.microsoft.com/en-us/azure/horizondb/network/how-to-network-cluster-public-access-list-firewall |
| Update HorizonDB firewall rule IP ranges and metadata | https://learn.microsoft.com/en-us/azure/horizondb/network/how-to-network-cluster-public-access-update-firewall |
| View and filter HorizonDB parameter configurations | https://learn.microsoft.com/en-us/azure/horizondb/parameters/how-to-parameters-list-and-filter |
| Configure autovacuum parameters in Azure HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-autovacuum |
| Configure other client connection defaults in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-client-connection-defaults-defaults |
| Set client locale and formatting defaults in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-client-connection-defaults-locale-formatting |
| Manage shared library preloading parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-client-connection-defaults-shared-library-preload |
| Tune client statement behavior parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-client-connection-defaults-statement-behavior |
| Adjust connection settings parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-connections-authentication-connection-settings |
| Configure TCP settings parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-connections-authentication-tcp-settings |
| Use customized options parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-customized-options |
| Configure error handling parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-error-handling |
| Tune intelligent performance parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-intelligent-tuning |
| Manage lock management parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-lock-management |
| Configure metrics collection parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-metrics |
| Set preset options parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-preset-options |
| Configure genetic query optimizer parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-query-tuning-genetic-query-optimizer |
| Set planner cost constants for HorizonDB queries | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-query-tuning-planner-cost-constants |
| Configure planner method options in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-query-tuning-planner-method-configuration |
| Adjust planner options query tuning parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-query-tuning-planner-options |
| Configure replication sending server parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-replication-sending-servers |
| Manage standby server replication parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-replication-standby-servers |
| Configure subscriber replication parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-replication-subscribers |
| Configure HorizonDB logging content parameters | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-reporting-logging-what-log |
| Configure HorizonDB logging frequency parameters | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-reporting-logging-when-log |
| Configure HorizonDB log destination parameters | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-reporting-logging-where-log |
| Tune asynchronous resource usage in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-resource-usage-asynchronous-behavior |
| Configure cost-based vacuum delay in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-resource-usage-cost-based-vacuum-delay |
| Configure disk usage parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-resource-usage-disk |
| Configure memory usage parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-resource-usage-memory |
| Configure cumulative query and index stats in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-statistics-cumulative-query-index-statistics |
| Configure monitoring statistics parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-statistics-monitoring |
| Configure client and platform compatibility parameters | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-version-platform-compatibility-platforms-clients |
| Configure previous PostgreSQL version compatibility | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-version-platform-compatibility-postgresql-versions |
| Configure WAL archiving parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-write-ahead-log-archiving |
| Configure WAL checkpoint behavior in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-write-ahead-log-checkpoints |
| Configure WAL recovery parameters in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-write-ahead-log-recovery |
| Configure general WAL settings in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/parameters/parameters-write-ahead-log-settings |

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Integrate HorizonDB with AI orchestration frameworks | https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-frameworks |
| Use azure_ai SQL functions for GenAI in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-functions |
| Implement AI data pipelines with azure_ai in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-pipelines |
| Run vector and hybrid search with ai.search in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/ai-search |
| Build a knowledge graph from text with AGE and AI | https://learn.microsoft.com/en-us/azure/horizondb/ai/build-knowledge-graph |
| Develop HorizonDB AI apps using LangChain | https://learn.microsoft.com/en-us/azure/horizondb/ai/develop-with-langchain |
| Configure BM25 full-text search with pg_textsearch | https://learn.microsoft.com/en-us/azure/horizondb/ai/full-text-search |
| Generate vector embeddings using ai.embed in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/generate-vector-embeddings |
| Maintain legacy AI function calls in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/legacy-ai-functions |
| Use ai.rank() for semantic reranking in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/semantic-rank-function |
| Implement pgvector-based semantic search in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/vector-search-pgvector |
| Run DiskANN vector search via SQLAlchemy in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/vector-search-with-python |
| Use Azure Storage extension to move data with HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/extensions/concepts-storage-extension |
| Use Azure Storage extension functions in HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/extensions/reference-azure-storage-extension |
| Build AGE knowledge graphs with HorizonDB AI Pipelines | https://learn.microsoft.com/en-us/azure/horizondb/graph/build-knowledge-graph-ai-pipelines |

### Deployment
| Topic | URL |
|-------|-----|
| Build end-to-end semantic search app on HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/ai/build-semantic-search-app |
| Dump and restore PostgreSQL databases to HorizonDB | https://learn.microsoft.com/en-us/azure/horizondb/migrate/how-to-migrate-dump-restore |
| Migrate Oracle data to Azure HorizonDB using DMS | https://learn.microsoft.com/en-us/azure/horizondb/migrate/how-to-migrate-oracle-to-horizondb |
| Migrate PostgreSQL workloads to Azure HorizonDB using DMS | https://learn.microsoft.com/en-us/azure/horizondb/migrate/how-to-migrate-postgresql-using-database-migration-service |