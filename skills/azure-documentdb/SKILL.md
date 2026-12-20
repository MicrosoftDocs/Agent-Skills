---
name: azure-documentdb
description: Expert knowledge for Azure DocumentDB development including troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. Use when using MongoDB APIs, search/vector indexes, Data API, change streams, or Spark with Azure DocumentDB, and other Azure DocumentDB related development tasks. Not for Azure Cosmos DB (use azure-cosmos-db), Azure Table Storage (use azure-table-storage), Azure SQL Database (use azure-sql-database), Azure SQL Managed Instance (use azure-sql-managed-instance).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-20"
  generator: "docs2skills/1.0.0"
---
# Azure DocumentDB Skill

This skill provides expert guidance for Azure DocumentDB. Covers troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Troubleshooting | L37-L46 | Diagnosing and fixing DocumentDB issues: CMK encryption, query performance (explain), connectivity and migration networking, replication problems, and Apache Spark integration errors. |
| Best Practices | L47-L59 | Indexing, replication, HA, and performance tuning for DocumentDB: background/ordered indexes, cross-region setup, Spark integration, query optimization, and MongoDB migration best practices. |
| Decision Making | L60-L82 | Guides for choosing Azure DocumentDB vs other MongoDB services, planning and executing migrations, cross-region failover, pricing trade-offs, and selecting vector index/search and Spark options. |
| Architecture & Design Patterns | L83-L92 | Patterns for scaling, HA/DR, sharding, multi‑cloud setups, and building Go/TypeScript AI agents (including autonomous travel) on Azure DocumentDB. |
| Limits & Quotas | L93-L107 | Limits, quotas, and configuration constraints for DocumentDB: storage/compute tiers, free tier caps, indexing/text index limits, document size/batch limits, cluster/service boundaries, and feature rollout info. |
| Security | L108-L120 | Securing DocumentDB clusters: encryption at rest, customer-managed keys, RBAC/native users, Entra ID auth, firewall rules, Private Link, and public network access controls. |
| Configuration | L121-L142 | Configuring DocumentDB behavior: MongoDB compatibility, search/vector/geospatial, change streams, HA/replicas, metrics/alerts/monitoring, backups, MCP toolkit, and OpenTelemetry. |
| Integrations & Coding Patterns | L143-L184 | Patterns for connecting apps/tools to DocumentDB, using its Data API, search (BM25, fuzzy, vector, phrase), RAG integrations, and building inventory/web APIs across multiple languages. |
| Deployment | L185-L191 | Guides for deploying and upgrading Azure DocumentDB clusters, including MongoDB version upgrades, near-instant small-tier provisioning, and Bicep/Terraform deployment templates. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Troubleshoot CMK encryption issues in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-database-encryption-troubleshoot |
| Diagnose query performance using explain() in DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-read-explain-output |
| Troubleshoot Azure DocumentDB connectivity and service errors | https://learn.microsoft.com/en-us/azure/documentdb/troubleshoot-common-issues |
| Diagnose network connectivity issues in Azure DocumentDB migrations | https://learn.microsoft.com/en-us/azure/documentdb/troubleshoot-connectivity |
| Troubleshoot Azure DocumentDB replication issues | https://learn.microsoft.com/en-us/azure/documentdb/troubleshoot-replication |
| Troubleshoot Apache Spark integrations with Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/troubleshoot-spark |

### Best Practices
| Topic | URL |
|-------|-----|
| Use background indexing safely in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/background-indexing |
| Apply cross-region replication best practices in DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/cross-region-replication |
| Implement HA and cross-region replication best practices | https://learn.microsoft.com/en-us/azure/documentdb/high-availability-replication-best-practices |
| Apply indexing best practices for Azure DocumentDB collections | https://learn.microsoft.com/en-us/azure/documentdb/how-to-create-indexes |
| Explore practical indexing scenarios in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-index |
| Migrate safely to ordered indexes in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-migrate-ordered-indexes |
| Parallelize reads of unsharded Azure DocumentDB collections with Spark | https://learn.microsoft.com/en-us/azure/documentdb/how-to-parallelize-reads-with-spark |
| Optimize Azure DocumentDB queries with Index Advisor | https://learn.microsoft.com/en-us/azure/documentdb/index-advisor |
| Optimize Apache Spark batch workloads for Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/spark-best-practices |

