---
name: azure-quantum
description: Expert knowledge for Azure Quantum development including troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, and integrations & coding patterns. Use when using QDK/QIR APIs, Q# in VS Code, OpenQASM jobs, Rigetti/IonQ/Quantinuum targets, or hybrid workflows, and other Azure Quantum related development tasks. Not for Azure HDInsight (use azure-hdinsight), Azure Databricks (use azure-databricks), Azure Machine Learning (use azure-machine-learning), Azure Synapse Analytics (use azure-synapse-analytics).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-27"
  generator: "docs2skills/1.0.0"
---
# Azure Quantum Skill

This skill provides expert guidance for Azure Quantum. Covers troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, and integrations & coding patterns. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Troubleshooting | L36-L43 | Troubleshooting Azure Quantum provider issues: diagnosing job failures and support/escalation policies and limits for IonQ, Quantinuum, and Rigetti hardware on Azure Quantum. |
| Best Practices | L44-L49 | Debugging and testing Q# and OpenQASM programs in VS Code and QDK, including setting breakpoints, inspecting state, writing unit tests, and validating quantum algorithms. |
| Decision Making | L50-L58 | Guidance on choosing job submission methods, regions and data migration, provider pricing and availability, and supported quantum languages in Azure Quantum. |
| Architecture & Design Patterns | L59-L63 | Guidance on designing hybrid quantum-classical workflows in Azure Quantum, including architecture options, orchestration patterns, and when to offload tasks to quantum hardware. |
| Limits & Quotas | L64-L71 | Managing Azure Quantum API lifecycles, usage quotas, session limits/timeouts, and Rigetti hardware target constraints and capacity. |
| Security | L72-L84 | Securing Azure Quantum workspaces: authentication (keys, RBAC, managed identity, service principals), access role configuration, bulk assignment, locks, and workspace/storage isolation. |
| Configuration | L85-L104 | Configuring Azure Quantum workspaces, QDK tools (VS Code, Python, chemistry, error correction, simulators, visualizers), hardware/architecture models, resource estimation, and Q# syntax. |
| Integrations & Coding Patterns | L105-L121 | Coding patterns for QDK/QIR/OpenQASM, Python/Q# integration, job submission, circuit/noise modeling, and quantum error correction/resource estimation workflows. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Diagnose and resolve common Azure Quantum issues | https://learn.microsoft.com/en-us/azure/quantum/azure-quantum-common-issues |
| Support and escalation policy for IonQ on Azure Quantum | https://learn.microsoft.com/en-us/azure/quantum/provider-support-ionq |
| Support policy for Quantinuum on Azure Quantum | https://learn.microsoft.com/en-us/azure/quantum/provider-support-quantinuum |
| Support policy for Rigetti on Azure Quantum | https://learn.microsoft.com/en-us/azure/quantum/provider-support-rigetti |

### Best Practices
| Topic | URL |
|-------|-----|
| Debug Q# and OpenQASM programs in VS Code | https://learn.microsoft.com/en-us/azure/quantum/debug-quantum-code |
| Test Q# and OpenQASM programs with QDK | https://learn.microsoft.com/en-us/azure/quantum/test-quantum-code |

### Decision Making
| Topic | URL |
|-------|-----|
| Choose how to submit jobs to Azure Quantum | https://learn.microsoft.com/en-us/azure/quantum/how-to-submit-jobs |
| Migrate Azure Quantum workspace data between regions | https://learn.microsoft.com/en-us/azure/quantum/migration-guide |
| Choose pricing plans for Azure Quantum providers | https://learn.microsoft.com/en-us/azure/quantum/pricing |
| Check regional availability of Azure Quantum providers | https://learn.microsoft.com/en-us/azure/quantum/provider-global-availability |
| Choose quantum language support in QDK | https://learn.microsoft.com/en-us/azure/quantum/qdk-language-support-overview |

### Architecture & Design Patterns
| Topic | URL |
|-------|-----|
| Choose hybrid quantum computing architectures in Azure Quantum | https://learn.microsoft.com/en-us/azure/quantum/hybrid-computing-overview |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Manage Azure Quantum preview API lifecycle and expiry | https://learn.microsoft.com/en-us/azure/quantum/azure-quantum-api-lifecycle |
| Review and manage Azure Quantum usage quotas | https://learn.microsoft.com/en-us/azure/quantum/azure-quantum-quotas |
| Manage Azure Quantum sessions and timeouts | https://learn.microsoft.com/en-us/azure/quantum/how-to-work-with-sessions |
| Rigetti provider targets and hardware limits in Azure Quantum | https://learn.microsoft.com/en-us/azure/quantum/provider-rigetti |

