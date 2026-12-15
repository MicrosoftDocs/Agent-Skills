---
name: azure-cognitive-search
description: Expert knowledge for Azure AI Search development including troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. Use when designing indexes/skillsets, vector/semantic search, RRF hybrid RAG, secure access, or ARM/Terraform deploys, and other Azure AI Search related development tasks. Not for Azure Cosmos DB (use azure-cosmos-db), Azure SQL Database (use azure-sql-database), Azure Synapse Analytics (use azure-synapse-analytics), Azure Data Explorer (use azure-data-explorer).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-15"
  generator: "docs2skills/1.0.0"
---
# Azure AI Search Skill

This skill provides expert guidance for Azure AI Search. Covers troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Troubleshooting | L37-L47 | Diagnosing and fixing Azure AI Search indexer, skillset, OData filter, Foundry IQ connectivity/permissions, and storage/metrics issues, including cases with no explicit errors. |
| Best Practices | L48-L72 | Best practices for designing, scaling, securing, and tuning Foundry IQ/Azure AI Search: enrichment pipelines, indexing, vectors, embeddings, relevance, performance, and safe updates. |
| Decision Making | L73-L91 | Guides for planning and migrating Azure AI Search and Foundry IQ: choosing regions, tiers, pricing, capacity, billing plans, SDK/API versions, and semantic/agentic retrieval options. |
| Architecture & Design Patterns | L92-L102 | Patterns for secure, scalable RAG and agentic retrieval: network topologies, Foundry IQ retrieval/vectorization, RRF hybrid scoring, multitenant SaaS, and multi‑region failover. |
| Limits & Quotas | L103-L111 | Limits, quotas, and billing for Azure AI Search: service tier caps, vector index size limits, Foundry resource attachment, and indexer execution/runtime behavior on Serverless and S3 HD. |
| Security | L112-L154 | Securing Foundry IQ/Azure AI Search: RBAC, ACLs, CMK encryption, private endpoints, firewalls, managed identities, API keys, and query-time access control for data sources and indexers. |
| Configuration | L155-L288 | Configuring Azure AI Search/Foundry IQ: indexes, indexers, analyzers, enrichment skillsets, vectorization, semantic ranking, and knowledge sources (SQL, blobs, SharePoint, web, Fabric, OneLake). |
| Integrations & Coding Patterns | L289-L351 | Patterns and APIs for integrating Foundry IQ/Azure AI Search with apps and data: SDK/REST queries, OData filters, vector search, indexers for many data sources, custom skills, agents, and BI tools. |
| Deployment | L352-L360 | Deploying and managing Azure AI Search services via ARM/Bicep/Terraform, scaling or moving them across regions, and deploying a C# Foundry IQ app to Azure Container Apps. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Resolve common indexer errors and warnings | https://learn.microsoft.com/en-us/azure/search/cognitive-search-common-errors-warnings |
| Troubleshoot Azure AI Search skillsets with debug sessions | https://learn.microsoft.com/en-us/azure/search/cognitive-search-how-to-debug-skillset |
| Troubleshoot Foundry IQ indexer issues without errors | https://learn.microsoft.com/en-us/azure/search/search-indexer-troubleshooting |
| Troubleshoot OData collection filter errors in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/search-query-troubleshoot-collection-filters |
| Troubleshoot shared private link resource issues in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/troubleshoot-shared-private-link-resources |
| Troubleshoot SharePoint permission-filtered queries in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/troubleshoot-sharepoint-query-permission-filtering |
| Resolve Foundry IQ storage and metric discrepancies | https://learn.microsoft.com/en-us/azure/search/troubleshoot-storage-metrics |