### Decision Making
| Topic | URL |
|-------|-----|
| Choose Azure first-party services for MongoDB workloads | https://learn.microsoft.com/en-us/azure/documentdb/azure-mongo-first-party |
| Plan migration from other MongoDB-compatible services | https://learn.microsoft.com/en-us/azure/documentdb/compare-amazon-documentdb |
| Decide between Azure DocumentDB and MongoDB Atlas | https://learn.microsoft.com/en-us/azure/documentdb/compare-mongodb-atlas |
| Choose cross-region failover modes in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/failover-modes |
| Assess MongoDB migration readiness to Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-assess-plan-migration-readiness |
| Evaluate MongoDB compatibility in managed services | https://learn.microsoft.com/en-us/azure/documentdb/managed-service-compatibility |
| Evaluate and migrate from Amazon DocumentDB to Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/migrate-amazon-documentdb |
| Plan migration from MongoDB Atlas to Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/migrate-from-mongodb-atlas |
| Select approaches to migrate or copy Azure DocumentDB clusters | https://learn.microsoft.com/en-us/azure/documentdb/migrate-or-copy-cluster |
| Decide and plan migration from self-hosted MongoDB to Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/migrate-self-hosted-mongodb |
| Choose and plan MongoDB to Azure DocumentDB migrations | https://learn.microsoft.com/en-us/azure/documentdb/migration-options |
| Select connectivity scenarios for Azure DocumentDB migrations | https://learn.microsoft.com/en-us/azure/documentdb/migration-scenarios |
| Understand Azure DocumentDB pricing and cost trade-offs | https://learn.microsoft.com/en-us/azure/documentdb/pricing-explained |
| Evaluate vector search algorithms with .NET | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-dotnet-select-algorithm |
| Compare vector index options in Go on DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-go-select-algorithm |
| Choose optimal vector index algorithm in DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-java-select-algorithm |
| Choose vector index algorithms using TypeScript | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-nodejs-select-algorithm |
| Select optimal vector index and similarity in Python | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-python-select-algorithm |
| Choose and configure Apache Spark platforms for Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/spark |

### Architecture & Design Patterns
| Topic | URL |
|-------|-----|
| Apply autoscale behavior for Azure DocumentDB workloads | https://learn.microsoft.com/en-us/azure/documentdb/autoscale |
| Design multi-cloud architectures with Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/multi-cloud |
| Design sharding strategy for Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/partitioning |
| Implement Go-based AI agents with DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-agent-go |
| Build TypeScript AI agents with DocumentDB vector search | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-agent-nodejs |
| Design an autonomous travel agent with DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/tutorial-ai-agent |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Review key limits and facts for Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/at-a-glance |
| Use supported compute and storage configurations in DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/compute-storage |
| Use supported compute and storage configurations in DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/compute-storage |
| Understand Azure DocumentDB Free Tier limits and features | https://learn.microsoft.com/en-us/azure/documentdb/free-tier |
| Configure Premium SSD v2 performance for DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/high-performance-storage |
| Configure text indexes and understand their limits in DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-create-text-index |
| Enable diagnostic logs for Azure DocumentDB with tier constraints | https://learn.microsoft.com/en-us/azure/documentdb/how-to-monitor-diagnostics-logs |
| Indexing behavior and constraints in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/indexing |
| Service limits and quotas for Azure DocumentDB clusters | https://learn.microsoft.com/en-us/azure/documentdb/limitations |
| Document size and batch write limits in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/max-document-size |
| Track Azure DocumentDB feature releases and previews | https://learn.microsoft.com/en-us/azure/documentdb/release-notes |

### Security
| Topic | URL |
|-------|-----|
| Understand encryption at rest for Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/database-encryption-at-rest |
| Configure Azure DocumentDB firewall access rules | https://learn.microsoft.com/en-us/azure/documentdb/how-to-configure-firewall |
| Configure custom RBAC roles and native users in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-configure-role-based-access-control |
| Connect to Azure DocumentDB using Microsoft Entra ID RBAC | https://learn.microsoft.com/en-us/azure/documentdb/how-to-connect-role-based-access-control |
| Configure customer-managed encryption keys for Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-data-encryption |
| Secure Azure DocumentDB with Azure Private Link | https://learn.microsoft.com/en-us/azure/documentdb/how-to-private-link |
| Manage public network access to Azure DocumentDB clusters | https://learn.microsoft.com/en-us/azure/documentdb/how-to-public-access |
| Manage secondary native users and privileges in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/secondary-users |
| Secure Azure DocumentDB clusters with data and network protections | https://learn.microsoft.com/en-us/azure/documentdb/security |

