---
name: azure-iot-operations
description: Expert knowledge for Azure IoT Operations development including troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. Use when deploying IoT Ops on Arc/Kubernetes, building MQTT/OPC UA graphs, configuring connectors, or securing TLS/RBAC, and other Azure IoT Operations related development tasks. Not for Azure IoT (use azure-iot), Azure IoT Hub (use azure-iot-hub), Azure IoT Edge (use azure-iot-edge), Azure Defender For Iot (use azure-defender-for-iot).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-20"
  generator: "docs2skills/1.0.0"
---
# Azure IoT Operations Skill

This skill provides expert guidance for Azure IoT Operations. Covers troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Troubleshooting | L37-L49 | Diagnosing and fixing Azure IoT Operations issues: connector/inference errors, WASM debugging, private connectivity, MCP deployment, health codes, known issues, and troubleshooting tools. |
| Best Practices | L50-L57 | Best practices for production-ready Azure IoT edge: deployment guidelines, high availability MQTT broker design, persistent state store usage, and OPC UA server health monitoring. |
| Decision Making | L58-L68 | Guidance on sizing and architecting Azure IoT Operations, choosing data flow vs graphs, MQTT broker diagnostics/persistence/buffering, and OPC UA asset discovery strategies. |
| Architecture & Design Patterns | L69-L93 | Patterns for building IoT data flow graphs and pipelines: routing, aggregation, prediction, alarms, media inference, OPC UA, networking, and unified namespace design. |
| Limits & Quotas | L94-L102 | Planning resource usage, storage, and data retention, handling large files and media storage, and understanding MQTT broker feature/packet limits in Azure IoT Operations. |
| Security | L103-L124 | Securing Azure IoT Operations: certificates, TLS, MQTT/OPC UA authz/authn, MCP access control, RBAC, network policies, private connectivity, secrets, and image integrity. |
| Configuration | L125-L167 | Configuring IoT Operations runtime: data flow graphs, endpoints, buffering, MQTT/OPC UA/media connectors, schema registry, observability, metrics, and health/status reporting. |
| Integrations & Coding Patterns | L168-L201 | Patterns and code to integrate Azure IoT Operations with MQTT, WASM, ML/ONNX, state stores, OPC UA, HTTP/REST, SQL/SSE, OpenTelemetry, Fabric RTI, and MCP tools for data flows and actions |
| Deployment | L202-L221 | Deploying, upgrading, cloning, and managing Azure IoT Operations on Kubernetes/Arc (incl. gov/private networks), plus image mirroring, MCP/Dapr/WASM deployment, and cleanup/licensing. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Troubleshoot Azure IoT Operations inference connector issues | https://learn.microsoft.com/en-us/azure/iot-operations/ai/inference-connector/troubleshoot-inference-connector |
| Debug Azure IoT WASM modules in VS Code | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/howto-debug-wasm-modules |
| Troubleshoot private connectivity issues in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/manage-layered-network/howto-troubleshoot-private-connectivity |
| Troubleshoot MCP deployment and connection issues | https://learn.microsoft.com/en-us/azure/iot-operations/manage-model-context-protocol/troubleshoot-mcp |
| Interpret Azure IoT Operations health reason codes | https://learn.microsoft.com/en-us/azure/iot-operations/reference/health-status-reason-codes |
| Resolve common Azure IoT Operations issues | https://learn.microsoft.com/en-us/azure/iot-operations/troubleshoot/iot-operations-faq |
| Handle known issues in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/troubleshoot/known-issues |
| Use tools to troubleshoot Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/troubleshoot/tips-tools |
| Diagnose and resolve Azure IoT Operations issues | https://learn.microsoft.com/en-us/azure/iot-operations/troubleshoot/troubleshoot |

### Best Practices
| Topic | URL |
|-------|-----|
| Apply production deployment guidelines for Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/deploy-iot-ops/concept-production-guidelines |
| Design highly available edge apps with Azure IoT Operations MQTT broker | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/overview-edge-apps |
| Use Azure IoT Operations state store for persistent edge data | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/overview-state-store |
| Use heartbeat monitoring for OPC UA server health | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/concept-opc-ua-server-heartbeat-monitoring |