### Best Practices
| Topic | URL |
|-------|-----|
| Design and troubleshoot AI enrichment pipelines in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/cognitive-search-concept-troubleshooting |
| Scale and manage Azure AI Search custom skills | https://learn.microsoft.com/en-us/azure/search/cognitive-search-custom-skill-scale |
| Understand BM25 relevance scoring in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/index-similarity-and-scoring |
| Model SQL relational data for Foundry IQ indexing | https://learn.microsoft.com/en-us/azure/search/index-sql-relational-data |
| Apply responsible AI best practices to GenAI Prompt skill | https://learn.microsoft.com/en-us/azure/search/responsible-ai-best-practices-genai-prompt-skill |
| Handle changed and deleted blobs in indexers | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-azure-blob-changed-deleted |
| Index large or complex datasets efficiently in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-how-to-large-index |
| Use optimistic concurrency for Foundry IQ resource updates | https://learn.microsoft.com/en-us/azure/search/search-howto-concurrency |
| Update and rebuild Foundry IQ indexes safely | https://learn.microsoft.com/en-us/azure/search/search-howto-reindex |
| Analyze Foundry IQ query and indexing performance | https://learn.microsoft.com/en-us/azure/search/search-performance-analysis |
| Apply performance best practices for Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-performance-tips |
| Optimize relevance and ranking in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-relevance-overview |
| Apply security best practices to Foundry IQ services | https://learn.microsoft.com/en-us/azure/search/search-security-best-practices |
| Rewrite queries using semantic ranker in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/semantic-how-to-query-rewrite |
| Optimize Serverless Azure AI Search compute and storage | https://learn.microsoft.com/en-us/azure/search/serverless-cost-optimization |
| Optimize indexing with Foundry IQ push API in C# | https://learn.microsoft.com/en-us/azure/search/tutorial-optimize-indexing-push-api |
| Chunk large documents for Foundry IQ vector search | https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents |
| Choose vector compression and optimization strategies in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-configure-compression-storage |
| Apply embedding model migration best practices in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-migrate-embedding-models |
| Truncate text-embedding-3 dimensions using MRL compression | https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-truncate-dimensions |
| Tune vector relevance and ranking in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/vector-search-ranking |

### Decision Making
| Topic | URL |
|-------|-----|
| Select billing plan for agentic retrieval in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-enable-disable |
| Migrate agentic retrieval code between Foundry IQ API versions | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-migrate |
| Migrate from deprecated Azure AI Search skills | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-deprecated |
| Choose between topic and entity graphs in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/knowledge-graph-features-overview |
| Migrate Foundry IQ REST API clients to newer versions | https://learn.microsoft.com/en-us/azure/search/search-api-migration |
| Estimate Azure AI Search capacity for queries and indexing | https://learn.microsoft.com/en-us/azure/search/search-capacity-planning |
| Create Azure AI Search service and choose tier | https://learn.microsoft.com/en-us/azure/search/search-create-service-portal |
| Choose and upgrade Foundry IQ management SDK libraries | https://learn.microsoft.com/en-us/azure/search/search-dotnet-mgmt-sdk-migration |
| Migrate Azure AI Search .NET apps to SDK v11 | https://learn.microsoft.com/en-us/azure/search/search-dotnet-sdk-migration-version-11 |
| Plan Azure AI Search deployments in high-demand regions | https://learn.microsoft.com/en-us/azure/search/search-region-capacity |
| Select Azure AI Search regions and feature availability | https://learn.microsoft.com/en-us/azure/search/search-region-support |
| Plan and manage Azure AI Search service costs | https://learn.microsoft.com/en-us/azure/search/search-sku-manage-costs |
| Choose Azure AI Search pricing model and tier | https://learn.microsoft.com/en-us/azure/search/search-sku-tier |
| Migrate semantic ranking code between API versions | https://learn.microsoft.com/en-us/azure/search/semantic-code-migration |
| Choose semantic ranker free vs standard plans | https://learn.microsoft.com/en-us/azure/search/semantic-how-to-enable-disable |

### Architecture & Design Patterns
| Topic | URL |
|-------|-----|
| Design secure network topologies for agentic retrieval | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-network-security |
| Apply agentic retrieval patterns in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-overview |
| Use RRF hybrid scoring in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking |
| Design RAG solutions with Foundry IQ retrieval | https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview |
| Implement multitenant SaaS patterns with Azure AI Search | https://learn.microsoft.com/en-us/azure/search/search-modeling-multitenant-saas-applications |
| Design multi-region Azure AI Search deployments and failover | https://learn.microsoft.com/en-us/azure/search/search-multi-region |
| Understand integrated vectorization in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/vector-search-integrated-vectorization |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Attach Foundry resource to skillset for billing | https://learn.microsoft.com/en-us/azure/search/cognitive-search-attach-cognitive-services |
| Run and reset Foundry IQ indexers and understand execution behavior | https://learn.microsoft.com/en-us/azure/search/search-howto-run-reset-indexers |
| Indexer execution model and runtime quotas on Serverless and S3 HD | https://learn.microsoft.com/en-us/azure/search/search-indexer-high-density-serverless-overview |
| Service limits and quotas by Azure AI Search tier | https://learn.microsoft.com/en-us/azure/search/search-limits-quotas-capacity |
| Understand vector index size limits and quotas in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/vector-search-index-size |

