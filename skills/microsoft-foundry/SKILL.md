---
name: microsoft-foundry
description: Expert knowledge for Microsoft Foundry (aka Azure AI Foundry) development including troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. Use when building Foundry agents with Responses API, MCP tools, voice/telephony, LangChain/LangGraph, or Azure OpenAI models, and other Microsoft Foundry related development tasks. Not for Content Safety in Foundry Control Plane (use azure-content-safety), Azure Content Understanding in Foundry Tools (use azure-content-understanding), Azure Speech in Foundry Tools (use azure-speech), Microsoft Foundry Classic (use microsoft-foundry-classic).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-27"
  generator: "docs2skills/1.0.0"
---
# Microsoft Foundry Skill

This skill provides expert guidance for Microsoft Foundry. Covers troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Location | Description |
|----------|----------|-------------|
| Troubleshooting | L37-L74 | Diagnosing and fixing Foundry agent issues: hosting (AKS/VNet/network), logs/traces, browser automation, evaluations, Copilot/Teams auth, telephony jobs, sessions, and common Azure OpenAI errors. |
| Best Practices | L75-L101 | Best practices for designing, operating, and recovering Foundry agents and voice agents, including tools, memory, latency, HA/DR, AKS capacity, safety, groundedness, and Azure OpenAI tuning. |
| Decision Making | L102-L161 | Guides for choosing Foundry models, hosting, networking, billing, and lifecycle options, plus planning migrations, governance, cost optimization, and deployment sizing decisions. |
| Architecture & Design Patterns | L162-L179 | Architectural patterns for hosting Foundry agents (VNet/AKS/BYO), routing and failover, data isolation, toolboxes, subagents, routines, and programmatic Responses API usage. |
| Limits & Quotas | L180-L215 | Quotas, rate limits, token/TPM caps, timeouts, storage/size limits, and deployment constraints for Foundry agents, sessions, tools, vector stores, and models (Azure OpenAI, Claude, Fireworks, Baseten, etc.). |
| Security | L216-L275 | Security, identity, RBAC, auth methods, network isolation, policies, guardrails, data privacy, and governance for Foundry agents, tools, models, traces, and hosted infrastructure |
| Configuration | L276-L404 | Configuring and operating Foundry agents and model/router infrastructure: schemas, azd setup, networking, storage, security, monitoring, evaluations, voice/telephony, toolboxes, and optimization. |
| Integrations & Coding Patterns | [integrations.md](integrations.md) | Integrating Foundry agents, models, tools, voice/telephony, MCP, LangChain, and Azure OpenAI via SDKs and REST, plus routing, tracing, evaluations, fine-tuning, and real-time APIs. |
| Deployment | [deployment.md](deployment.md) | Deploying and operating Foundry agents/models: azd/Terraform/Bicep/CI-CD, networking, resilience/recovery, region planning, custom/open-source models, voice/LangGraph, and evaluation/red-teaming. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Diagnose Foundry hosted agent projects with azd agent doctor | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/agent-doctor |
| Inspect and debug local Foundry agents with Agent Inspector | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/agent-inspector |
| Troubleshoot Microsoft Foundry hosted agents with azd | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/debug-hosted-agent |
| Monitor and debug Foundry hosted agent logs with azd | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/monitor-hosted-agent-logs |
| Manage and troubleshoot Foundry Browser automation tool | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/browser-automation-manage-troubleshoot |
| Troubleshoot Foundry hosted agent network egress decisions | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/troubleshoot-hosted-agent-egress |
| Troubleshoot hosted agent VNet connectivity in Foundry | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/troubleshoot-hosted-agent-networking |
| Troubleshoot Foundry hosted agents on AKS | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/troubleshoot-hosted-agent-own-aks |
| Troubleshoot publishing Foundry agents to Copilot and Teams | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/troubleshoot-publish-copilot |
| Resolve authorization errors for Foundry agents in Copilot | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/troubleshoot-publish-copilot-authorization |
| Troubleshoot Programmed Training issues in Foundry | https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/programmed-training/troubleshoot |
| Debug Foundry agents with Agent Inspector in VS Code | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/vs-code-agent-inspector |
| Collect and analyze Foundry agent traces in VS Code | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/vs-code-tracing |
| Retrieve and troubleshoot Foundry cloud evaluation results | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/cloud-evaluation-results |
| Troubleshoot Foundry evaluation and observability issues | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/troubleshooting |
| Troubleshoot common issues with Foundry model router | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-troubleshoot |
| Troubleshoot HTTP errors for Azure OpenAI in Foundry | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/troubleshoot-errors |
| Set up and troubleshoot Azure OpenAI webhooks | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/webhooks |
| Resolve known issues and workarounds for Microsoft Foundry | https://learn.microsoft.com/en-us/azure/foundry/reference/foundry-known-issues |
| Retrieve a voice agent conversation and handle 404 cases | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-conversations-get-agent-conversation |
| Stream merged voice agent recordings and handle BYOS conflicts | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-conversations-get-agent-conversation-audio-content |
| Cancel Foundry agent invocations via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-invocations-cancel-agent-invocation |
| Retrieve Foundry agent invocations and handle 404s | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-invocations-get-agent-invocation |
| Cancel agent optimization jobs and handle terminal-state conflicts | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-optimization-jobs-cancel |
| Delete files and directories in agent session sandboxes | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-session-files-delete-session-file |
| Cancel outbound telephony call jobs and handle conflicts | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-telephony-cancel-telephony-call-job |
| Delete reconciled outbound telephony call jobs safely | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-telephony-delete-telephony-call-job |
| Handle pagination and cursor errors for telephony call jobs | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-telephony-list-telephony-call-jobs |
| Delete agents with active session conflict handling | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-delete-agent |
| Delete agent versions with active session handling | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-delete-agent-version |
| Delete hosted agent sessions and interpret 204 responses | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-delete-session |
| Stream SSE console logs for hosted agent sessions | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-get-session-log-stream |
| Stop hosted agent sessions and handle termination responses | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-stop-session |
| Detect and interpret content provenance signals | https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/content-safety/how-to-provenance-detection |