### Decision Making
| Topic | URL |
|-------|-----|
| Choose between data flows and data flow graphs in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/overview-dataflow-comparison |
| Use production deployment examples to size Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/deploy-iot-ops/concept-production-examples |
| Plan Azure IoT Operations architecture and sizing | https://learn.microsoft.com/en-us/azure/iot-operations/deployment-plan/deployment-planning |
| Plan MQTT broker diagnostics configuration | https://learn.microsoft.com/en-us/azure/iot-operations/deployment-plan/deployment-planning-diagnostics |
| Plan disk-backed message buffering for MQTT broker | https://learn.microsoft.com/en-us/azure/iot-operations/deployment-plan/deployment-planning-disk-buffer |
| Decide MQTT broker persistence strategy for IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/deployment-plan/deployment-planning-persistence |
| Choose OPC UA asset discovery modes in Azure IoT | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/concept-opc-ua-asset-discovery |

### Architecture & Design Patterns
| Topic | URL |
|-------|-----|
| Build event-driven image inference pipelines with media connector | https://learn.microsoft.com/en-us/azure/iot-operations/ai/inference-connector/howto-media-connector-inference |
| Design data flow graph pipelines in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/concept-dataflow-graphs |
| Fit, validate, and activate IoT prediction models | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/howto-adapt-models |
| Enrich IoT readings with calibration context | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/howto-add-context |
| Align and correlate delayed IoT records by timestamp | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/howto-align-correlate |
| Deliver approved model updates via MQTT to predictors | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/howto-deliver-model-updates |
| Detect offline sensors with IoT data flow graphs | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/howto-detect-offline-sensors |
| Maintain per-sensor running totals in data flows | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/howto-keep-running-totals |
| Compute predictions with known coefficients in data flows | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/howto-predict-known-coefficients |
| Reduce sensor noise with tumbling windows | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/howto-reduce-noise |
| Implement value-change reporting in IoT data flows | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/howto-report-value-changes |
| Route IoT readings by severity with data flow graphs | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/howto-route-by-severity |
| Implement dead-letter routing for invalid IoT messages | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/howto-route-invalid-messages |
| Route multiple IoT message kinds in data flows | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/howto-route-message-kinds |
| Apply exponential moving averages in IoT pipelines | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/howto-smooth-each-reading |
| Design alarm hysteresis in Azure IoT data flows | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/howto-stabilize-alarms |
| Apply common data flow graph patterns in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/dataflow-patterns/overview-dataflow-patterns |
| Design WebAssembly modules and graph definitions for IoT data flows | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/concepts-wasm-modules |
| Build ISA-95 unified namespace with Azure IoT | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-build-unified-namespace |
| Configure OPC UA sessions and high availability | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-configure-opc-ua-sessions-high-availability |
| Design layered networking for Azure IoT Operations deployments | https://learn.microsoft.com/en-us/azure/iot-operations/manage-layered-network/concept-layered-network |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Plan offline operation and data retention for Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/deployment-plan/deployment-planning-offline-operation |
| Use file store API for large files in WASM graphs | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/howto-webassembly-file-store |
| Configure media connector storage, retention, and limits | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-configure-media-connector-storage |
| Plan Azure IoT Operations baseline resource usage | https://learn.microsoft.com/en-us/azure/iot-operations/reference/concept-resource-profiles |
| Review MQTT feature and packet limits in Azure IoT Operations broker | https://learn.microsoft.com/en-us/azure/iot-operations/reference/mqtt-support |