### Security
| Topic | URL |
|-------|-----|
| Use built-in Azure Policy definitions for Azure AI Search | https://learn.microsoft.com/en-us/azure/search/policy-reference |
| Configure Blob RBAC scopes for Foundry IQ indexers | https://learn.microsoft.com/en-us/azure/search/search-blob-indexer-role-based-access |
| Implement document-level access control in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview |
| Configure keyless RBAC access to Azure AI Search | https://learn.microsoft.com/en-us/azure/search/search-get-started-rbac |
| Route Foundry IQ model calls through Azure API Management | https://learn.microsoft.com/en-us/azure/search/search-how-to-configure-azure-openai-api-management |
| Index customer-encrypted blobs with Foundry IQ indexers | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-azure-blob-encrypted |
| Enable SQL Managed Instance access for indexers | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-sql-managed-instance |
| Access Azure SQL Managed Instance from Foundry IQ indexers | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-sql-managed-instance-with-managed-identity |
| Secure indexer connections to SQL Server on VMs | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-sql-server |
| Configure managed identities for Foundry IQ outbound connections | https://learn.microsoft.com/en-us/azure/search/search-how-to-managed-identities |
| Use Easy Auth for secure indexer access to Azure Functions | https://learn.microsoft.com/en-us/azure/search/search-howto-managed-identities-azure-functions |
| Configure Cosmos DB indexer connections using managed identity | https://learn.microsoft.com/en-us/azure/search/search-howto-managed-identities-cosmos-db |
| Connect Foundry IQ indexers to Azure SQL via managed identity | https://learn.microsoft.com/en-us/azure/search/search-howto-managed-identities-sql |
| Connect Foundry IQ indexers to Azure Storage with managed identity | https://learn.microsoft.com/en-us/azure/search/search-howto-managed-identities-storage |
| Index document ACLs and RBAC metadata via push REST API | https://learn.microsoft.com/en-us/azure/search/search-index-access-control-lists-and-rbac-push-api |
| Ingest ADLS Gen2 ACL and RBAC metadata into Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-indexer-access-control-lists-and-role-based-access |
| Connect to SQL Managed Instance via private endpoint from Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-indexer-how-to-access-private-sql |
| Configure firewall rules for Foundry IQ indexer outbound access | https://learn.microsoft.com/en-us/azure/search/search-indexer-howto-access-ip-restricted |
| Use shared private links for secure indexer data access | https://learn.microsoft.com/en-us/azure/search/search-indexer-howto-access-private |
| Enable trusted service exception for ADLS access from indexers | https://learn.microsoft.com/en-us/azure/search/search-indexer-howto-access-trusted-service-exception |
| Preserve OneLake permissions in Foundry IQ indexing | https://learn.microsoft.com/en-us/azure/search/search-indexer-onelake-permissions |
| Secure indexer outbound access to protected Azure resources | https://learn.microsoft.com/en-us/azure/search/search-indexer-securing-resources |
| Ingest Microsoft Purview sensitivity labels with Foundry IQ indexers | https://learn.microsoft.com/en-us/azure/search/search-indexer-sensitivity-labels |
| Ingest SharePoint ACLs with Foundry IQ indexers | https://learn.microsoft.com/en-us/azure/search/search-indexer-sharepoint-access-control-lists |
| Configure query-time ACL and RBAC enforcement in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-query-access-control-rbac-enforcement |
| Enforce Purview sensitivity labels at query time in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-query-sensitivity-labels |
| Manage and use API keys for Foundry IQ authentication | https://learn.microsoft.com/en-us/azure/search/search-security-api-keys |
| Enable RBAC for Foundry IQ data plane operations | https://learn.microsoft.com/en-us/azure/search/search-security-enable-roles |
| Retrieve Foundry IQ encryption key details from Key Vault | https://learn.microsoft.com/en-us/azure/search/search-security-get-encryption-keys |
| Configure customer-managed encryption keys for Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-security-manage-encryption-keys |
| Set up cross-tenant CMK encryption for Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-security-managed-encryption-cross-tenant |
| Add Foundry IQ services to network security perimeters | https://learn.microsoft.com/en-us/azure/search/search-security-network-security-perimeter |
| Assign Azure roles for Foundry IQ administration and queries | https://learn.microsoft.com/en-us/azure/search/search-security-rbac |
| Configure client apps for keyless RBAC access to Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-security-rbac-client-code |
| Apply security filter pattern for document-level search trimming | https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search |
| Use Azure Policy compliance controls for Azure AI Search | https://learn.microsoft.com/en-us/azure/search/security-controls-policy |
| Configure IP firewall and trusted services for Foundry IQ | https://learn.microsoft.com/en-us/azure/search/service-configure-firewall |
| Create private endpoints for secure Foundry IQ access | https://learn.microsoft.com/en-us/azure/search/service-create-private-endpoint |
| Index ADLS Gen2 ACL and RBAC metadata in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/tutorial-adls-gen2-indexer-acls |