### Best Practices
| Topic | URL |
|-------|-----|
| Design resilient long-running Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/long-running-agent-resilience |
| Apply tool usage best practices in Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/tool-best-practice |
| Apply design and operational best practices to voice agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/voice-agent-best-practice |
| Monitor and evaluate Foundry voice-based agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/voice-agent-observability |
| Add human-in-the-loop pauses to Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/add-human-in-the-loop |
| Manage durable task state for long-running Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/manage-task-state |
| Reduce container startup latency for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/optimize-hosted-agent-latency |
| Optimize instructions and greetings for voice agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/optimize-voice-agent-instructions |
| Implement crash recovery for long-running Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/recover-long-running-work |
| Test Foundry hosted agents across unit, integration, and eval flows | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/test-hosted-agent |
| Enable and use memory snapshots for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-hosted-agent-memory-snapshots |
| Use Task Adherence signals for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/guardrails/task-adherence |
| Plan disaster recovery for Foundry Agent Service | https://learn.microsoft.com/en-us/azure/foundry/how-to/agent-service-disaster-recovery |
| Use Foundry Skill prompts for common workflows | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/foundry-skills-scenarios-example-prompts |
| Use Microsoft Foundry Skill for agent workflows | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/use-microsoft-foundry-skill |
| Fine-tune MedImageInsight Premium for medical imaging | https://learn.microsoft.com/en-us/azure/foundry/how-to/healthcare-ai/fine-tune-medimageinsight-premium |
| Plan high availability for Foundry Agent Service | https://learn.microsoft.com/en-us/azure/foundry/how-to/high-availability-resiliency |
| Design effective system messages for Azure OpenAI | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/advanced-prompt-engineering |
| Use groundedness detection filter for Azure OpenAI | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/content-filter-groundedness |
| Apply safety system message templates in Foundry | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/safety-system-message-templates |
| Apply vision fine-tuning best practices in Foundry | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/fine-tuning-vision |
| Optimize Azure OpenAI latency and throughput in Foundry | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/latency |
| Operate provisioned throughput deployments in production | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/provisioned-get-started |