### Configuration
| Topic | URL |
|-------|-----|
| Configure OpenTelemetry metrics for DocumentDB on Arc | https://learn.microsoft.com/en-us/azure/documentdb/arc/how-to-monitor |
| Configure and consume change streams in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/change-streams |
| Configure collation for string comparisons in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/collation |
| Select compatible MongoDB drivers for Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/compatibility-drivers |
| Configure MongoDB feature compatibility in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/compatibility-features |
| Use MongoDB query language features on DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/compatibility-query-language |
| Configure custom analyzers for Azure DocumentDB search | https://learn.microsoft.com/en-us/azure/documentdb/full-text-search-custom-analyzers |
| Configure hybrid BM25 and vector search on DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/full-text-search-hybrid |
| Configure and run geospatial queries in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/geospatial-support |
| Configure high availability for Azure DocumentDB clusters | https://learn.microsoft.com/en-us/azure/documentdb/high-availability |
| Configure wildcard indexes for dynamic schemas in DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-create-wildcard-indexes |
| Set up and use DocumentDB replica clusters | https://learn.microsoft.com/en-us/azure/documentdb/how-to-cross-region-replica-portal |
| Configure metric-based alerts for Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-manage-alerts |
| Restore Azure DocumentDB clusters from backups | https://learn.microsoft.com/en-us/azure/documentdb/how-to-restore-cluster |
| Configure and use the Azure DocumentDB MCP Toolkit | https://learn.microsoft.com/en-us/azure/documentdb/mcp-toolkit |
| Monitor Azure DocumentDB metrics and resource usage | https://learn.microsoft.com/en-us/azure/documentdb/monitor-metrics |
| Enable and plan Query from Any Node in DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/query-from-any-node |
| Configure integrated vector store in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/vector-search |

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Integrate LangChain with Azure DocumentDB vector search | https://learn.microsoft.com/en-us/azure/documentdb/build-rag-applications |
| Build Haystack RAG pipelines with Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/build-rag-pipelines |
| Convert Cassandra schemas to Azure DocumentDB with VS Code | https://learn.microsoft.com/en-us/azure/documentdb/cassandra-how-to-schema-conversion-vs-code |
| Use Azure DocumentDB Data API over HTTPS | https://learn.microsoft.com/en-us/azure/documentdb/data-api |
| Configure fuzzy typo-tolerant search in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/full-text-search-fuzzy |
| Implement BM25 keyword search in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/full-text-search-keyword |
| Use phrase and proximity search in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/full-text-search-phrase-proximity |
| Combine structured filters with text search in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/full-text-search-structured |
| Use Azure Cloud Shell to query Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-connect-cloud-shell |
| Connect Azure Databricks Spark to Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-connect-from-databricks |
| Connect Microsoft Fabric Spark to Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-connect-from-fabric |
| Run PySpark in Docker and connect to Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-connect-from-spark-docker |
| Connect Azure Synapse Spark to Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-connect-from-synapse |
| Connect to Azure DocumentDB using MongoDB Shell | https://learn.microsoft.com/en-us/azure/documentdb/how-to-connect-mongo-shell |
| Connect Azure DocumentDB with VisuaLeaf desktop tool | https://learn.microsoft.com/en-us/azure/documentdb/how-to-connect-visualeaf |
| Migrate MongoDB to DocumentDB using native tools | https://learn.microsoft.com/en-us/azure/documentdb/how-to-migrate-native-tools |
| Implement multi-operation transactions in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/how-to-transactions |
| Read and write Azure DocumentDB data with PySpark | https://learn.microsoft.com/en-us/azure/documentdb/how-to-use-apache-spark |
| Persist LangGraph agent state in Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/persist-agent-state |
| Use LlamaIndex vector store with Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/query-knowledge-base |
| Perform vector search with .NET on DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-dotnet-vector-search |
| Implement vector search in Go on DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-go-vector-search |
| Connect Spring Data MongoDB to Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-java-spring-data |
| Use Java for vector search on Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-java-vector-search |
| Connect MongoDB EF Core Provider to Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-mongodb-ef-core |
| Connect Node.js Mongoose apps to Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-nodejs-mongoose |
| Connect Prisma MongoDB connector to Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-nodejs-prisma |
| Use Node.js for vector search on DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-nodejs-vector-search |
| Connect Python Beanie ORM to Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-python-beanie |
| Connect Django MongoDB Backend to Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-python-django |
| Implement vector search in Azure DocumentDB with Python | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-python-vector-search |
| Implement a Spring Data inventory API on Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/tutorial-java-spring-data |
| Build an EF Core inventory API on Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/tutorial-mongodb-ef-core |
| Build a Mongoose-based inventory API on Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/tutorial-nodejs-mongoose |
| Build a Prisma-based inventory API on Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/tutorial-nodejs-prisma |
| Build a MERN web app with Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/tutorial-nodejs-web-app |
| Build Python inventory API with Beanie and Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/tutorial-python-beanie |
| Create a Django inventory API on Azure DocumentDB | https://learn.microsoft.com/en-us/azure/documentdb/tutorial-python-django |

### Deployment
| Topic | URL |
|-------|-----|
| Upgrade Azure DocumentDB clusters to newer MongoDB versions | https://learn.microsoft.com/en-us/azure/documentdb/how-to-upgrade-cluster |
| Use near-instant provisioning for small DocumentDB tiers | https://learn.microsoft.com/en-us/azure/documentdb/near-instant-clusters |
| Deploy Azure DocumentDB clusters with Bicep | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-bicep |
| Deploy Azure DocumentDB clusters using Terraform | https://learn.microsoft.com/en-us/azure/documentdb/quickstart-terraform |