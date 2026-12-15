---
generated_at: '2026-12-15'
category_descriptions:
  decision-making: Guidance on choosing Azure AI tools, model deployments, and Studio
    vs Foundry, plus migration from preview to GA and estimating/optimizing Content
    Understanding costs.
  architecture-patterns: Guidance on when to use agentic mode, how to design RAG-based
    document solutions, and how to build RPA workflows using Azure Content Understanding.
  configuration: 'Configuring and customizing Content Understanding: analyzers, classifiers,
    splitting, workflows, routing, Markdown/audiovisual outputs, and managing/copying
    Foundry resources.'
  best-practices: Guidance on improving Content Understanding accuracy, using confidence
    scores, and grounding document analysis results for more reliable extraction and
    decisions.
  security: 'Configuring security for Content Understanding: setting guardrails on
    analyzer outputs, securing analyzers and data, access control, and safe handling
    of sensitive content.'
  troubleshooting: Using diagnostics from the Content Understanding REST API to investigate
    failures, interpret error codes, and troubleshoot processing or configuration
    issues.
  integrations: Patterns and code samples for integrating Content Understanding with
    agents, LangChain, REST/SDK calls, and building custom analyzers via the API.
  limits-quotas: Guidance on safe use of synchronous Content Understanding calls,
    plus detailed quotas, rate limits, and payload constraints for Azure Content Understanding
    in Foundry Tools.
skill_description: Expert knowledge for Azure Content Understanding in Foundry Tools
  development including troubleshooting, best practices, decision making, architecture
  & design patterns, limits & quotas, security, configuration, and integrations &
  coding patterns. Use when designing Content Understanding analyzers, RAG document
  flows, RPA workflows, REST API calls, or agent/LangChain integrations, and other
  Azure Content Understanding in Foundry Tools related development tasks. Not for
  Azure Speech in Foundry Tools (use azure-speech), Azure Translator (use azure-translator),
  Azure AI Language (use azure-language-service), Azure AI Vision (use azure-ai-vision).
use_when: Use when designing Content Understanding analyzers, RAG document flows,
  RPA workflows, REST API calls, or agent/LangChain integrations, and other Azure
  Content Understanding in Foundry Tools related development tasks.
confusable_not_for: Not for Azure Speech in Foundry Tools (use azure-speech), Azure
  Translator (use azure-translator), Azure AI Language (use azure-language-service),
  Azure AI Vision (use azure-ai-vision).
---
# Azure Content Understanding in Foundry Tools Crawl Report

## Summary

- **Total Pages**: 45
- **Fetched**: 45
- **Fetch Failed**: 0
- **Classified**: 28
- **Unclassified**: 17

### Incremental Update
- **New Pages**: 0
- **Updated Pages**: 5
- **Unchanged**: 40
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-content-understanding/azure-content-understanding.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 3 | 6.7% |
| best-practices | 2 | 4.4% |
| configuration | 9 | 20.0% |
| decision-making | 5 | 11.1% |
| integrations | 4 | 8.9% |
| limits-quotas | 2 | 4.4% |
| security | 2 | 4.4% |
| troubleshooting | 1 | 2.2% |
| *(Unclassified)* | 17 | 37.8% |

## Changes

### Updated Pages

- [What's new](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/whats-new)
  - Updated: 2026-10-29T08:00:00.000Z → 2026-12-03T08:00:00.000Z
- [Service quotas and limits](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/service-limits)
  - Updated: 2026-10-21T17:17:00.000Z → 2026-12-09T23:09:00.000Z
- [Language and region support](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/language-region-support)
  - Updated: 2026-09-19T06:04:00.000Z → 2026-12-03T08:00:00.000Z
- [FAQ](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/faq)
  - Updated: 2026-10-19T22:12:00.000Z → 2026-11-17T19:54:00.000Z
- [Best practices](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/best-practices)
  - Updated: 2026-08-10T22:02:00.000Z → 2026-11-17T19:54:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Service quotas and limits](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/service-limits) | limits-quotas | 0.90 | Explicitly described as listing quotas and limits for Azure Content Understanding; such pages typically contain numeric limits, size constraints, and tier-specific tables that qualify as expert knowledge beyond general training data. |