### Security
| Topic | URL |
|-------|-----|
| Configure custom certificate issuer for Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/deploy-iot-ops/howto-bring-your-own-issuer |
| Plan internal traffic encryption for MQTT broker pods | https://learn.microsoft.com/en-us/azure/iot-operations/deployment-plan/deployment-planning-encryption |
| Configure OPC UA certificate trust for IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-configure-opc-ua-certificates-infrastructure |
| Configure OPC UA certificate trust for Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/overview-opc-ua-connector-certificates-management |
| Configure Kubernetes/Cilium network policies for IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/manage-layered-network/howto-configure-network-policies |
| Configure private connectivity and network security for Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/manage-layered-network/howto-private-connectivity |
| Configure MCP authentication and authorization policies | https://learn.microsoft.com/en-us/azure/iot-operations/manage-model-context-protocol/howto-configure-mcp-authorization |
| Configure and disable MCP authorization in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/manage-model-context-protocol/howto-deploy-mcp |
| Understand Azure IoT Operations MCP server and access control | https://learn.microsoft.com/en-us/azure/iot-operations/manage-model-context-protocol/overview-mcp |
| Configure authentication for Azure IoT Operations MQTT broker | https://learn.microsoft.com/en-us/azure/iot-operations/manage-mqtt-broker/howto-configure-authentication |
| Configure authorization policies for Azure MQTT broker | https://learn.microsoft.com/en-us/azure/iot-operations/manage-mqtt-broker/howto-configure-authorization |
| Secure MQTT broker endpoints with BrokerListener configuration | https://learn.microsoft.com/en-us/azure/iot-operations/manage-mqtt-broker/howto-configure-brokerlistener |
| Configure TLS, X.509 auth, and ABAC for IoT MQTT | https://learn.microsoft.com/en-us/azure/iot-operations/manage-mqtt-broker/tutorial-tls-x509 |
| Define custom RBAC roles for Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/reference/custom-rbac |
| Enable secure settings and identities in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/secure-iot-ops/howto-enable-secure-settings |
| Manage TLS certificates for external IoT Operations communications | https://learn.microsoft.com/en-us/azure/iot-operations/secure-iot-ops/howto-manage-certificates |
| Manage secrets for Arc-enabled IoT Operations clusters | https://learn.microsoft.com/en-us/azure/iot-operations/secure-iot-ops/howto-manage-secrets |
| Verify authenticity of Azure IoT Operations images | https://learn.microsoft.com/en-us/azure/iot-operations/secure-iot-ops/howto-validate-images |