### Decision Making
| Topic | URL |
|-------|-----|
| Check Foundry Agent Service feature support in Azure Government | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/azure-government |
| Choose Foundry hosted vs BYO AKS agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agent-own-aks-feature-availability |
| Choose networking options for Foundry Agent Service | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/networking-options |
| Understand pricing drivers for Foundry voice agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/voice-agent-pricing |
| Analyze and control costs for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/manage-hosted-agent-costs |
| Plan migration to Foundry Agent Service | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/migrate |
| Decide and migrate to new Foundry agent model | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/migrate-agent-applications |
| Migrate Voice Live integrations to Foundry voice agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/migrate-from-voice-live |
| Migrate Foundry hosted agents from preview to latest backend | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/migrate-hosted-agent-preview |
| Plan and operate Foundry hosted agents on AKS | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/operate-hosted-agent-own-aks |
| Migrate from Fabric data agent to Fabric IQ | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/fabric |
| Choose web grounding tools for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/web-overview |
| Choose Microsoft Foundry billing models and offers | https://learn.microsoft.com/en-us/azure/foundry/concepts/billing-concepts |
| Select and combine custom evaluators in Foundry | https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/custom-evaluators |
| Choose prompt, code, or rubric evaluators in Foundry | https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/other-custom-evaluators |
| Use Foundry in Azure Government regions and endpoints | https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-azure-government |
| Compare Foundry models using benchmarks and leaderboards | https://learn.microsoft.com/en-us/azure/foundry/concepts/model-benchmarks |
| Select Microsoft Foundry cost optimization levers | https://learn.microsoft.com/en-us/azure/foundry/concepts/optimize-costs |
| Plan organizational rollout and governance for Foundry | https://learn.microsoft.com/en-us/azure/foundry/concepts/planning |
| Choose and configure AI gateways for Foundry | https://learn.microsoft.com/en-us/azure/foundry/configuration/enable-ai-api-management-gateway-portal |
| Estimate and manage Foundry fine-tuning costs | https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/cost-management |
| Use Foundry to generate synthetic training data | https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/data-generation |
| Choose training options and tiers in Foundry | https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/overview |
| Decide when to use Programmed Training in Foundry | https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/programmed-training/overview |
| Choose and compare Claude models in Microsoft Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/claude-models |
| Understand Claude CCU billing and migration in Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/claude-models-billing |
| Choose Azure vs Anthropic Claude hosting in Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/claude-models-hosting-comparison |
| Choose Foundry model deployment types by scenario | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types |
| Select Foundry deployment types in Azure Government | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types-gov |
| Plan and execute model migration in Microsoft Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/model-migration |
| Manage model versioning and upgrade policies in Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/model-versions |
| Choose and manage model version policies in Foundry Gov | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/model-versions-gov |
| Choose partner and community Foundry models | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-from-partners |
| Select Azure Government Foundry models by region | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-gov |
| Migrate applications from GitHub Models to Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/quickstart-github-models |
| Compare Baseten model deployments and regions in Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/baseten/baseten-model-catalog |
| Use Foundry model leaderboard for selection | https://learn.microsoft.com/en-us/azure/foundry/how-to/benchmark-model-in-catalog |
| Choose Microsoft Foundry SDKs and endpoints | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/sdk-overview |
| Select healthcare AI models in Foundry for imaging workflows | https://learn.microsoft.com/en-us/azure/foundry/how-to/healthcare-ai/healthcare-ai-models |
| Choose and implement Foundry app integration patterns | https://learn.microsoft.com/en-us/azure/foundry/how-to/integrate-with-other-apps |
| Plan migration from Foundry classic to current portal | https://learn.microsoft.com/en-us/azure/foundry/how-to/navigate-from-classic |
| Upgrade Azure OpenAI resources to Microsoft Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai |
| Choose content streaming mode for Azure OpenAI | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/content-streaming |
| Use Foundry model retirement schedule for migration | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule |
| Use Azure Government model retirement schedule for migrations | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule-gov |
| Plan around Foundry model lifecycle and support | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirements |
| Plan for Foundry model lifecycle in Azure Government | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirements-gov |
| Enable and evaluate priority processing in Foundry | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/priority-processing |
| Decide when to use Azure OpenAI prompt transformation | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/prompt-transformation |
| Size and manage provisioned throughput for Foundry models | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput |
| Choose PTU billing mode and manage costs | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput-billing |
| Identify retired Foundry models and alternatives | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/retired-models |
| Evaluate model router versus single-model deployments | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/evaluate-model-router |
| Choose and use Flex processing for Azure OpenAI in Foundry | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/flex-processing |
| Size provisioned throughput units for Foundry workloads | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/provisioned-throughput-sizing |
| Estimate cost and volume for agent optimization jobs | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-optimization-jobs-estimate |