### Configuration
| Topic | URL |
|-------|-----|
| Configure Azure SQL knowledge sources for agentic retrieval | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-azure-sql |
| Configure blob knowledge sources for agentic retrieval | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-blob |
| Create and query entity graphs in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-entity-graph |
| Create Fabric Data Agent knowledge sources in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-fabric-data-agent |
| Create Fabric Ontology knowledge sources in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-fabric-ontology |
| Create file-based knowledge sources in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-file |
| Configure MCP Server knowledge sources for agentic retrieval | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-mcp-server |
| Create indexed OneLake knowledge sources via REST | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-onelake |
| Create search index knowledge sources for agentic retrieval | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-search-index |
| Configure indexed SharePoint knowledge sources in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-sharepoint-indexed |
| Configure remote SharePoint knowledge source in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-sharepoint-remote |
| Configure topic graph retrieval on knowledge sources | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-topic-graph |
| Configure web knowledge source using Bing grounding | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-web |
| Enable or disable Web Knowledge Source via CLI | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-web-manage |
| Set up Work IQ knowledge source for agentic retrieval | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-work-iq |
| Understand and configure knowledge sources in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-overview |
| Enable answer synthesis for Foundry IQ knowledge bases | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-answer-synthesis |
| Configure freshness-aware retrieval for knowledge sources | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-configure-freshness |
| Configure knowledge base tools and MCP integration | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-configure-tools |
| Create indexes optimized for agentic retrieval | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-create-index |
| Create and configure knowledge bases in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-create-knowledge-base |
| Configure image serving for agentic retrieval answers | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-image-serving |
| Set LLM retrieval reasoning effort in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-set-retrieval-reasoning-effort |
| Use annotation syntax to reference enriched nodes in Azure AI Search skillsets | https://learn.microsoft.com/en-us/azure/search/cognitive-search-concept-annotations-syntax |
| Create and configure skillsets for AI enrichment | https://learn.microsoft.com/en-us/azure/search/cognitive-search-defining-skillset |
| Map skillset output fields to Azure AI Search index | https://learn.microsoft.com/en-us/azure/search/cognitive-search-output-field-mapping |
| Configure predefined enrichment skills in Foundry IQ pipelines | https://learn.microsoft.com/en-us/azure/search/cognitive-search-predefined-skills |
| Author skill context and annotations in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-annotation-language |
| Connect Azure OpenAI embedding models via Foundry IQ skill | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-azure-openai-embedding |
| Use Conditional skill to filter and merge enrichment outputs | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-conditional |
| Configure Azure Content Understanding skill for chunking and extraction | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-content-understanding |
| Configure Custom Entity Lookup skill parameters | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-custom-entity-lookup |
| Configure Document Extraction skill for file content ingestion | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-document-extraction |
| Set up Document Layout skill for structured markdown output | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-document-intelligence-layout |
| Configure Entity Linking v3 skill in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-entity-linking-v3 |
| Use Entity Recognition v2 skill for typed entities in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-entity-recognition |
| Use Entity Recognition v3 skill in Foundry IQ pipelines | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-entity-recognition-v3 |
| Configure GenAI Prompt skill to invoke chat models at indexing | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-genai-prompt |
| Configure Image Analysis skill for visual metadata extraction | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-image-analysis |
| Set up Key Phrase Extraction skill in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-keyphrases |
| Configure Language Detection skill in Foundry IQ pipelines | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-language-detection |
| Configure Named Entity Recognition v2 skill in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-named-entity-recognition |
| Use OCR skill to extract text from images in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-ocr |
| Configure PII Detection skill for masking sensitive text | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-pii-detection |
| Configure Sentiment v2 skill for numeric sentiment scores | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-sentiment |
| Use Sentiment v3 skill for labeled sentiment in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-sentiment-v3 |
| Shape enrichment outputs with Shaper skill in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-shaper |
| Merge multiple text fields with Text Merge skill | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-textmerger |
| Configure Text Split skill for AI enrichment | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-textsplit |
| Configure Azure Vision multimodal embeddings skill in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-vision-vectorize |
| Design and configure skillsets for AI enrichment | https://learn.microsoft.com/en-us/azure/search/cognitive-search-working-with-skillsets |
| Configure enrichment caching for Azure AI Search pipelines | https://learn.microsoft.com/en-us/azure/search/enrichment-cache-how-to-configure |
| Manage enrichment cache data in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/enrichment-cache-how-to-manage |
| Build hybrid search queries in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/hybrid-search-how-to-query |
| Define custom analyzers for Foundry IQ text fields | https://learn.microsoft.com/en-us/azure/search/index-add-custom-analyzers |
| Add language analyzers to Foundry IQ string fields | https://learn.microsoft.com/en-us/azure/search/index-add-language-analyzers |
| Configure scoring profiles for Foundry IQ indexes | https://learn.microsoft.com/en-us/azure/search/index-add-scoring-profiles |
| Configure suggesters for autocomplete in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/index-add-suggesters |
| Enable and configure BM25 ranking in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/index-ranking-similarity |
| Create Azure AI Search knowledge stores via REST | https://learn.microsoft.com/en-us/azure/search/knowledge-store-create-rest |
| Define data shapes for Azure AI Search knowledge stores | https://learn.microsoft.com/en-us/azure/search/knowledge-store-projection-shape |
| Reference for Foundry IQ monitoring metrics and logs | https://learn.microsoft.com/en-us/azure/search/monitor-azure-cognitive-search-data-reference |
| Use full Lucene query syntax in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/query-lucene-syntax |
| Use simple query syntax in Foundry IQ searches | https://learn.microsoft.com/en-us/azure/search/query-simple-syntax |
| Reference stopword lists for Azure AI Search analyzers | https://learn.microsoft.com/en-us/azure/search/reference-stopwords |
| Configure autocomplete and suggestions in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/search-add-autocomplete-suggestions |
| Configure analyzers for text processing in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-analyzers |
| Use content metadata properties in search indexes | https://learn.microsoft.com/en-us/azure/search/search-blob-metadata-properties |
| Use faceted navigation query examples in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/search-faceted-navigation-examples |
| Configure text query filters in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/search-filters |
| Configure index aliases for routing in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-how-to-alias |
| Create and configure indexers for Foundry IQ data sources | https://learn.microsoft.com/en-us/azure/search/search-how-to-create-indexers |
| Define and create Azure AI Search index schemas | https://learn.microsoft.com/en-us/azure/search/search-how-to-create-search-index |
| Configure index projections for Azure AI Search | https://learn.microsoft.com/en-us/azure/search/search-how-to-define-index-projections |
| Index CSV blobs using delimitedText parsing | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-azure-blob-csv |
| Configure JSON blob indexing in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-azure-blob-json |
| Index Markdown blobs with Foundry IQ indexers | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-azure-blob-markdown |
| Index multi-document blobs into Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-azure-blob-one-to-many |
| Configure plain text parsing for blob indexers | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-azure-blob-plaintext |
| Configure REST-based integrated vectorization pipelines | https://learn.microsoft.com/en-us/azure/search/search-how-to-integrated-vectorization |
| Manage Foundry IQ index definitions and statistics | https://learn.microsoft.com/en-us/azure/search/search-how-to-manage-index |
| Configure multiple blob indexers for one index | https://learn.microsoft.com/en-us/azure/search/search-how-to-multiple-indexers-one-index |
| Chunk and vectorize by document layout in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-how-to-semantic-chunking |
| Configure semantic chunking and embeddings with Content Understanding | https://learn.microsoft.com/en-us/azure/search/search-how-to-semantic-chunking-content-understanding |
| Model complex and nested data types in Foundry IQ indexes | https://learn.microsoft.com/en-us/azure/search/search-howto-complex-data-types |
| Schedule Foundry IQ indexers with the schedule property | https://learn.microsoft.com/en-us/azure/search/search-howto-schedule-indexers |
| Use Azure portal Import wizard to build Foundry IQ pipelines | https://learn.microsoft.com/en-us/azure/search/search-import-data-portal |
| Configure field mappings in Foundry IQ indexers | https://learn.microsoft.com/en-us/azure/search/search-indexer-field-mappings |
| Understand Foundry IQ indexer capabilities and configuration | https://learn.microsoft.com/en-us/azure/search/search-indexer-overview |
| Configure multi-language indexing and queries in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-language-support |
| Configure Azure AI Search service security and access | https://learn.microsoft.com/en-us/azure/search/search-manage |
| Manage Azure AI Search using Azure CLI az search | https://learn.microsoft.com/en-us/azure/search/search-manage-azure-cli |
| Administer Azure AI Search with PowerShell Az.Search | https://learn.microsoft.com/en-us/azure/search/search-manage-powershell |
| Manage Azure AI Search services via Management REST API | https://learn.microsoft.com/en-us/azure/search/search-manage-rest |
| Tutorial for indexing Markdown blobs via REST | https://learn.microsoft.com/en-us/azure/search/search-markdown-data-tutorial |
| Configure diagnostic logging for Foundry IQ indexing and queries | https://learn.microsoft.com/en-us/azure/search/search-monitor-enable-logging |
| Monitor Foundry IQ indexer status and results | https://learn.microsoft.com/en-us/azure/search/search-monitor-indexers |
| Visualize Foundry IQ logs and metrics in Power BI | https://learn.microsoft.com/en-us/azure/search/search-monitor-logs-powerbi |
| Configure and analyze Foundry IQ query metrics and logs | https://learn.microsoft.com/en-us/azure/search/search-monitor-queries |
| Configure moreLikeThis similarity queries in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-more-like-this |
| Configure text normalizers for filters, facets, and sort | https://learn.microsoft.com/en-us/azure/search/search-normalizers |
| Shape Azure AI Search results with pagination and layout | https://learn.microsoft.com/en-us/azure/search/search-pagination-page-layout |
| Construct full-text query requests in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/search-query-create |
| Implement fuzzy search and typo correction in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/search-query-fuzzy |
| Use full Lucene query syntax in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/search-query-lucene-examples |
| Configure partial term and pattern matching in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/search-query-partial-matching |
| Use simple query syntax examples in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/search-query-simple-examples |
| Understand OData collection filters in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/search-query-understand-collection-filters |
| Index semi-structured JSON blobs with REST APIs | https://learn.microsoft.com/en-us/azure/search/search-semi-structured-data |
| Create synonym maps to expand Foundry IQ queries | https://learn.microsoft.com/en-us/azure/search/search-synonyms |
| Return semantic answers from Azure AI Search queries | https://learn.microsoft.com/en-us/azure/search/semantic-answers |
| Configure semantic ranker on Foundry IQ indexes | https://learn.microsoft.com/en-us/azure/search/semantic-how-to-configure |
| Combine scoring profiles with semantic ranking | https://learn.microsoft.com/en-us/azure/search/semantic-how-to-enable-scoring-profiles |
| Attach semantic ranking to Foundry IQ queries | https://learn.microsoft.com/en-us/azure/search/semantic-how-to-query-request |
| Add spell check to Azure AI Search query pipelines | https://learn.microsoft.com/en-us/azure/search/speller-how-to-add |
| Build custom analyzers for Foundry IQ search | https://learn.microsoft.com/en-us/azure/search/tutorial-create-custom-analyzer |
| Tutorial for building skillsets with .NET SDK | https://learn.microsoft.com/en-us/azure/search/tutorial-skillset |
| Assign narrow data types to reduce Foundry IQ vector storage | https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-assign-narrow-data-types |
| Configure vectorizers for Foundry IQ indexes | https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-configure-vectorizer |
| Define and configure vector indexes in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-create-index |
| Index binary vectors using Collection(Edm.Byte) in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-index-binary-data |
| Configure scalar and binary quantization for Foundry IQ vectors | https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-quantization |
| Create and configure vector queries in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-query |
| Configure vector storage options to omit redundant instances | https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-storage-options |
| Configure topic graph sampling for vector queries | https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-topic-graph |
| Configure multi-vector fields in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/vector-search-multi-vector-fields |
| Configure Azure Vision vectorizer for query-time embeddings | https://learn.microsoft.com/en-us/azure/search/vector-search-vectorizer-ai-services-vision |
| Configure Foundry model catalog vectorizer in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/vector-search-vectorizer-azure-machine-learning-ai-studio-catalog |
| Set up Azure OpenAI vectorizer for Foundry IQ search | https://learn.microsoft.com/en-us/azure/search/vector-search-vectorizer-azure-open-ai |
| Implement Custom Web API vectorizer for Azure AI Search | https://learn.microsoft.com/en-us/azure/search/vector-search-vectorizer-custom-web-api |

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Build an agentic retrieval pipeline with Foundry IQ and Agent Service | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-create-pipeline |
| Integrate Foundry IQ skills with GitHub Copilot CLI | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-install-foundry-iq-skills |
| Query Foundry IQ knowledge bases via API and MCP | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-retrieve |
| Use Microsoft Retriever 1 with Foundry IQ knowledge bases | https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-use-microsoft-retriever |
| Use language models in Azure AI Search ingestion pipelines | https://learn.microsoft.com/en-us/azure/search/chat-completion-skill-example-usage |
| Integrate custom AML or Foundry models as skills in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/cognitive-search-aml-skill |
| Create chat completion custom skill with Azure Functions | https://learn.microsoft.com/en-us/azure/search/cognitive-search-create-custom-skill-example |
| Implement custom skills via web API for Azure AI Search | https://learn.microsoft.com/en-us/azure/search/cognitive-search-custom-skill-interface |
| Extend Foundry IQ enrichment with Custom Web API skills | https://learn.microsoft.com/en-us/azure/search/cognitive-search-custom-skill-web-api |
| Configure Text Translation skill in AI Search | https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-text-translation |
| Connect Azure AI Search knowledge stores to Power BI | https://learn.microsoft.com/en-us/azure/search/knowledge-store-connect-power-bi |
| Implement complex projection shapes for knowledge stores | https://learn.microsoft.com/en-us/azure/search/knowledge-store-projection-example-long |
| Define knowledge store projections in Azure AI Search | https://learn.microsoft.com/en-us/azure/search/knowledge-store-projections-examples |
| Use OData filters and sorting in Foundry IQ search | https://learn.microsoft.com/en-us/azure/search/query-odata-filter-orderby-syntax |
| Use .NET client library samples for Foundry IQ | https://learn.microsoft.com/en-us/azure/search/samples-dotnet |
| Use Java client library samples for Foundry IQ | https://learn.microsoft.com/en-us/azure/search/samples-java |
| Use JavaScript client library samples for Foundry IQ | https://learn.microsoft.com/en-us/azure/search/samples-javascript |
| Use Python client library samples for Foundry IQ | https://learn.microsoft.com/en-us/azure/search/samples-python |
| Use REST API samples for Foundry IQ search and management | https://learn.microsoft.com/en-us/azure/search/samples-rest |
| Integrate Azure Blob Storage content with Foundry IQ search | https://learn.microsoft.com/en-us/azure/search/search-blob-storage-integration |
| Configure Azure Files indexer for Foundry IQ search | https://learn.microsoft.com/en-us/azure/search/search-file-storage-integration |
| Create agentic retrieval knowledge bases via APIs | https://learn.microsoft.com/en-us/azure/search/search-get-started-agentic-retrieval |
| Enable semantic ranking with SDK and REST settings | https://learn.microsoft.com/en-us/azure/search/search-get-started-semantic |
| Programmatically build full-text search with .NET SDK | https://learn.microsoft.com/en-us/azure/search/search-get-started-text |
| Implement vector search via REST and SDK APIs | https://learn.microsoft.com/en-us/azure/search/search-get-started-vector |
| Delete documents from Foundry IQ search indexes | https://learn.microsoft.com/en-us/azure/search/search-how-to-delete-documents |
| Use Azure.Search.Documents .NET client for Azure AI Search | https://learn.microsoft.com/en-us/azure/search/search-how-to-dotnet-sdk |
| Set up Azure Blob indexer for Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-azure-blob-storage |
| Configure ADLS Gen2 indexer for Foundry IQ search | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-azure-data-lake-storage |
| Connect Azure Table Storage to Foundry IQ indexer | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-azure-tables |
| Index Cosmos DB Gremlin graphs in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-cosmosdb-gremlin |
| Index Azure Cosmos DB for MongoDB with Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-cosmosdb-mongodb |
| Configure Cosmos DB NoSQL indexer for Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-cosmosdb-sql |
| Use Azure Logic Apps for automated indexing | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-logic-apps |
| Index Azure Database for MySQL with Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-mysql |
| Configure OneLake files indexer for Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-onelake-files |
| Index SharePoint Online content with Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-sharepoint-online |
| Configure Azure SQL indexer for Foundry IQ search | https://learn.microsoft.com/en-us/azure/search/search-how-to-index-sql-database |
| Import and refresh index data via REST and SDKs | https://learn.microsoft.com/en-us/azure/search/search-how-to-load-search-index |
| Use cursor pagination for Azure AI Search list APIs | https://learn.microsoft.com/en-us/azure/search/search-how-to-page-list-results |
| Use Content Understanding with SharePoint indexers | https://learn.microsoft.com/en-us/azure/search/search-how-to-use-content-understanding-sharepoint |
| C# indexer tutorial for Azure SQL and Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-indexer-tutorial |
| Filter collection fields with OData any/all in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-query-odata-collection-operators |
| Use OData comparison operators in Foundry IQ filters | https://learn.microsoft.com/en-us/azure/search/search-query-odata-comparison-operators |
| Build OData filter expressions for Foundry IQ search | https://learn.microsoft.com/en-us/azure/search/search-query-odata-filter |
| Combine full-text search with OData filters in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-query-odata-full-text-search-functions |
| Run geo-spatial OData queries in Foundry IQ search | https://learn.microsoft.com/en-us/azure/search/search-query-odata-geo-spatial-functions |
| Compose logical OData filters in Foundry IQ search | https://learn.microsoft.com/en-us/azure/search/search-query-odata-logical-operators |
| Apply OData order-by in Foundry IQ search queries | https://learn.microsoft.com/en-us/azure/search/search-query-odata-orderby |
| Use search.in for multi-value filters in Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-query-odata-search-in-function |
| Leverage search.score in Foundry IQ ordering and scoring | https://learn.microsoft.com/en-us/azure/search/search-query-odata-search-score-function |
| Use OData $select to control Foundry IQ search fields | https://learn.microsoft.com/en-us/azure/search/search-query-odata-select |
| Reference OData expression grammar for Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-query-odata-syntax-reference |
| Index Spark-transformed data into Foundry IQ | https://learn.microsoft.com/en-us/azure/search/search-synapseml-cognitive-services |
| Implement C# query integration with Foundry IQ | https://learn.microsoft.com/en-us/azure/search/tutorial-csharp-search-query-integration |
| Index multiple Azure data sources into one index | https://learn.microsoft.com/en-us/azure/search/tutorial-multiple-data-sources |
| Apply filters and modes to Azure AI vector queries | https://learn.microsoft.com/en-us/azure/search/vector-search-filters |
| Generate embeddings for Foundry IQ indexing workflows | https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-generate-embeddings |
| Use Microsoft Foundry models for integrated vectorization | https://learn.microsoft.com/en-us/azure/search/vector-search-integrated-vectorization-ai-studio |

### Deployment
| Topic | URL |
|-------|-----|
| Deploy Azure AI Search service with ARM templates | https://learn.microsoft.com/en-us/azure/search/search-get-started-arm |
| Provision Azure AI Search using Bicep files | https://learn.microsoft.com/en-us/azure/search/search-get-started-bicep |
| Create Azure AI Search services with Terraform | https://learn.microsoft.com/en-us/azure/search/search-get-started-terraform |
| Upgrade Azure AI Search services to higher capacity | https://learn.microsoft.com/en-us/azure/search/search-how-to-upgrade |
| Move Azure AI Search services between regions | https://learn.microsoft.com/en-us/azure/search/search-howto-move-across-regions |
| Deploy a C# Foundry IQ app to Azure Container Apps | https://learn.microsoft.com/en-us/azure/search/tutorial-csharp-deploy-web-search |