### Configuration
| Topic | URL |
|-------|-----|
| Configure inference connector settings in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/ai/inference-connector/reference-inference-connector-configuration |
| Track inference connector health using metrics | https://learn.microsoft.com/en-us/azure/iot-operations/ai/inference-connector/reference-inference-connector-metrics |
| Configure and use schema registry for Azure IoT Operations data flows | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/concept-schema-registry |
| Configure Azure Data Lake Storage Gen2 endpoints for IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-configure-adlsv2-endpoint |
| Configure Azure Data Explorer endpoints for IoT data | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-configure-adx-endpoint |
| Configure data flow destinations in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-configure-dataflow-destination |
| Configure data flow endpoints in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-configure-dataflow-endpoint |
| Configure data flow profiles and instance counts | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-configure-dataflow-profile |
| Configure data flow sources and topics in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-configure-dataflow-source |
| Configure buffering and disk persistence for IoT data flows | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-configure-disk-persistence |
| Configure Fabric OneLake endpoints in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-configure-fabric-endpoint |
| Configure Kafka and Event Hubs endpoints for IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-configure-kafka-endpoint |
| Configure local storage data flow endpoints in Azure IoT | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-configure-local-storage-endpoint |
| Configure MQTT data flow endpoints in IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-configure-mqtt-endpoint |
| Create and configure data flow graphs in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-create-dataflow-graph |
| Configure filter stages in Azure IoT Operations data flows | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-dataflow-filter |
| Configure filter, branch, and merge in IoT data flows | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-dataflow-graphs-filter-route |
| Configure map transforms in Azure IoT data flow graphs | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-dataflow-graphs-map |
| Throttle MQTT message rates in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-dataflow-graphs-throttle |
| Configure window-based aggregation in IoT data flows | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-dataflow-graphs-window |
| Configure unified health status reporting to Azure | https://learn.microsoft.com/en-us/azure/iot-operations/deploy-iot-ops/health-status-reporting |
| Configure observability for Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/deploy-iot-ops/howto-configure-observability |
| Configure advanced MQTT options for Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/deployment-plan/deployment-planning-mqtt-options |
| Configure container registry endpoints for IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/howto-configure-registry-endpoint |
| Configure WebAssembly graph definitions for Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/howto-configure-wasm-graph-definitions |
| Configure OPC UA assets, datasets, and events | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-configure-opc-ua |
| Configure advanced OPC UA data collection features | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-configure-opc-ua-advanced-data-collection |
| Configure OPC UA dataset heartbeat counters | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-configure-opc-ua-dataset-heartbeat |
| Configure OPC UA Web of Things connectivity | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-configure-opc-ua-web-of-things-connectivity |
| Set up declarative OPC UA WoT onboarding | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-configure-opc-ua-web-of-things-declarative-onboarding |
| Configure OPC UA asset discovery in Azure IoT | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-detect-opc-ua-assets |
| Create and manage connector template instances | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-manage-connector-templates |
| Configure media connector assets and devices | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-use-media-connector |
| Configure ONVIF connector for camera media streams | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-use-onvif-connector |
| Configure data persistence for Azure IoT Operations MQTT broker | https://learn.microsoft.com/en-us/azure/iot-operations/manage-mqtt-broker/howto-broker-persistence |
| Monitor Akri and connectors with metrics | https://learn.microsoft.com/en-us/azure/iot-operations/reference/observability-metrics-akri-connectors |
| Monitor Azure IoT Operations data flows with metrics | https://learn.microsoft.com/en-us/azure/iot-operations/reference/observability-metrics-data-flows |
| Use MQTT broker observability metrics in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/reference/observability-metrics-mqtt-broker |
| Use OPC UA connector observability metrics | https://learn.microsoft.com/en-us/azure/iot-operations/reference/observability-metrics-opcua-broker |

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Run ML inference in Azure IoT Operations data flow graphs | https://learn.microsoft.com/en-us/azure/iot-operations/ai/inference-connector/howto-inference-connector-dataflow-graph |
| Send inference requests over MQTT to Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/ai/inference-connector/howto-inference-connector-mqtt |
| Call the inference connector from WebAssembly modules | https://learn.microsoft.com/en-us/azure/iot-operations/ai/inference-connector/howto-inference-connector-webassembly-module |
| Use inference connector MQTT commands and payloads | https://learn.microsoft.com/en-us/azure/iot-operations/ai/inference-connector/reference-inference-connector-commands |
| Use expression language in Azure IoT data flows | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/concept-dataflow-graphs-expressions |
| Set up Fabric Real-Time Intelligence data flow endpoints | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-configure-fabric-real-time-intelligence |
| Deploy custom WASM transforms in Azure IoT Operations data flow graphs | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-dataflow-graph-wasm |
| Enrich IoT Operations data flows with state store datasets | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-dataflow-graphs-enrich |
| Route MQTT topics dynamically with IoT Operations data flows | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/howto-dataflow-graphs-topic-routing |
| Configure OpenTelemetry endpoints for Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/connect-to-cloud/open-telemetry |
| Build and test WASM modules for Azure IoT data flows | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/howto-build-wasm-modules |
| Develop and deploy custom Akri REST connectors | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/howto-develop-akri-connectors |
| Develop Dapr apps integrating with MQTT broker | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/howto-develop-dapr-apps |
| Run embedded ONNX inference in WASM data flow graphs | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/howto-wasm-onnx-inference |
| Validate WASM messages with Azure IoT schema registry | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/howto-wasm-schema-registry |
| Use state store with Azure IoT WASM operators | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/howto-wasm-state-store |
| Invoke MQTT services from WASM with command invoker | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/howto-webassembly-command-invoker |
| Implement MQTT v5 state store clients for Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/reference-state-store-protocol |
| Read and write OPC UA server data via IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-control-opc-ua |
| Configure and use HTTP/REST connector devices and actions | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-use-http-connector |
| Enable and invoke management actions on assets | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-use-management-actions |
| Invoke media connector mRPC management actions | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-use-media-connector-actions |
| Configure MQTT connector assets in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-use-mqtt-connector |
| Configure Azure IoT Operations connector for SQL Server | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-use-sql-server-connector |
| Configure Azure IoT Operations SSE connector | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-use-sse-connector |
| Configure and inspect live data streams in IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/discover-manage-assets/howto-view-live-data |
| Connect MCP-compatible AI agents to MCP Gateway | https://learn.microsoft.com/en-us/azure/iot-operations/manage-model-context-protocol/howto-connect-ai-agent |
| Query MQTT broker metadata via MCP tools | https://learn.microsoft.com/en-us/azure/iot-operations/manage-model-context-protocol/howto-query-broker-metadata |
| Use built-in MCP tools and understand their limits | https://learn.microsoft.com/en-us/azure/iot-operations/manage-model-context-protocol/overview-mcp-tools |
| Test MQTT broker connectivity in Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/manage-mqtt-broker/howto-test-connection |

