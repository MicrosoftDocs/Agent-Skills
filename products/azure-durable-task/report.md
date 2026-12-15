---
generated_at: '2026-12-15'
category_descriptions:
  decision-making: Guidance on choosing Durable Functions vs Durable Task SDK hosting
    models and selecting/configuring appropriate storage providers for Durable Task
    workflows.
  deployment: Guidance on safely rolling out new Durable orchestrator code, handling
    breaking changes, and using versioning strategies to avoid disrupting in-flight
    workflows.
  best-practices: Guidance on orchestrator coding rules, robust error handling and
    retry patterns, and designing singleton orchestrators for Durable Functions/Durable
    Task.
  limits-quotas: Configuring limits for custom orchestration status data, querying
    status payloads, and monitoring Durable Task Scheduler action metrics, usage,
    and billing.
  architecture-patterns: 'Patterns for orchestrating complex workflows in Durable
    Task: long-running/eternal orchestrations, external events, fan-out/fan-in, human
    approvals, monitoring loops, and function chaining.'
  configuration: Configuring Durable Task hubs storage (connection, scaling, reliability)
    and using instance management APIs to query, control, and manage orchestration
    instances.
  integrations: Using Durable Task instance management APIs to query, control, terminate,
    purge, and monitor orchestration instances, including status, lifecycle, and administrative
    operations.
  troubleshooting: Diagnosing workflow performance and reliability issues using Durable
    Task Scheduler metrics, including identifying bottlenecks, stuck orchestrations,
    and misconfigured workers.
skill_description: Expert knowledge for Azure Durable Task development including troubleshooting,
  best practices, decision making, architecture & design patterns, limits & quotas,
  configuration, integrations & coding patterns, and deployment. Use when building
  Durable orchestrations with fan-out/fan-in, eternal workflows, external events,
  human approvals, or instance APIs, and other Azure Durable Task related development
  tasks. Not for Azure Functions (use azure-functions), Azure Logic Apps (use azure-logic-apps),
  Azure App Service (use azure-app-service).
use_when: Use when building Durable orchestrations with fan-out/fan-in, eternal workflows,
  external events, human approvals, or instance APIs, and other Azure Durable Task
  related development tasks.
confusable_not_for: Not for Azure Functions (use azure-functions), Azure Logic Apps
  (use azure-logic-apps), Azure App Service (use azure-app-service).
---
# Azure Durable Task Crawl Report

## Summary

- **Total Pages**: 22
- **Fetched**: 22
- **Fetch Failed**: 0
- **Classified**: 14
- **Unclassified**: 8

### Incremental Update
- **New Pages**: 1
- **Updated Pages**: 11
- **Unchanged**: 10
- **Deleted Pages**: 1
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-durable-task/azure-durable-task.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 4 | 18.2% |
| best-practices | 3 | 13.6% |
| configuration | 1 | 4.5% |
| decision-making | 2 | 9.1% |
| deployment | 1 | 4.5% |
| integrations | 1 | 4.5% |
| limits-quotas | 1 | 4.5% |
| troubleshooting | 1 | 4.5% |
| *(Unclassified)* | 8 | 36.4% |

## Changes

### New Pages

- [Metrics](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-metrics)

### Updated Pages