| [Elements](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/video/elements) | configuration | 0.85 | Explains the contents object with kind: "audioVisual" and capabilities for audio/video inputs; includes product-specific schema and configuration details. |
| [LangChain](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/integrations/langchain) | integrations | 0.85 | Integration guide for LangChain; expected to document loader parameters, metadata fields, and usage patterns specific to this product integration. |
| [Markdown](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/video/markdown) | configuration | 0.85 | Describes how audiovisual elements are represented in Markdown, including temporal relationships—product-specific output schema details. |
| [Microsoft Agent Framework](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/integrations/agent-framework) | integrations | 0.85 | Describes using Content Understanding as a context provider in Agent Framework; likely includes configuration parameters and integration-specific behaviors. |
| [Migration from CU Preview to GA](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/how-to/migration-preview-to-ga) | decision-making | 0.85 | Migration guide between preview and GA APIs; typically includes comparison tables, breaking changes, and recommended migration paths, supporting decision-making and upgrade planning. |
| [Markdown](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/document/markdown) | configuration | 0.80 | Describes how each content/layout element is represented in GitHub Flavored Markdown; likely includes detailed mappings and structures that are product-specific output configuration knowledge. |
| [Security features](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/secure-communications) | security | 0.80 | Covers customer-managed keys, managed identities, and other product-specific security configurations for Content Understanding. |
| [Copy and back up analyzers](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/how-to/copy-analyzers) | configuration | 0.75 | Describes analyzer copy operation scenarios and constraints, including cross-resource support—product-specific behavior and configuration. |
| [Analyzer Improvement](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/document/analyzer-improvement) | best-practices | 0.70 | Focuses on features to improve extraction quality and performance; such pages typically give concrete recommendations on using confidence scores, grounding, and labeled samples. |
| [Best practices](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/best-practices) | best-practices | 0.70 | Explicitly a best-practices article for Azure Content Understanding; likely includes product-specific DOs/DON’Ts, configuration guidance, and edge-case handling to maximize accuracy and efficiency, which fits the best-practices sub-skill definition. |
| [Build a retrieval-augmented generation solution](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/tutorial/build-rag-solution) | architecture-patterns | 0.70 | Tutorial for building a RAG solution with guidance on improving relevance and accuracy and connecting services—architecture and pattern-focused for this product. |
| [Build a robotic process automation solution](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/tutorial/robotic-process-automation) | architecture-patterns | 0.70 | Shows how to combine RPA with Content Understanding for STP workflows; includes product-specific workflow and pattern guidance. |
| [Choose the right tool for document processing](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/choosing-right-ai-tool) | decision-making | 0.70 | Compares Content Understanding, Document Intelligence, and LLM solutions for document processing with scenario-based guidance; focused on helping users select the right tool rather than just listing features. |
| [Classifier tutorial - Split and route](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/how-to/classification-content-understanding-studio) | configuration | 0.70 | How-to for classification workflows and routing; likely documents workflow configuration options and parameters across Studio, REST, and SDKs. |
| [Create a custom analyzer with Content Understanding Studio](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/how-to/customize-analyzer-content-understanding-studio) | configuration | 0.70 | How-to for creating and improving custom analyzers; likely includes specific configuration steps and options in Studio, which are product-specific configuration patterns. |
| [Retrieve analysis diagnostics](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/how-to/retrieve-diagnostics) | troubleshooting | 0.70 | The page describes how to retrieve and interpret diagnostic information from Azure Content Understanding analysis results via the REST API. It focuses on product-specific diagnostics for completion and embedding calls, including how to access and use these details to investigate latency and model calls. This is organized around understanding issues in operations and uses service-specific response fields and patterns, which aligns best with troubleshooting. |
| [Studio and Foundry](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/foundry-vs-content-understanding-studio) | decision-making | 0.70 | Comparison page between Studio and Foundry experiences; likely includes feature comparison tables and guidance on when to use each, which fits decision-making for tooling selection. |
| [Synchronous REST API (preview)](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/use-synchronous-rest-api) | limits-quotas | 0.70 | Describes synchronous operations for small documents; these pages typically specify maximum document sizes and constraints for sync vs async, which are numeric limits/quotas. |
| [What are analyzers?](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/analyzer-reference) | configuration | 0.70 | Analyzer reference pages typically enumerate analyzer configuration parameters, their allowed values, and behavior, which are product-specific and not generally known. This fits the configuration sub-skill as it focuses on how to configure analyzers and the parameters you can set. |
| [What are classifiers?](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/classifier) | configuration | 0.70 | Classifier overview mentions analyzer concepts like contentCategories and enableSegment; such pages typically document specific configuration fields and their behavior. |
| [Agentic mode (preview)](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/agentic-mode) | architecture-patterns | 0.65 | Agentic mode overview focuses on when to use this pattern for complex documents and its trade-offs vs standard extraction, which is a product-specific architecture/pattern decision. |
| [Foundry model deployments](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/models-deployments) | decision-making | 0.65 | Describes how Content Understanding maps analyzers to Foundry model deployments, including defaults and request-level overrides, and discusses price/latency trade-offs. This is product-specific guidance for selecting and using deployments, aligning with decision-making around capacity and model choice. |
| [Guardrails](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/guardrails) | security | 0.65 | Explains how guardrails applied to Foundry model deployments affect Content Understanding outputs, including suppression, blocking thresholds, and annotate-only behavior. These are product-specific safety/security controls and configurations, fitting the security sub-skill. |
| [Pricing model details and examples](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/pricing-explainer) | decision-making | 0.65 | Pricing explainer pages typically include product-specific cost drivers, metering units, and guidance on how to estimate and control spend for different workflows and API versions. This is decision-making guidance (cost planning and trade-offs) rather than generic pricing marketing, and constitutes expert knowledge about how this specific service is billed. |
| [REST API and SDKs](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/use-rest-api) | integrations | 0.65 | Quickstart for REST API and SDK usage; such pages usually show request parameters, headers, and product-specific API options, which are integration-focused coding patterns. |
| [Create a Microsoft Foundry resource](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/how-to/create-multi-service-resource) | configuration | 0.60 | Resource creation and management for Microsoft Foundry; such pages typically list required settings, fields, and options for the resource, which aligns with configuration-focused expert knowledge. |
| [Create a custom analyzer](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/tutorial/create-custom-analyzer) | integrations | 0.60 | How-to for creating a custom analyzer using the Content Understanding REST API; likely includes request/response schemas and product-specific API parameters, fitting integrations & coding patterns. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Audio Overview](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/audio/overview) | 0.40 | Audio overview; describes scenarios and capabilities but not detailed configuration tables or limits. |
| [Elements](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/document/elements) | 0.40 | Appears to be a conceptual/feature overview of document layout and extraction; summary doesn’t indicate detailed parameter tables or numeric constraints. |
| [Image](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/image/overview) | 0.40 | Image overview; primarily conceptual explanation of standardized extraction and schemas without explicit mention of detailed configuration tables. |
| [Video Overview](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/video/overview) | 0.40 | Video overview; summary suggests high-level description of capabilities rather than detailed configs or numeric limits. |
| [Bring your own cross-resource capacity](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/how-to/bring-your-own-cross-resource-capacity) | 0.30 | Describes connecting external Azure OpenAI/Foundry capacity to Content Understanding; summary suggests a how-to/tutorial style without explicit configuration tables, limits, or product-specific error mappings. |
| [CLI](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/use-content-understanding-cli) | 0.30 | Quickstart tutorial for using the CLI; likely step-by-step usage, but summary shows no configuration parameter tables, limits, or error-code-based troubleshooting. |
| [FAQ](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/faq) | 0.30 | FAQ pages often mix conceptual and general usage questions; summary does not indicate presence of specific error codes, limits, or configuration tables required for expert-knowledge classification. |
| [Language and region support](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/language-region-support) | 0.30 | Region and language support pages usually list supported regions/locales but not configuration parameters, limits, or decision matrices; this is catalog-style capability info rather than expert configuration or troubleshooting knowledge. |
| [Logic Apps](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/integrations/logic-apps) | 0.30 | Tutorial-style Logic Apps integration walkthrough; likely focuses on step-by-step workflow creation rather than detailed configuration tables, limits, or product-specific error/diagnostic references. Does not clearly match any expert-knowledge sub-skill types defined. |
| [MarkItDown](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/integrations/markitdown) | 0.30 | Integration tutorial for configuring MarkItDown with Content Understanding; description suggests a how-to guide without explicit configuration parameter tables, limits, or error-code-based troubleshooting. Does not meet the thresholds for configuration, integrations, or other expert-knowledge categories. |
| [Overview](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/document/overview) | 0.30 | Document overview; primarily conceptual description of capabilities without detailed configs, limits, or patterns in the summary. |
| [Analyze a document with agentic mode (preview)](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/agentic-mode) | 0.20 | Quickstart focuses on how to create and run an agentic analyzer; this is tutorial content rather than limits, configuration tables, or troubleshooting mappings, so it doesn't meet the expert-knowledge criteria. |
| [Prebuilt analyzers](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/prebuilt-analyzers) | 0.20 | Conceptual explanation of prebuilt analyzers and their types; no indication of numeric thresholds, configuration tables, or detailed best-practice gotchas. |
| [Studio and Foundry quickstart](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/content-understanding-studio) | 0.20 | Quickstart tutorial for trying analyzers; focuses on getting started rather than detailed configuration matrices or limits. |
| [What's new](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/whats-new) | 0.20 | Release notes/what's new page; summary only indicates version announcements and GA/preview status without exposing specific limits, configs, error codes, or decision matrices. |
| [What is Azure Content Understanding in Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/overview) | 0.10 | High-level overview of Azure Content Understanding capabilities and use cases; no numeric limits, configuration tables, error codes, or product-specific decision matrices. |
| [Glossary](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/glossary) | - | Glossary of terms and definitions; conceptual reference without configuration, limits, or troubleshooting mappings. |