### Deployment
| Topic | URL |
|-------|-----|
| Deploy the inference connector on Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/ai/inference-connector/howto-deploy-inference-connector |
| Clean up Azure IoT Operations observability resources | https://learn.microsoft.com/en-us/azure/iot-operations/deploy-iot-ops/howto-clean-up-observability-resources |
| Deploy Azure IoT Operations securely to production clusters | https://learn.microsoft.com/en-us/azure/iot-operations/deploy-iot-ops/howto-deploy-iot-operations |
| Deploy Azure IoT Operations using Azure CLI | https://learn.microsoft.com/en-us/azure/iot-operations/deploy-iot-ops/howto-deploy-iot-operations-cli |
| Deploy Azure IoT Operations to a test Kubernetes cluster | https://learn.microsoft.com/en-us/azure/iot-operations/deploy-iot-ops/howto-deploy-iot-test-operations |
| Prepare Azure Arc Kubernetes clusters for IoT Operations deployment | https://learn.microsoft.com/en-us/azure/iot-operations/deploy-iot-ops/howto-prepare-cluster |
| Deploy Dapr pluggable components with MQTT broker | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/howto-deploy-dapr |
| Deploy WebAssembly modules and graph definitions to Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/develop-edge-apps/howto-deploy-wasm-graph-definitions |
| Deploy Azure IoT Operations in layered private networks | https://learn.microsoft.com/en-us/azure/iot-operations/end-to-end-tutorials/tutorial-layered-network-private-connectivity |
| Clone Azure IoT Operations instances using Azure CLI | https://learn.microsoft.com/en-us/azure/iot-operations/manage-iot-ops/howto-clone-instance |
| Manage, update, and uninstall Azure IoT Operations instances | https://learn.microsoft.com/en-us/azure/iot-operations/manage-iot-ops/howto-manage-update-uninstall |
| Upgrade Azure IoT Operations deployments to newer versions | https://learn.microsoft.com/en-us/azure/iot-operations/manage-iot-ops/howto-upgrade |
| Deploy Kubernetes MCP server with MCP Gateway | https://learn.microsoft.com/en-us/azure/iot-operations/manage-model-context-protocol/howto-deploy-kubernetes-mcp |
| Expose MCP tools through Azure Relay and APIM | https://learn.microsoft.com/en-us/azure/iot-operations/manage-model-context-protocol/howto-deploy-mcp-relay |
| Deploy Azure IoT Operations in Azure Government | https://learn.microsoft.com/en-us/azure/iot-operations/overview-azure-government |
| Check supported versions and licensing for Azure IoT Operations | https://learn.microsoft.com/en-us/azure/iot-operations/overview-support |
| Mirror Azure IoT Operations images to private registry | https://learn.microsoft.com/en-us/azure/iot-operations/secure-iot-ops/howto-mirror-images-private-registry |