- [What is Durable Task?](https://learn.microsoft.com/en-us/azure/durable-task/common/what-is-durable-task)
  - Updated: 2026-10-12T08:00:00.000Z → 2026-11-23T08:00:00.000Z
- [Choose your hosting model](https://learn.microsoft.com/en-us/azure/durable-task/common/choose-orchestration-framework)
  - Updated: 2026-10-12T08:00:00.000Z → 2026-11-23T08:00:00.000Z
- [Programming model](https://learn.microsoft.com/en-us/azure/durable-task/common/programming-model-overview)
  - Updated: 2026-10-12T08:00:00.000Z → 2026-11-24T23:14:00.000Z
- [Orchestrations](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-orchestrations)
  - Updated: 2026-07-24T17:11:00.000Z → 2026-11-24T23:14:00.000Z
- [Durable entities](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-entities)
  - Updated: 2026-10-13T05:17:00.000Z → 2026-11-23T08:00:00.000Z
- [Instance management](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-instance-management)
  - Updated: 2026-10-12T08:00:00.000Z → 2026-11-24T23:14:00.000Z
- [Function chaining](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-sequence)
  - Updated: 2026-10-12T08:00:00.000Z → 2026-11-23T08:00:00.000Z
- [Fan-out/fan-in](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-fan-in-fan-out)
  - Updated: 2026-10-13T05:17:00.000Z → 2026-11-23T08:00:00.000Z
- [Error handling and retries](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-error-handling)
  - Updated: 2026-10-13T05:17:00.000Z → 2026-11-24T23:14:00.000Z
- [Orchestration versioning](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-orchestration-versioning)
  - Updated: 2026-10-12T08:00:00.000Z → 2026-11-23T08:00:00.000Z
- [Storage providers overview](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-storage-providers)
  - Updated: 2026-04-22T17:34:00.000Z → 2026-11-24T23:14:00.000Z

### Deleted Pages

- ~~Action metrics~~ (https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-metrics)

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Custom orchestration status](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-custom-orchestration-status) | limits-quotas | 0.90 | Explicitly states a numeric limit: custom status payload is limited to 16 KB of UTF-16 JSON text and suggests using external storage when exceeding this; this is a concrete product-specific quota that LLMs are unlikely to know from training. |
| [Storage providers overview](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-storage-providers) | decision-making | 0.75 | Compares multiple backend storage providers for Durable Functions/Durable Task with guidance on when to use each; supports choosing options based on capabilities and operational needs, aligning with decision-making. |
| [Monitors](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-monitor) | architecture-patterns | 0.72 | Explains the monitor pattern in Durable orchestrations, including polling intervals, timeouts, and termination conditions; this is a concrete pattern implementation for this product, not just generic theory. |
| [Choose your hosting model](https://learn.microsoft.com/en-us/azure/durable-task/common/choose-orchestration-framework) | decision-making | 0.70 | Compares Durable Functions and standalone Durable Task SDKs with platform lookup table, feature and storage backend comparisons, and guidance on when to choose each hosting model—fits decision-making criteria. |
| [Error handling and retries](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-error-handling) | best-practices | 0.70 | Covers product-specific behaviors for orchestrations, retry policies, timeouts, and compensation patterns in Durable Functions/Durable Task; includes concrete guidance and gotchas unique to the framework, matching best-practices. |
| [Human interaction](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-human-interaction) | architecture-patterns | 0.70 | Describes the human interaction pattern (approvals, MFA) with Durable orchestrations, including pausing for human input and time limits; this is a product-specific workflow pattern with concrete implementation guidance. |
| [Metrics](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-metrics) | troubleshooting | 0.70 | Details Azure Monitor metrics emitted by Durable Task Scheduler (action, work item, backlog, latency, request metrics) and how to use them to troubleshoot lack of progress; provides product-specific diagnostic signals and mappings, fitting troubleshooting. |
| [Orchestrator code constraints](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-code-constraints) | best-practices | 0.70 | Page on orchestration replay and code constraints typically documents specific DO/DON'T rules (e.g., no non-deterministic APIs, logging patterns) that are unique to Durable Functions/Durable Task; these are product-specific gotchas and coding patterns rather than generic advice. |
| [Eternal orchestrations](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-eternal-orchestrations) | architecture-patterns | 0.68 | Documents the eternal orchestration pattern and how to use continue-as-new to avoid unbounded history growth; this is a product-specific orchestration pattern with guidance on when and how to apply it, beyond generic workflow concepts. |
| [Instance management](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-instance-management) | integrations | 0.65 | Shows how to start, query, terminate, suspend, resume, and purge orchestration instances using Durable Functions client binding and Durable Task SDK client APIs; includes product-specific API methods and patterns, fitting integrations & coding patterns. |
| [Orchestration versioning](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-orchestration-versioning) | deployment | 0.65 | Explains orchestration versioning to avoid nondeterminism errors during host updates and code changes; provides product-specific deployment considerations and safe upgrade patterns, fitting deployment-focused guidance. |
| [Singleton orchestrations](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-singletons) | best-practices | 0.65 | Shows how to ensure only one orchestration instance runs at a time using specific instance IDs and checks; this is a product-specific pattern with concrete implementation guidance, fitting best-practices. |
| [Task hubs](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-hubs) | configuration | 0.65 | Described as explaining what a task hub stores and how to configure and manage task hubs; likely includes storage configuration options and settings specific to Durable Task, matching configuration criteria. |
| [External events](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-external-events) | architecture-patterns | 0.64 | Shows how orchestrations receive and process external events (human approvals, webhooks) using Durable Task mechanisms; this is a product-specific pattern for event-driven workflows, including when to use external events in orchestrations. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Fan-out/fan-in](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-fan-in-fan-out) | 0.40 | Fan-out/fan-in pattern tutorial for parallel processing; primarily conceptual and example-driven, not focused on unique configuration tables, limits, or troubleshooting mappings. |
| [Function chaining](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-sequence) | 0.40 | Describes the function chaining pattern with code samples; pattern is generic and tutorial-like without product-specific limits, configs, or decision matrices. |
| [Timers and timeouts](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-timers) | 0.40 | Describes durable timers and their use in orchestrations; summary does not show specific timeout ranges, configuration tables, or numeric constraints that would qualify as limits-quotas or configuration. |
| [Sub-orchestrations](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-sub-orchestrations) | 0.35 | Explains sub-orchestrations conceptually and how they behave; lacks numeric limits, configuration tables, or explicit best-practice DO/DON'T lists with product-specific constraints. |
| [Durable entities](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-entities) | 0.30 | Conceptual description of durable entities and their trigger; likely includes examples but not detailed configuration tables, limits, or error-code-based troubleshooting. |
| [Orchestrations](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-orchestrations) | 0.30 | Overview of durable orchestrations, identity, event sourcing, and common workflow patterns; does not expose detailed limits, configs, or troubleshooting mappings. |
| [Programming model](https://learn.microsoft.com/en-us/azure/durable-task/common/programming-model-overview) | 0.20 | Programming model overview (orchestrators, activities, entities, client APIs); mostly conceptual with standard patterns and no product-specific limits, configs, or error mappings. |
| [What is Durable Task?](https://learn.microsoft.com/en-us/azure/durable-task/common/what-is-durable-task) | 0.10 | High-level conceptual overview of Durable Task and durable execution; no product-specific limits, configs, error codes, or decision matrices. |