### Architecture & Design Patterns
| Topic | URL |
|-------|-----|
| Design VNet architecture for Foundry Agent Service | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agents-networking-deep-dive |
| Understand azd-scaffolded infrastructure for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/cli-infrastructure |
| Run Foundry hosted agents on your own AKS cluster | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agent-own-aks |
| Understand Foundry hosted agents on BYO AKS | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agent-own-aks-architecture-resources |
| Use routines to trigger Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/routines |
| Choose agents, conversations, and responses in Foundry | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/runtime-components |
| Set up standard agent resources with data isolation | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/standard-agent-setup |
| Choose subagent patterns for Foundry voice agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/voice-agent-subagents |
| Design private agentic retrieval architecture with Foundry IQ | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/foundry-iq-tutorial-private-overview |
| Design scalable tool search patterns for Foundry toolboxes | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/tool-search |
| Design network-isolated toolboxes for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/toolbox-network-isolation |
| Design production workloads on Foundry managed compute | https://learn.microsoft.com/en-us/azure/foundry/concepts/scale-managed-compute |
| Understand routing logic and failover in model router | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router-how-it-works |
| Choose programmatic tool calling with Responses API | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/programmatic-tool-calling |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Evaluate agent optimizer cost and token usage | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-optimizer-costs |
| Use the durable state store for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-state-store |
| Apply Foundry Agent Service quotas and limits | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/limits-quotas-regions |
| Understand vector store limits and expiration in Foundry | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/vector-stores |
| Configure post-call delivery and handle limits | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-voice-agent-post-call-delivery |
| Run exec commands in Foundry hosted agent sessions | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/exec-hosted-agent-session |
| Meet AKS and Azure prerequisites for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/hosted-agent-own-aks-prerequisites |
| View and manage Foundry hosted agents and versions | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/manage-hosted-agent |
| Manage Foundry hosted agent sessions and timeouts | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/manage-hosted-sessions |
| Use function calling tools with run expiration limits | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/function-calling |
| Understand BYOW limits on Foundry managed compute | https://learn.microsoft.com/en-us/azure/foundry/concepts/custom-weights-managed-compute |
| Evaluation rate limits, regions, and enterprise options | https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-regions-limits-virtual-network |
| Understand Claude model quotas and rate limits in Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/claude-models-quotas-limits |
| Model availability and deployment options for Foundry Models | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure |
| Deploy and use Grok 4.7 models in Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-grok |
| Reference quotas and limits for Foundry models | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/quotas-limits |
| Manage Baseten quotas and rate limits in Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/baseten/enable-and-deploy-models |
| Compare Fireworks model catalog, deployments, and regions | https://learn.microsoft.com/en-us/azure/foundry/how-to/fireworks/fireworks-model-catalog |
| Understand Fireworks quotas and adaptive rate limits in Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/fireworks/fireworks-quota |
| Fine-tune CxrReportGen Premium with quotas | https://learn.microsoft.com/en-us/azure/foundry/how-to/healthcare-ai/fine-tune-cxrreportgen-premium |
| Manage Foundry model deployment quotas and TPM limits | https://learn.microsoft.com/en-us/azure/foundry/how-to/quota |
| Understand quotas and limits for Foundry model router | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router-quotas |
| Use Azure OpenAI global batch processing quotas | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/batch |
| Use prompt caching with Azure OpenAI models | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/prompt-caching |
| Manage Azure OpenAI quota in Foundry Models | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/quota |
| Review Azure OpenAI quotas and limits in Microsoft Foundry | https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits |
| Reference quotas and limits for Azure OpenAI in US Government | https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits-gov |
| Upload files to agent session sandboxes with size limits | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-session-files-upload-session-file |
| Establish WebSocket connections to hosted Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-websocket-connect-endpoint-websocket |
| Create code-based Azure Foundry agents via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-create-agent-agents-create-agent-from-code |
| Create agent versions from code with upload limits | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-create-agent-version-agents-create-agent-version-from-code |
| Update code-based Azure Foundry agents via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-update-agent-agents-update-agent-from-code |