### Security
| Topic | URL |
|-------|-----|
| Bulk assign Azure Quantum workspace access via CSV | https://learn.microsoft.com/en-us/azure/quantum/bulk-add-users-to-a-workspace |
| Authenticate and connect to Azure Quantum workspaces | https://learn.microsoft.com/en-us/azure/quantum/how-to-connect-workspace |
| Protect Azure Quantum resources with ARM locks | https://learn.microsoft.com/en-us/azure/quantum/how-to-set-resource-locks |
| Manage Azure Quantum workspace access with RBAC roles | https://learn.microsoft.com/en-us/azure/quantum/how-to-share-access-quantum-workspace |
| Configure Azure Quantum workspace access roles | https://learn.microsoft.com/en-us/azure/quantum/manage-workspace-access |
| Authenticate to Azure Quantum using managed identity | https://learn.microsoft.com/en-us/azure/quantum/optimization-authenticate-managed-identity |
| Authenticate to Azure Quantum using service principals | https://learn.microsoft.com/en-us/azure/quantum/optimization-authenticate-service-principal |
| Configure Azure Quantum workspace access keys and connection strings | https://learn.microsoft.com/en-us/azure/quantum/security-manage-access-keys |
| Secure Azure Quantum workspace and storage boundaries | https://learn.microsoft.com/en-us/azure/quantum/security-workspace-storage-boundaries |

### Configuration
| Topic | URL |
|-------|-----|
| Define Azure Quantum workspaces using Bicep | https://learn.microsoft.com/en-us/azure/quantum/how-to-manage-quantum-workspaces-using-bicep |
| Manage Azure Quantum workspaces with Azure CLI | https://learn.microsoft.com/en-us/azure/quantum/how-to-manage-quantum-workspaces-with-the-azure-cli |
| Configure VS Code QDK extension for Azure Quantum jobs | https://learn.microsoft.com/en-us/azure/quantum/how-to-submit-jobs-vscode |
| Use and configure QDK molecule visualizer | https://learn.microsoft.com/en-us/azure/quantum/how-to-use-molecule-visualizer |
| Use the QDK neutral atom device visualizer | https://learn.microsoft.com/en-us/azure/quantum/how-to-use-neutral-atom-visualizer |
| Install and configure QDK Chemistry library | https://learn.microsoft.com/en-us/azure/quantum/install-qdk-chemistry |
| Install and configure QDK error correction tools | https://learn.microsoft.com/en-us/azure/quantum/install-qdk-error-correction |
| Configure and run QDK quantum simulators in Python | https://learn.microsoft.com/en-us/azure/quantum/install-qdk-quantum-simulators |
| Configure and use IonQ targets in Azure Quantum | https://learn.microsoft.com/en-us/azure/quantum/provider-ionq |
| Configure QDK Python modules and extras | https://learn.microsoft.com/en-us/azure/quantum/qdk-python-package-reference |
| Configure QDK VS Code extension local simulator | https://learn.microsoft.com/en-us/azure/quantum/qdk-simulator-vscode |
| Configure hardware architecture models for the Quantum resource estimator | https://learn.microsoft.com/en-us/azure/quantum/qre-build-architecture-models |
| Define error correction and magic state models for resource estimation | https://learn.microsoft.com/en-us/azure/quantum/qre-build-error-correction-models |
| Build custom application models for the Quantum resource estimator | https://learn.microsoft.com/en-us/azure/quantum/qre-custom-applications |
| Access and customize Quantum resource estimator output | https://learn.microsoft.com/en-us/azure/quantum/qre-estimation-results |
| Reference Q# language syntax and type system | https://learn.microsoft.com/en-us/azure/quantum/qsharp-language-reference |

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Develop and validate QEC protocols with qodec and QDK | https://learn.microsoft.com/en-us/azure/quantum/develop-validate-qec-protocol |
| Submit Azure Quantum QIR jobs via Azure CLI | https://learn.microsoft.com/en-us/azure/quantum/how-to-submit-jobs-azure-cli |
| Submit multi-language quantum jobs via QDK Python | https://learn.microsoft.com/en-us/azure/quantum/how-to-submit-jobs-python |
| Use Q# callable objects from Python with QDK | https://learn.microsoft.com/en-us/azure/quantum/how-to-use-qsharp-callables-python |
| Generate Q# and OpenQASM circuit diagrams with QDK | https://learn.microsoft.com/en-us/azure/quantum/how-to-visualize-circuits |
| Create noise models for QDK neutral atom simulations | https://learn.microsoft.com/en-us/azure/quantum/neutral-atom-noise-models |
| Use QDK Python tools for error correction | https://learn.microsoft.com/en-us/azure/quantum/qdk-error-correction-overview |
| Implement multi-qubit noise models in QDK simulations | https://learn.microsoft.com/en-us/azure/quantum/qdk-multi-qubit-noise-models |
| Run OpenQASM programs with Azure Quantum QDK | https://learn.microsoft.com/en-us/azure/quantum/qdk-openqasm-integration |
| Build and apply QDK quantum noise models | https://learn.microsoft.com/en-us/azure/quantum/qdk-simulator-noise-models |
| Integrate Stim error correction with the QDK | https://learn.microsoft.com/en-us/azure/quantum/qdk-stim-overview |
| Create application models from quantum frameworks for resource estimation | https://learn.microsoft.com/en-us/azure/quantum/qre-supported-applications |
| Submit formatted quantum circuits to Azure Quantum | https://learn.microsoft.com/en-us/azure/quantum/quickstart-microsoft-provider-format |
| Run and decode logical quantum programs with QDK | https://learn.microsoft.com/en-us/azure/quantum/run-decode-logical-programs |