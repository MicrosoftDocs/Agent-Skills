# Microsoft Foundry — Integrations & Coding Patterns

> This is a reference file for the main [SKILL.md](SKILL.md). This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Use the Foundry hosted-agent token service for downstream calls | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agent-token-service |
| Use long-running AgentServer SDK APIs in Foundry | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/long-running-agent-reference |
| Handle native Activity protocol in Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/native-activity-adapter |
| Add protocol adapters to Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/add-protocol-adapter |
| Connect external model gateways to Foundry Agent Service | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/ai-gateway |
| Build real-time voice agents on Foundry using invocations_ws | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/build-voice-agent |
| Use cancel routes for long-running Foundry agent turns | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/cancel-hosted-agent-turn |
| Connect browser audio to voice agents via WebRTC | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/connect-voice-agent-webrtc |
| Connect Foundry agents to Foundry IQ knowledge bases via MCP | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/foundry-iq-connect |
| Host native Agent2Agent servers with Foundry A2A passthrough | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/host-agent-to-agent-server |
| Enable agent optimizer integration for hosted agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/make-agent-optimizer-ready |
| Send image input to Foundry voice agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/send-image-input-voice-agent |
| Stream long-running Foundry agent output with reconnect | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/stream-with-reconnect |
| Integrate Foundry agents with external A2A agent endpoints | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/agent-to-agent |
| Connect Foundry IQ search indexes to agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/ai-search |
| Integrate Azure Speech MCP tool with Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/azure-ai-speech |
| Integrate Azure Functions as tools for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/azure-functions |
| Use Bing grounding tools with Foundry agents API | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/bing-tools |
| Automate browser tasks with Foundry Browser tool | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/browser-automation |
| Use Code Interpreter tool in Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/code-interpreter |
| Configure computer use tool for UI automation | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/computer-use |
| Use connector-powered managed MCP servers with Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/connectors |
| Connect Foundry agents to Fabric IQ data | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/fabric-iq |
| Configure Foundry file search tool with code samples | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/file-search |
| Generate images via Foundry Agent image tool | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/image-generation |
| Integrate Foundry agents with MCP server endpoints | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/model-context-protocol |
| Connect OpenAPI tools and auth methods to Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/openapi |
| Use reminder_preview tool for self-scheduling agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/reminder-tool |
| Ground Foundry agents with SharePoint content | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/sharepoint |
| Connect Foundry hosted agents to toolboxes over MCP | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/use-toolbox-hosted-agent |
| Configure and use the web search tool in Foundry Agent Service | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/web-search |
| Integrate Foundry agents with Work IQ for M365 | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/work-iq |
| Forward user tokens to Foundry hosted-agent code | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-on-behalf-of-flow |
| Integrate Teams Phone or Twilio with voice agents | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/voice-agent-telephony-channels |
| Connect Foundry voice agents to SIP telephony | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/voice-agent-telephony-channels-sip |
| Call Foundry Responses API from application code | https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/responses-api |
| Implement endpoint-based custom evaluators on your infra | https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/endpoint-based-evaluators |
| Run Programmed Training reinforcement learning recipes | https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/programmed-training/quickstart |
| Use the Programmed Training Python SDK cheatsheet | https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/programmed-training/sdk-cheatsheet |
| Generate text with Foundry Models via Responses API | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/generate-responses |
| Deploy and call Hugging Face models in Microsoft Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/hugging-face-models |
| Call Foundry reasoning models via Chat Completions | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-chat-reasoning |
| Deploy and integrate Claude models with Foundry apps | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-claude |
| Deploy and call MAI image models in Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-mai-image |
| Deploy and call Microsoft-Decision-1.1 in Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-microsoft-decision |
| Deploy and call DeepSeek reasoning models in Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/tutorials/get-started-deepseek-r1 |
| Integrate third-party safety guardrails with Foundry | https://learn.microsoft.com/en-us/azure/foundry/guardrails/third-party-integrations |
| Route Foundry managed network traffic to on-premises | https://learn.microsoft.com/en-us/azure/foundry/how-to/access-on-premises-resources |
| Enable Baseten on Foundry and manage quotas | https://learn.microsoft.com/en-us/azure/foundry/how-to/baseten/enable-and-deploy-models |
| Deploy LoRA adapters on Foundry managed compute | https://learn.microsoft.com/en-us/azure/foundry/how-to/deploy-lora-managed-compute |
| Host Microsoft Agent Framework agents as Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/framework-hosted-agents |
| Integrate LangChain and LangGraph with Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/langchain |
| Connect LangGraph agents to Foundry Agent Service | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/langchain-agents |
| Add Foundry long-term Memory to LangChain apps | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/langchain-memory |
| Use LangChain with Foundry models and vector search | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/langchain-models |
| Load Foundry Toolbox tools into LangChain agents | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/langchain-toolbox |
| Trace LangChain apps with Foundry and Azure Monitor | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/langchain-traces |
| Run AI Red Teaming Agent scans locally | https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/run-scans-ai-red-teaming-agent |
| Deploy and test CxrReportGen Premium in Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/healthcare-ai/deploy-cxrreportgen-premium |
| Deploy and test MedImageInsight Premium in Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/healthcare-ai/deploy-medimageinsight-premium |
| Deploy and test MedImageParse Premium in Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/healthcare-ai/deploy-medimageparse-premium |
| Fine-tune premium healthcare AI models in Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/healthcare-ai/fine-tune-premium-healthcare-models |
| Migrate Azure AI Inference SDK calls to OpenAI SDK | https://learn.microsoft.com/en-us/azure/foundry/how-to/model-inference-to-openai-migration |
| Set up Azure Key Vault connections for Foundry | https://learn.microsoft.com/en-us/azure/foundry/how-to/set-up-key-vault-connection |
| Create Voice Live agents using Foundry hosted conversation engines | https://learn.microsoft.com/en-us/azure/foundry/how-to/voice-first-with-hosted-agent |
| Use Foundry MCP Server tools via prompts | https://learn.microsoft.com/en-us/azure/foundry/mcp/available-tools |
| Integrate custom MCP servers with Foundry Agent Service | https://learn.microsoft.com/en-us/azure/foundry/mcp/build-your-own-mcp-server |
| Evaluate recorded voice conversations with Foundry SDK | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/cloud-evaluation-audio-conversations |
| Evaluate datasets with Foundry SDK cloud evaluations | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/cloud-evaluation-datasets |
| Evaluate models and agents with Foundry SDK | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/cloud-evaluation-targets |
| Use enterprise connected models in Foundry evaluations | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/evaluate-admin-connected-models |
| Instrument Foundry agents with client-side OpenTelemetry tracing | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-client-side |
| Configure OpenTelemetry tracing for AI agent frameworks | https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-framework |
| Implement Azure OpenAI chat completions in apps | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/chatgpt |
| Call Azure OpenAI Decisions API with SDKs | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/decisions |
| Call o3-deep-research via Azure OpenAI Responses API | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/deep-research |
| Fine-tune Azure OpenAI tool calling behavior | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/fine-tuning-functions |
| Use function calling with Foundry chat models | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/function-calling |
| Connect and stream audio with GPT-Live WebSockets | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/gpt-live |
| Integrate GPT‑Live audio via WebRTC | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/gpt-live-webrtc |
| Call Azure OpenAI vision-enabled chat models via API | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/gpt-with-vision |
| Configure JSON mode responses for Azure OpenAI | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/json-mode |
| Integrate model router with agents and coding tools | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-agents |
| Use model router with Azure AI Gateway aliases | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-ai-gateway |
| Call Foundry model router with multiple APIs | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-apis |
| Optimize latency with predicted outputs in Azure OpenAI | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/predicted-outputs |
| Use GPT Realtime API for speech and audio | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/realtime-audio |
| Use GPT Realtime API over SIP | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/realtime-audio-sip |
| Stream GPT Realtime audio via WebRTC | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/realtime-audio-webrtc |
| Connect to GPT Realtime API via WebSockets | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/realtime-audio-websockets |
| Use Azure OpenAI Responses API with tools and agents | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses |
| Implement multi-agent orchestration with Responses API | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses-multi-agent |
| Run shell commands with Azure OpenAI Responses API | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/shells |
| Define and use structured outputs with Azure OpenAI | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/structured-outputs |
| Use tool search with Azure OpenAI Responses API | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/tool-search |
| Use WebSocket mode with Azure OpenAI Responses API | https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/websockets |
| Use Azure OpenAI image and audio REST APIs (GA) | https://learn.microsoft.com/en-us/azure/foundry/openai/reference |
| Use Azure OpenAI image and audio REST APIs (preview) | https://learn.microsoft.com/en-us/azure/foundry/openai/reference-preview |
| Use Azure OpenAI image, audio, and video REST APIs (preview) | https://learn.microsoft.com/en-us/azure/foundry/openai/reference-preview-latest |
| Use Azure OpenAI SDKs across supported languages | https://learn.microsoft.com/en-us/azure/foundry/openai/supported-languages |
| Use Azure OpenAI transcription models for speech to text | https://learn.microsoft.com/en-us/azure/foundry/openai/whisper-quickstart |
| Get audio metadata for a voice agent conversation item | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-conversations-get-agent-conversation-audio-item |
| Stream audio for a voice agent conversation item | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-conversations-get-agent-conversation-audio-item-content |
| Get generated audio metadata for a voice agent conversation item | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-conversations-get-agent-conversation-generated-audio-item |
| Stream generated audio for a voice agent conversation item | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-conversations-get-agent-conversation-generated-audio-item-content |
| Retrieve a specific voice agent conversation item via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-conversations-get-agent-conversation-item |
| Retrieve a specific voice agent conversation response | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-conversations-get-agent-conversation-response |
| List output items from a voice agent conversation response | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-conversations-list-agent-conversation-response-items |
| List model responses in a voice agent conversation | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-conversations-list-agent-conversation-responses |
| Delete a stored Live voice agent conversation | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-live-conversations-delete-live-agent-conversation |
| Get a stored Live voice agent conversation | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-live-conversations-get-live-agent-conversation |
| Get merged stereo recording metadata for a Live conversation | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-live-conversations-get-live-agent-conversation-audio |
| Stream merged stereo WAV recording for a Live conversation | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-live-conversations-get-live-agent-conversation-audio-content |
| Get audio metadata for a Live conversation item | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-live-conversations-get-live-agent-conversation-audio-item |
| Stream captured speech audio for a Live conversation item | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-live-conversations-get-live-agent-conversation-audio-item-content |
| Get a specific item from a Live voice agent conversation | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-live-conversations-get-live-agent-conversation-item |
| List items in a stored Live voice agent conversation | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-live-conversations-list-live-agent-conversation-items |
| List stored Live voice agent conversations | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-endpoint-live-conversations-list-live-agent-conversations |
| Cancel an Agent Insights run using REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-insight-monitors-cancel-run |
| Create an Agent Insights monitor using REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-insight-monitors-create |
| Start an Agent Insights run via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-insight-monitors-create-run |
| Delete an Agent Insights monitor and its data | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-insight-monitors-delete |
| Get details of an Agent Insights monitor | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-insight-monitors-get |
| Get full insight details from an Agent Insights monitor | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-insight-monitors-get-insight |
| Get details of an Agent Insights run | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-insight-monitors-get-run |
| List Agent Insights monitors via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-insight-monitors-list |
| List current insights for an Agent Insights monitor | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-insight-monitors-list-insights |
| List Agent Insights runs for a monitor | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-insight-monitors-list-runs |
| Reset summary and state for an Agent Insights monitor | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-insight-monitors-reset |
| Update an Agent Insights monitor configuration | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-insight-monitors-update |
| Update lifecycle status of an Agent Insights insight | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-insight-monitors-update-insight |
| Create invocations for Foundry hosted agents | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-invocations-create-agent-invocation |
| Retrieve OpenAPI specs for Foundry agent invocations | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-invocations-get-agent-invocation-open-api-spec |
| Delete optimization jobs and candidate artifacts | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-optimization-jobs-delete |
| Download files from Foundry agent session sandboxes | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-session-files-download-session-file |
| List configured telephony transfer targets for agents | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-telephony-get-telephony-transfer-targets |
| Connect to hosted voice conversation engines via WebSocket | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agent-voice-conversation-engine-connect-endpoint-voice-conversation-engine |
| Download code zips for hosted Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-download-agent-code |
| List versions of Foundry agents via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-list-agent-versions |
| List Foundry agents with pagination via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/agents-list-agents |
| Create assistants using Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/assistants-create-assistant |
| Delete assistants through Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/assistants-delete-assistant |
| Retrieve assistant details via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/assistants-get-assistant |
| List assistants via Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/assistants-list-assistants |
| Update assistants with Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/assistants-modify-assistant |
| Generate speech audio using Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/audio-create-speech |
| Create speech-to-text transcriptions via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/audio-create-transcription |
| Create audio translations with Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/audio-create-translation |
| Cancel batch jobs using Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/batches-cancel-batch |
| Create batch processing jobs via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/batches-create-batch |
| List batch jobs using Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/batches-list-batches |
| Retrieve batch job status and details via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/batches-retrieve-batch |
| Cancel background model responses using REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/cancel-response |
| Delete chat completion resources via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/chat-generated-delete-chat-completion |
| Get messages for a chat completion via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/chat-generated-get-chat-completion-messages |
| List chat completion resources via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/chat-generated-list-chat-completions |
| Retrieve checkpoint metadata using Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/checkpoints-get |
| List training and sampler checkpoints via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/checkpoints-list |
| Save training checkpoints via Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/checkpoints-save |
| Save sampler-compatible weights using REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/checkpoints-save-sampler-weights |
| Compact Azure Foundry conversations via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/compactconversation |
| Create text completions via Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/completions-create-completion |
| Retrieve connection configuration via Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/connections-get |
| Get connection details including credentials via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/connections-get-with-credentials |
| List project connections and filters via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/connections-list |
| Create containers using Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/containers-create-container |
| Upload container files (multipart and JSON) via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/containers-create-container-file-multipart-containers-create-container-file-json |
| Delete containers via Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/containers-delete-container |
| Delete container files using Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/containers-delete-container-file |
| List files within containers via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/containers-list-container-files |
| List containers in Foundry via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/containers-list-containers |
| Retrieve container metadata using REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/containers-retrieve-container |
| Retrieve container file metadata via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/containers-retrieve-container-file |
| Download container file content via Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/containers-retrieve-container-file-content |
| Create conversation resources using REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/create-conversation |
| Use Azure Foundry REST API to create conversation items | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/create-conversation-items |
| Create individual memory items in a store via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/create-memory |
| Create Azure Foundry memory stores with REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/create-memory-store |
| Create or update skills via Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/create-or-update-routine |
| Create Azure Foundry model responses with REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/create-response |
| Create new skill versions from uploaded files via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/create-skill-version-create-skill-version-from-files |
| Create a new toolbox version using REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/create-toolbox-version |
| Call Azure Foundry REST API to cancel data generation jobs | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/data-generation-jobs-cancel |
| Create data generation jobs via Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/data-generation-jobs-create |
| Call Azure Foundry REST API to delete data generation jobs | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/data-generation-jobs-delete |
| Get data generation job status using Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/data-generation-jobs-get |
| List data generation jobs with Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/data-generation-jobs-list |
| Create or update Azure Foundry dataset versions | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/datasets-create-or-update-version |
| Delete a specific Azure Foundry dataset version | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/datasets-delete-version |
| Get a specific Azure Foundry dataset version | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/datasets-get-version |
| List latest Azure Foundry dataset versions | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/datasets-list-latest |
| List all versions of an Azure Foundry dataset | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/datasets-list-versions |
| Start or retrieve pending Azure Foundry dataset uploads | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/datasets-start-pending-upload-version |
| Delete conversations from projects via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/delete-conversation |
| Use Azure Foundry REST API to delete a conversation item | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/delete-conversation-item |
| Delete individual memory items via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/delete-memory |
| Delete memory stores using Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/delete-memory-store |
| Delete Azure Foundry model responses via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/delete-response |
| Delete skills and versions via Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/delete-routine |
| Delete scoped memories from a memory store via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/delete-scope-memories |
| Delete specific skill versions using Skills REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/delete-skill-version |
| Delete a toolbox and all versions via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/delete-toolbox |
| Delete a specific toolbox version via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/delete-toolbox-version |
| Get details of an Azure Foundry deployment | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/deployments-get |
| List Azure Foundry model deployments via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/deployments-list |
| Disable skills from running using REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/disable-routine |
| Queue asynchronous routine dispatches via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/dispatch-routine-async |
| Use Azure Foundry REST API to create embeddings | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/embeddings-create-embedding |
| Enable routines for dispatch using Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/enable-routine |
| Cancel Azure Foundry evaluation runs via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evals-cancel-eval-run |
| Use Azure Foundry REST API to create evaluations | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evals-create-eval |
| Create evaluation runs with Azure Foundry Evals REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evals-create-eval-run |
| Use Azure Foundry REST API to delete evaluations | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evals-delete-eval |
| Use Azure Foundry REST API to delete evaluation runs | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evals-delete-eval-run |
| Use Azure Foundry REST API to get evaluations | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evals-get-eval |
| Retrieve evaluation run status via Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evals-get-eval-run |
| Use Azure Foundry REST API to get evaluation run output items | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evals-get-eval-run-output-item |
| Use Azure Foundry REST API to list evaluation run output items | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evals-get-eval-run-output-items |
| Use Azure Foundry REST API to list evaluations | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evals-list-evals |
| Use Azure Foundry REST API to list evaluation runs | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evals-list-runs |
| Use Azure Foundry REST API to update evaluations | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evals-update-eval |
| Create or update evaluation rules via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluation-rules-create-or-update |
| Delete Azure Foundry evaluation rules programmatically | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluation-rules-delete |
| Retrieve a specific Azure Foundry evaluation rule | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluation-rules-get |
| List evaluation rules in Azure Foundry projects | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluation-rules-list |
| Create or replace Azure Foundry evaluation taxonomies | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluation-taxonomies-create |
| Delete Azure Foundry evaluation taxonomies programmatically | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluation-taxonomies-delete |
| Get Azure Foundry evaluation taxonomy definitions | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluation-taxonomies-get |
| List Azure Foundry evaluation taxonomies via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluation-taxonomies-list |
| Update Azure Foundry evaluation taxonomies via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluation-taxonomies-update |
| Cancel evaluator generation jobs via Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluator-generation-jobs-cancel |
| Create evaluator generation jobs using Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluator-generation-jobs-create |
| Delete evaluator generation jobs through REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluator-generation-jobs-delete |
| Get details of Azure Foundry evaluator generation jobs | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluator-generation-jobs-get |
| List evaluator generation jobs via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluator-generation-jobs-list |
| Create new evaluator versions via Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluators-create-version |
| Delete evaluator versions via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluators-delete-version |
| Get evaluator SAS credentials via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluators-get-credentials |
| Retrieve specific evaluator versions and handle 404 | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluators-get-version |
| List diagnostics and publication lineage for evaluators | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluators-list-diagnostics |
| Use REST API to list latest evaluator versions | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluators-list-latest-versions |
| Use REST API to list evaluator versions | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluators-list-versions |
| Start or fetch pending evaluator uploads via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluators-start-pending-upload |
| Update evaluator versions using Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/evaluators-update-version |
| Create files via Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/files-create-file |
| Delete files by identifier through REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/files-delete-file |
| Download files using Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/files-download-file |
| List project files using Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/files-list-files |
| Retrieve file metadata and content via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/files-retrieve-file |
| Cancel fine-tuning jobs via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-cancel-fine-tuning-job |
| Create fine-tuning checkpoint permissions using REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-create-fine-tuning-checkpoint-permission |
| Create fine-tuning jobs via Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-create-fine-tuning-job |
| Delete fine-tuning checkpoint permissions via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-delete-fine-tuning-checkpoint-permission |
| List fine-tuning checkpoint permissions via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-list-fine-tuning-checkpoint-permissions |
| List fine-tuning events via Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-list-fine-tuning-events |
| List fine-tuning job checkpoints using REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-list-fine-tuning-job-checkpoints |
| List paginated fine-tuning jobs through REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-list-paginated-fine-tuning-jobs |
| Pause fine-tuning jobs using REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-pause-fine-tuning-job |
| Resume fine-tuning jobs via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-resume-fine-tuning-job |
| Retrieve fine-tuning job details using REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-retrieve-fine-tuning-job |
| Create fine-tuning sessions and allocate GPU engines | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-sessions-create |
| Delete fine-tuning sessions and cleanup resources | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-sessions-delete |
| Get fine-tuning session information via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-sessions-get |
| Send heartbeat to keep fine-tuning sessions active | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-sessions-heartbeat |
| List fine-tuning sessions with offset pagination | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-sessions-list |
| Unload fine-tuning sessions from GPU engines via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/fine-tuning-sessions-unload |
| Retrieve conversation metadata via Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/get-conversation |
| Use Get conversation item REST API in Azure Foundry | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/get-conversation-item |
| Retrieve a memory item from a store via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/get-memory |
| Get memory store configuration via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/get-memory-store |
| Retrieve Azure Foundry model responses via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/get-response |
| Retrieve skill configuration using Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/get-routine |
| Download default skill version content as ZIP via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/get-skill-content |
| Retrieve specific skill versions via Skills REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/get-skill-version |
| Download ZIP content for specific skill versions via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/get-skill-version-content |
| Retrieve toolbox configuration using REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/get-toolbox |
| Retrieve a specific toolbox version via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/get-toolbox-version |
| Poll and retrieve memory update results via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/get-update-result |
| Run graders for fine-tuning via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/graders-run-grader |
| Validate graders in fine-tuning using REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/graders-validate-grader |
| Call Azure Foundry REST API to create images | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/images-create-image |
| Use REST API to create image edits in Azure Foundry | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/images-create-image-edit-multipart-images-create-image-edit-json |
| Create image variations via Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/images-create-image-variation |
| Create or update index versions with Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/indexes-create-or-update-version |
| Delete index versions and interpret 204 responses | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/indexes-delete-version |
| Retrieve specific index versions using Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/indexes-get-version |
| List latest index versions via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/indexes-list-latest |
| List all index versions using REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/indexes-list-versions |
| Generate evaluation insights via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/insights-generate |
| Retrieve a specific insights report using REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/insights-get |
| Use Insights REST API to list evaluation reports | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/insights-list |
| Invoke latest toolbox version through MCP endpoint | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/invoke-latest-toolbox-mcp |
| Use Azure Foundry REST API to list conversation items | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/list-conversation-items |
| List conversation resources via Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/list-conversations |
| List input items for a response via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/list-input-items |
| List memory items from a store using REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/list-memories |
| List available memory stores via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/list-memory-stores |
| List stored model responses via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/list-responses |
| List prior routine runs via Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/list-routine-runs |
| List available skills in an Azure Foundry project | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/list-routines |
| List versions for a skill via Skills REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/list-skill-versions |
| List versions of a toolbox via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/list-toolbox-versions |
| List available toolboxes in an Azure Foundry project | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/list-toolboxes |
| Generate Microsoft Teams app packages for Foundry agents | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/microsoft365-publishing-get-microsoft365-app-package |
| Publish Foundry agents as Microsoft 365/Teams apps | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/microsoft365-publishing-publish-agent-to-microsoft365 |
| Create Azure Foundry model versions asynchronously with REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/models-create-async |
| Delete Azure Foundry model versions via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/models-delete-version |
| Retrieve Azure Foundry model version details via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/models-get-version |
| List latest Azure Foundry model versions via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/models-list-latest |
| List all versions of Azure Foundry models via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/models-list-versions |
| Start or retrieve pending uploads for Azure Foundry model versions | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/models-start-pending-upload |
| Update Azure Foundry model versions via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/models-update-version |
| Create content moderations with Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/moderations-create-moderation |
| Delete OpenAI models by ID using REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/open-ai-models-delete-model |
| List OpenAI models in Azure Foundry via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/open-ai-models-list-models |
| Retrieve OpenAI model details via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/open-ai-models-retrieve-model |
| Poll fine-tuning operation status via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/operations-get |
| Use REST to accept Azure Foundry Realtime SIP calls | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/realtime-accept-realtime-call |
| Create WebRTC Realtime calls with Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/realtime-create-realtime-call |
| Create short-lived Realtime client secrets via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/realtime-create-realtime-client-secret |
| Create Realtime sessions via Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/realtime-create-realtime-session |
| Create transcription sessions with Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/realtime-create-realtime-transcription-session |
| Generate Realtime translation client secrets via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/realtime-create-realtime-translation-client-secret |
| Use REST to end Azure Foundry Realtime calls | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/realtime-hangup-realtime-call |
| Transfer SIP calls via Azure Foundry Realtime REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/realtime-refer-realtime-call |
| Decline SIP calls using Azure Foundry Realtime REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/realtime-reject-realtime-call |
| Submit and configure Azure Foundry redteam runs | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/red-teams-create |
| Retrieve Azure Foundry redteam configuration details via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/red-teams-get |
| List available redteam configurations in Azure Foundry via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/red-teams-list |
| Generate completions from sampler checkpoints via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/sampling-sample |
| Create or update Azure Foundry schedules with REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/schedules-create-or-update |
| Delete schedules using Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/schedules-delete |
| Retrieve Azure Foundry schedule resources via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/schedules-get |
| Retrieve schedule run details using Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/schedules-get-run |
| List schedules with Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/schedules-list |
| List schedule runs using REST filters | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/schedules-list-runs |
| Search memory stores via Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/search-memories |
| Delete skills and versions using Skills REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/skills-delete-skill |
| Retrieve skill configuration via Skills REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/skills-get-skill |
| List skills via Azure Foundry Skills REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/skills-list-skills |
| Cancel Azure Foundry telephony campaigns via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/telephony-campaigns-cancel |
| Create or replace Azure Foundry telephony campaigns | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/telephony-campaigns-create |
| Delete Azure Foundry telephony campaigns via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/telephony-campaigns-delete |
| Retrieve Azure Foundry telephony campaign details | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/telephony-campaigns-get |
| Monitor Azure Foundry telephony campaign operations | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/telephony-campaigns-get-operation |
| List Azure Foundry telephony campaigns via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/telephony-campaigns-list |
| List validation errors for Azure telephony campaigns | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/telephony-campaigns-list-validation-errors |
| Cancel an assistant run via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-cancel-run |
| Create messages in Azure Foundry threads | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-create-message |
| Create runs for Azure Foundry assistants threads | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-create-run |
| Create assistant threads via Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-create-thread |
| Create a thread and run in one REST call | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-create-thread-and-run |
| Delete a thread message via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-delete-message |
| Delete a thread via Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-delete-thread |
| Get message details from Azure Foundry threads | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-get-message |
| Retrieve run status in Azure Foundry threads | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-get-run |
| Get run step details in Azure Foundry threads | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-get-run-step |
| Retrieve a thread using Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-get-thread |
| List messages in Azure Foundry threads | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-list-messages |
| List run steps in Azure Foundry threads | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-list-run-steps |
| List assistant runs for a thread via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-list-runs |
| Modify a thread message via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-modify-message |
| Update runs in Azure Foundry assistants threads | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-modify-run |
| Update a thread with Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-modify-thread |
| Submit tool outputs to runs in Azure Foundry | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/threads-submit-tool-ouputs-to-run |
| Submit mini-batch for forward-only training pass | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/training-forward |
| Submit mini-batch for combined forward-backward pass | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/training-forward-backward |
| Issue optimizer step for LoRA training via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/training-optimizer-step |
| Update conversation properties using REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/update-conversation |
| Start memory store update operations using REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/update-memories |
| Update memory item content and metadata via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/update-memory |
| Update Azure Foundry memory store settings via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/update-memory-store |
| Update skill configuration using Skills REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/update-skill |
| Update toolbox default version pointer via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/update-toolbox |
| Add a part to an upload via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/uploads-add-upload-part |
| Cancel an ongoing upload via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/uploads-cancel-upload |
| Complete Foundry REST upload operations | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/uploads-complete-upload |
| Create an upload session via Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/uploads-create-upload |
| Cancel Azure Foundry vector store file batch via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-cancel-vector-store-file-batch |
| Create a vector store using Azure Foundry REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-create-vector-store |
| Create vector store file using Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-create-vector-store-file |
| Create a vector store file batch via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-create-vector-store-file-batch |
| Delete a vector store via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-delete-vector-store |
| Delete Azure Foundry vector store file by ID | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-delete-vector-store-file |
| Retrieve a vector store by identifier via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-get-vector-store |
| Retrieve Azure Foundry vector store file metadata | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-get-vector-store-file |
| Get a vector store file batch by identifier | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-get-vector-store-file-batch |
| List files in Azure Foundry vector store batch | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-list-files-in-vector-store-batch |
| List Azure Foundry vector store files via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-list-vector-store-files |
| List vector stores in Azure Foundry via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-list-vector-stores |
| Update vector store configuration using REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-modify-vector-store |
| Retrieve Azure Foundry vector store file content | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-retrieve-vector-store-file-content |
| Search Azure Foundry vector store via REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-search-vector-store |
| Update Azure Foundry vector store file attributes | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/vector-stores-update-vector-store-file-attributes |
| Create video with Azure Foundry video generation API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/video-generation-create-video |
| Create custom video character via Azure Foundry API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/video-generation-create-video-character |
| Create video edits with Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/video-generation-create-video-edit-multipart-video-generation-create-video-edit-json |
| Extend videos using Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/video-generation-create-video-extend-multipart-video-generation-create-video-extend-json |
| Create video remix using Azure Foundry REST API | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/video-generation-create-video-remix |
| Delete Azure Foundry generated video by identifier | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/video-generation-delete-video |
| Retrieve Azure Foundry video metadata via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/video-generation-get-video |
| Retrieve Azure Foundry video character by ID | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/video-generation-get-video-character |
| List Azure Foundry generated videos via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/video-generation-list-videos |
| Retrieve Azure Foundry video content via REST | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/video-generation-retrieve-video-content |
| Connect to GPT Live voice agents via WebSocket | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/voice-agent-live-web-socket-connect-live-voice-agent |
| Connect to Foundry voice agents via WebSocket | https://learn.microsoft.com/en-us/azure/foundry/reference/rest/voice-agent-web-socket-connect-voice-agent |
| Use Live voice agent client events in Foundry | https://learn.microsoft.com/en-us/azure/foundry/reference/voice-agent-live-client-events |
| Use Live voice agent event models in Foundry | https://learn.microsoft.com/en-us/azure/foundry/reference/voice-agent-live-models |
| Process Live voice agent server events in Foundry | https://learn.microsoft.com/en-us/azure/foundry/reference/voice-agent-live-server-events |
| Send realtime client events to Foundry voice agents | https://learn.microsoft.com/en-us/azure/foundry/reference/voice-agent-realtime-client-events |
| Reference Foundry realtime voice event models | https://learn.microsoft.com/en-us/azure/foundry/reference/voice-agent-realtime-models |
| Handle realtime server events from Foundry voice agents | https://learn.microsoft.com/en-us/azure/foundry/reference/voice-agent-realtime-server-events |
| Use Foundry voice agent WebSocket APIs | https://learn.microsoft.com/en-us/azure/foundry/reference/voice-agent-websocket-api-reference |