### Security
| Topic | URL |
|-------|-----|
| Integrate Foundry agents with Microsoft Agent 365 | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-365-integration |
| Configure caller authorization for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-endpoint-authorization |
| Understand agent identity and RBAC in Foundry | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-identity |
| Choose authentication methods for A2A tools in Foundry | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-to-agent-authentication |
| Manage Entra consent for delegated agent access | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/entra-delegated-access-consent |
| Reference hosted agent permissions and RBAC in Foundry | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agent-permissions |
| Use Foundry hosted-agent token service for downstream access | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agent-token-service |
| Select user delegation options for agent tools | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/user-delegation |
| Attach Responsible AI and egress guardrails to Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/add-hosted-agent-guardrails |
| Publish and secure Microsoft Foundry agent applications | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/agent-applications |
| Set up endpoint authorization for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-agent-endpoint-authorization |
| Configure secretRef-backed egress headers for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-hosted-agent-secret-references |
| Configure user delegation for Foundry tools | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-user-delegation |
| Govern Foundry hosted agent egress with Azure Policy | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/govern-hosted-agent-egress-azure-policy |
| Assign Agent 365 observability app role in Entra | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/grant-agent-365-permissions |
| Isolate Microsoft Foundry hosted agent sessions per user | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/isolate-sessions-per-user |
| Configure credential rules for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/keep-tokens-out-of-hosted-agent-sandbox |
| Configure MCP server authentication for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/mcp-authentication |
| Multiplex users safely in Foundry agent sessions | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/multiplex-session-users |
| Trust private certificate authorities in Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/private-certificate-authority |
| Connect Foundry hosted agents to external private registries | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/private-registry-connections |
| Govern MCP tools via AI Gateway or API Management | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/governance |
| Configure toolbox authentication and identity passthrough | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/tool-authentication |
| Map elevated roles to Foundry admin tasks | https://learn.microsoft.com/en-us/azure/foundry/concepts/administrator-guide |
| Configure authentication and RBAC for Microsoft Foundry | https://learn.microsoft.com/en-us/azure/foundry/concepts/authentication-authorization-foundry |
| Assign Foundry roles for cost data and controls | https://learn.microsoft.com/en-us/azure/foundry/concepts/cost-management-permissions |
| Use customer-managed keys to encrypt Foundry data | https://learn.microsoft.com/en-us/azure/foundry/concepts/customer-managed-keys |
| Configure virtual network isolation for Foundry evaluation | https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-virtual-network |
| Configure RBAC roles and scopes for Microsoft Foundry | https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry |
| Control Foundry agent availability with Entra governance | https://learn.microsoft.com/en-us/azure/foundry/control-plane/govern-agent-infrastructure-entra-admin |
| Govern Foundry tools with Azure Policy and controls | https://learn.microsoft.com/en-us/azure/foundry/control-plane/govern-tools |
| Configure Claude Code to use Microsoft Foundry securely | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-claude-code |
| Configure Entra ID keyless auth for Foundry Models | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-entra-id |
| Understand default safety policies in Microsoft Foundry | https://learn.microsoft.com/en-us/azure/foundry/guardrails/default-safety-policies |
| Configure guided safety and security guardrails for agents | https://learn.microsoft.com/en-us/azure/foundry/guardrails/guided-set-up |
| Add Microsoft Foundry resources to network security perimeters | https://learn.microsoft.com/en-us/azure/foundry/how-to/add-foundry-to-network-security-perimeter |
| Restrict agent kinds and container images with policy | https://learn.microsoft.com/en-us/azure/foundry/how-to/agent-deployment-policy |
| Review Baseten on Foundry privacy and compliance terms | https://learn.microsoft.com/en-us/azure/foundry/how-to/baseten/privacy-compliance-faq |
| Create custom Azure Policies for Foundry governance | https://learn.microsoft.com/en-us/azure/foundry/how-to/custom-policy-definition |
| Apply Foundry Content Safety middleware in LangChain | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/langchain-middleware |
| Restrict and disable preview features in Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/disable-preview-features |
| Use built-in policies to govern model deployment | https://learn.microsoft.com/en-us/azure/foundry/how-to/model-deployment-policy |
| Govern model router deployments with Azure Policy | https://learn.microsoft.com/en-us/azure/foundry/how-to/model-router-policy |
| Apply security and governance to Foundry MCP Server tools | https://learn.microsoft.com/en-us/azure/foundry/mcp/security-best-practices |
| Control and govern trace data collection in Foundry | https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-data |
| Assign Foundry evaluation roles and permissions | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/evaluation-permissions |
| Set up Entra-based trace ingestion security for Foundry | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-ingestion-entra-authentication |
| Protect sensitive AI trace data in Microsoft Foundry | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/traces-sensitive-content |
| Design safety system messages for Azure OpenAI in Foundry | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/system-message |
| Apply safety evaluation to fine-tuned models | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/fine-tuning-safety-evaluation |
| Create hosted agent sessions with version and ownership enforcement | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-create-session |
| Retrieve SAS credentials for Azure Foundry datasets | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/datasets-get-credentials |
| Get temporary storage credentials for Azure Foundry model assets | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/models-get-credentials |
| Understand data privacy and security in Foundry Agent Service | https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/agents/data-privacy-security |
| Configure data privacy and security for Claude in Foundry | https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/claude-models/data-privacy |
| Understand data handling for Foundry Azure-sold models | https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy |

### Configuration
| Topic | URL |
|-------|-----|
| Use agent.yaml schema to define Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-yaml-reference |
| Configure hosted agents with azure.yaml in Azure Developer CLI | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/azure-yaml-reference |
| Configure capability hosts for Foundry Agent Service | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/capability-hosts |
| Meet the runtime contract for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agent-contract |
| Configure speech and language models for voice agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/voice-agent-models |
| Set up Foundry Agent Service environment and roles | https://learn.microsoft.com/en-us/azure/foundry/agents/environment-setup |
| Author azure.yaml configuration for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/author-azure-yaml |
| Configure BYO-AKS network and firewall for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/byo-aks-network-and-firewall-rules |
| Configure Foundry project context for azd ai commands | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/cli-project-context |
| Configure and share Microsoft Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-agent |
| Configure Agent 365 data collection for Foundry | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-agent-365-data-collection |
| Configure environment variables for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-hosted-agent-env-variables |
| Configure OpenTelemetry export for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-hosted-agent-telemetry |
| Configure Microsoft Foundry voice agent settings | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-voice-agent |
| Connect external models to Foundry Agent Service | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/connected-models |
| Configure steerable long-running agents in Foundry | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-steerable-agent |
| Disable classic agents and assistants in Azure OpenAI | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/disable-classic-agents |
| Enable Agent2Agent endpoints for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/enable-agent-to-agent-endpoint |
| Manage port exposures for Foundry hosted agent sessions | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/expose-hosted-agent-session-ports |
| Configure GPT-Live integration for Foundry voice agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/gpt-live-integration |
| Initialize Foundry hosted agent projects with azd | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/init-agent-project |
| Install and verify Azure Developer CLI Foundry extensions | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/install-cli-foundry-extensions |
| Invoke Foundry hosted agents with azd | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/invoke-hosted-agent |
| Manage Grounding with Bing access in Foundry | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/manage-grounding-with-bing |
| Inspect and configure Foundry hosted session compute | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/manage-hosted-agent-compute |
| Manually configure AKS identities and storage for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/manually-prepare-hosted-agent-own-aks-resources |
| Configure Foundry agent optimizer runs and targets | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/optimize-agent-targets |
| Migrate Foundry hosted agent isolation keys to user identity flags | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/pass-isolation-keys |
| Configure a private skill catalog for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/private-skill-catalog |
| Create a private MCP tool catalog with API Center | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/private-tool-catalog |
| Configure REST publishing and network exceptions for Copilot | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/publish-copilot-virtual-network |
| Run Foundry hosted agents locally with azd | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/run-hosted-agent-locally |
| Configure steering for in-flight hosted agent turns | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/steer-hosted-agent |
| Configure structured inputs for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/structured-inputs |
| Configure custom code interpreter via Dynamic Sessions | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/custom-code-interpreter |
| Monitor toolbox usage with Foundry Monitor dashboard | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/monitor-toolbox |
| Attach skills to shell tool workflows in Foundry | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/skills-shell-tool |
| Create and manage toolboxes for hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/toolbox |
| Configure and manage toolboxes for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/toolbox |
| Configure Copilot Cowork and Studio to use Foundry toolboxes | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/use-toolbox-copilot |
| Connect Foundry toolboxes to GitHub Copilot in VS Code | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/use-toolbox-vs-code |
| Patch Foundry hosted agent endpoints and cards with azd | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/update-agent-endpoint-cli |
| Update model deployments for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/update-hosted-agent-model |
| Configure azd AI usage for coding agents and scripts | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-cli-with-coding-agents |
| Configure delegate subagents in voice-based agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-delegate-subagent-voice-agent |
| Configure inline subagents for Foundry voice agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-inline-subagent-voice-agent |
| Automate Foundry agents with routines and triggers | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-routines |
| Configure Foundry Agent Service with customer Azure resources | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-your-own-resources |
| Configure outbound calls and campaigns for voice agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/voice-agent-outbound-calls |
| Configure system tools for Foundry voice agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/voice-agent-system-tools |
| Optimize prompt agents with Foundry wizard | https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-optimize-prompt-agent |
| Reference for all built-in Foundry evaluators | https://learn.microsoft.com/en-us/azure/foundry/concepts/built-in-evaluators |
| Configure customer-managed keys for Foundry resources | https://learn.microsoft.com/en-us/azure/foundry/concepts/encryption-keys-portal |
| Set up quality rubric evaluators and scoring | https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/quality-rubric-evaluators |
| Configure and manage rubric evaluators in Foundry | https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rubric-evaluators |
| Configure safety rubric evaluators and policies | https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/safety-rubric-evaluators |
| Configure task-level rubric evaluators for datasets | https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/task-level-rubric-evaluator |
| Configure monitoring and metrics for Foundry managed compute | https://learn.microsoft.com/en-us/azure/foundry/concepts/monitor-managed-compute |
| Configure token limits via API Management policies | https://learn.microsoft.com/en-us/azure/foundry/control-plane/how-to-enforce-limits-models |
| Configure Claude Desktop to use Microsoft Foundry inference | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-claude-desktop |
| Configure monitoring for Foundry model deployments | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/monitor-models |
| Deploy and use FLUX image models in Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-flux |
| Configure and use MAI-Thinking-1 in Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-mai-thinking |
| Configure guardrails and controls in Microsoft Foundry | https://learn.microsoft.com/en-us/azure/foundry/guardrails/how-to-create-guardrails |
| Connect Microsoft Foundry to customer-managed storage | https://learn.microsoft.com/en-us/azure/foundry/how-to/bring-your-own-azure-storage-foundry |
| Configure BYOS storage for Foundry Speech and Language | https://learn.microsoft.com/en-us/azure/foundry/how-to/bring-your-own-azure-storage-speech-language-services |
| Configure private endpoints for Microsoft Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-private-link |
| Add and configure connections in Microsoft Foundry projects | https://learn.microsoft.com/en-us/azure/foundry/how-to/connections-add |
| Create and manage prompt agents with VS Code Toolkit | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/create-prompt-agent-visual-studio-code |
| Enable diagnostic logging for Microsoft Foundry resources | https://learn.microsoft.com/en-us/azure/foundry/how-to/diagnostic-logging |
| Run evaluations from Microsoft Foundry portal | https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app |
| View and analyze evaluation results in Foundry portal | https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-results |
| Enable managed virtual networks for Microsoft Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/managed-virtual-network |
| Configure health and performance alerts for Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/stay-informed-service-health |
| Use insights scans to detect recurring agent issues | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/agent-insights |
| Configure and run benchmark evaluations in Foundry | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/benchmark-evaluations |
| Evaluate deployed interactions via Foundry SDK | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/cloud-evaluation-deployed-interactions |
| Configure continuous and scheduled agent evaluations | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/continuous-scheduled-evaluation |
| Use the Foundry evaluation dataset JSONL schema | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/evaluation-dataset-schema |
| Prepare and structure Foundry evaluation datasets | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/evaluation-datasets |
| Configure and interpret the Foundry Agent Monitoring Dashboard | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard |
| Set up human evaluation for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/human-evaluation |
| Configure end user feedback logging with OpenTelemetry | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/log-end-user-feedback |
| Set up project-level monitoring for Foundry agents and models | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/monitor-project |
| Analyze agent traces with Trace Replay in Foundry | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-replay |
| Configure tracing for Microsoft Foundry AI agents | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-setup |
| Configure and use Azure OpenAI v1 API in Foundry | https://learn.microsoft.com/en-us/azure/foundry/openai/api-version-lifecycle |
| Use model router API endpoints, fields, and errors | https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router-reference |
| Configure GPT-Live events and session settings | https://learn.microsoft.com/en-us/azure/foundry/openai/gpt-live-reference |
| Automate Azure OpenAI deployments and TPM quota settings | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/automate-quota-deployments |
| Configure Azure OpenAI image generation models | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/dall-e |
| Configure GPT-Live delegation and client actions | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/gpt-live-delegation |
| Deploy and configure Microsoft Foundry model router | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-configure |
| Configure per-request routing controls in model router | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-routing-controls |
| Configure session affinity for Foundry model router | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-session-affinity |
| Monitor model router cost, latency, and routing | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/monitor-model-router |
| Update apps to GA Realtime API protocol | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/realtime-audio-preview-api-migration-guide |
| Configure GPT Realtime API session settings | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/realtime-audio-session-configuration |
| Create and manage reusable skills for Responses API shell | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/skills |
| Configure spillover traffic management for provisioned Azure OpenAI deployments | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/spillover-traffic-management |
| Monitor Azure OpenAI Foundry with Azure Monitor | https://learn.microsoft.com/en-us/azure/foundry/openai/monitor-openai-reference |
| Configure Azure OpenAI Realtime API events in Foundry | https://learn.microsoft.com/en-us/azure/foundry/openai/realtime-audio-reference |
| Delete a voice agent conversation and stored data | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-conversations-delete-agent-conversation |
| Get metadata for merged voice agent call recordings | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-conversations-get-agent-conversation-audio |
| List items in a voice agent conversation history | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-conversations-list-agent-conversation-items |
| List stored conversations for a Foundry voice agent | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-conversations-list-agent-conversations |
| Retrieve detailed optimization candidates with skill results | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-optimization-job-candidates-get-candidate |
| List optimization candidates and understand baseline behavior | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-optimization-job-candidates-list-candidates |
| Promote optimization candidates to Foundry agents safely | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-optimization-job-candidates-promote-candidate |
| Create agent optimization jobs with idempotent retries | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-optimization-jobs-create |
| Download optimization job and candidate files via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-optimization-jobs-download-file |
| List files and directories in agent session sandboxes | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-session-files-list-session-files |
| Create telephony bindings for Foundry voice agents | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-telephony-create-telephony-binding |
| Configure outbound telephony call jobs for voice agents | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-telephony-create-telephony-call-job |
| Delete telephony bindings with SIP opt-in requirements | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-telephony-delete-telephony-binding |
| End active inbound telephony calls with SIP preview | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-telephony-end-telephony-call |
| Configure and replace telephony transfer targets for agents | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-telephony-replace-telephony-transfer-targets |
| Transfer active inbound telephony calls to configured targets | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-telephony-transfer-telephony-call |
| Update telephony bindings with SIP preview constraints | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-telephony-update-telephony-binding |
| Disable Foundry agents and drain active sessions | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-disable-agent |
| Enable Foundry agents to accept new sessions | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-enable-agent |
| Get details of hosted agent sessions by name and ID | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-get-session |
| List hosted sessions for a Foundry agent endpoint | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-list-sessions |
| Get default settings for publishing agents to Microsoft 365 | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/microsoft365-publishing-get-microsoft365-publish-defaults |
| Configure text watermarking for Foundry model deployments | https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/content-safety/enable-text-watermarking-gpt-models |
