---
generated_at: '2026-12-15'
category_descriptions:
  architecture-patterns: Designing Azure Load Testing setups with virtual networks
    and private endpoints, including VNet-injected tests, network isolation, and testing
    services over private connectivity.
  best-practices: Guidance on load testing App Service apps, tuning high-scale tests,
    finding performance bottlenecks, and optimizing Playwright Workspace tests for
    reliability and low latency.
  configuration: 'Configuring and running load and browser tests: test definitions,
    runs, HTTP/JMeter settings, secrets, monitoring, baselines, scheduling, CI/CD
    YAML, and Playwright workspace options.'
  troubleshooting: Diagnosing and fixing Azure Load Testing and Playwright Workspace
    issues, including failing tests, debug runs, browser recorder problems, private
    endpoints, MCP, reporting, and test run errors.
  security: 'Securing Azure Load Testing and Playwright Workspaces: RBAC, auth for
    endpoints, managed identities, Key Vault, CMK encryption, certificates, access
    tokens, and Azure Policy controls.'
  deployment: Setting up and automating CI/CD for Azure Load Testing, including manual
    pipeline configuration and integration with Azure Pipelines for automated test
    runs.
  integrations: Patterns and tools for integrating Azure Load Testing with JMeter,
    Locust, VS Code/Copilot, CSV data, plugins, and Playwright (including MCP and
    local/private app testing).
  limits-quotas: Usage caps, service limits, and configuration for Azure Load Testing
    and Playwright Workspaces, including monthly quotas, free trial restrictions,
    and how to adjust or review these limits.
  decision-making: Guides for deciding load test resource moves (regions, groups,
    subscriptions) and tuning performance settings like Azure Functions configs and
    Playwright parallelism.
skill_description: Expert knowledge for Azure App Testing development including troubleshooting,
  best practices, decision making, architecture & design patterns, limits & quotas,
  security, configuration, integrations & coding patterns, and deployment. Use when
  configuring Azure Load Testing, Playwright Workspaces, VNet/private endpoint tests,
  CI/CD runs, or JMeter scripts, and other Azure App Testing related development tasks.
  Not for Azure Test Plans (use azure-test-plans), Azure DevOps (use azure-devops),
  Azure Pipelines (use azure-pipelines), Azure App Service (use azure-app-service).
use_when: Use when configuring Azure Load Testing, Playwright Workspaces, VNet/private
  endpoint tests, CI/CD runs, or JMeter scripts, and other Azure App Testing related
  development tasks.
confusable_not_for: Not for Azure Test Plans (use azure-test-plans), Azure DevOps
  (use azure-devops), Azure Pipelines (use azure-pipelines), Azure App Service (use
  azure-app-service).
---
# Azure App Testing Crawl Report

## Summary

- **Total Pages**: 85
- **Fetched**: 85
- **Fetch Failed**: 0
- **Classified**: 64
- **Unclassified**: 21

### Incremental Update
- **New Pages**: 8
- **Updated Pages**: 0
- **Unchanged**: 77
- **Deleted Pages**: 1
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-app-testing/azure-app-testing.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| architecture-patterns | 2 | 2.4% |
| best-practices | 5 | 5.9% |
| configuration | 20 | 23.5% |
| decision-making | 4 | 4.7% |
| deployment | 2 | 2.4% |
| integrations | 8 | 9.4% |
| limits-quotas | 4 | 4.7% |
| security | 9 | 10.6% |
| troubleshooting | 10 | 11.8% |
| *(Unclassified)* | 21 | 24.7% |

## Changes

### New Pages

- [CAPTCHA - Web bot auth (preview)](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/capabilities/captcha-handling)
- [Browser proxies (preview)](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/capabilities/browser-proxies)
- [Secret stores (preview)](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/capabilities/secret-store)
- [Troubleshoot session recordings](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/troubleshoot-browser-session-recordings)
- [Perform advanced diagnostics with Playwright Workspaces observability](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/quickstart-observability-with-playwright-workspaces)
- [Troubleshoot private workspace](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/troubleshoot-private-websites)
- [Session recordings](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/capabilities/session-recording)
- [Private website access (preview)](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/capabilities/private-website-access)

### Deleted Pages

- ~~Perform advanced diagnostics with Playwright Workspaces reporting~~ (https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/quickstart-advanced-diagnostic-with-playwright-workspaces-reporting)

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Service limits](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/resource-limits-quotas-capacity) | limits-quotas | 0.95 | Explicit service limits article used for capacity planning; will contain numeric limits, quotas, and possibly tier-specific caps—canonical limits-quotas expert knowledge. |
| [Service limits](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/resource-limits-quotas-capacity) | limits-quotas | 0.90 | Described as a limits and configuration reference guide; such pages list numeric limits, quotas, and configuration settings, which are expert, product-specific values. |
| [Test configuration YAML](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/reference-test-config-yaml) | configuration | 0.90 | Reference for load test configuration YAML; almost certainly contains parameter names, allowed values, defaults, and structure—classic configuration reference content. |
| [Troubleshoot session recordings](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/troubleshoot-browser-session-recordings) | troubleshooting | 0.90 | The article explicitly focuses on resolving problems when saving and viewing browser session recordings, and mentions error codes for configuration, recording start, upload, and viewing. This matches the troubleshooting pattern: symptom → error code → cause → resolution, with product-specific error messages and diagnostic steps that an LLM wouldn’t know from training. |
| [Use service package options](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/how-to-use-service-config-file) | configuration | 0.90 | Reference for playwright.service.config.ts / PlaywrightServiceSetup.cs options; will contain option names, allowed values, and defaults—core configuration reference content. |
| [Troubleshoot issues with browser recording extension](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/troubleshoot-browser-extension) | troubleshooting | 0.86 | The page is explicitly a troubleshooting guide for the Azure App Testing/Azure Load Testing browser recording extension. It focuses on specific symptoms when recording user scenarios, maps them to likely causes, and provides concrete resolution steps unique to this product and extension. This matches the troubleshooting criteria of symptom → cause → solution for a product-specific tool. |
| [JMeter property overrides](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/resource-jmeter-property-overrides) | configuration | 0.85 | Lists specific JMeter properties that Azure Load Testing overrides and ignores; this is a product-specific configuration reference with exact property names and behaviors. |
| [Manage authentication](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/how-to-manage-authentication) | security | 0.85 | Authentication article describing Microsoft Entra ID usage and access tokens; likely includes specific auth flows, constraints (e.g., cannot disable Entra ID), and token usage patterns—product-specific security configuration. |
| [Manage workspace access](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/how-to-manage-workspace-access) | security | 0.85 | Managing workspace access with Azure RBAC; likely lists specific roles, permissions, and scope guidance, which are security configuration details. |
| [Troubleshoot Playwright Workspaces reporting](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/troubleshoot-playwright-workspaces-reporting) | troubleshooting | 0.85 | Troubleshooting for reporting feature; likely includes specific error messages and mitigation steps for viewing reports in the portal, fitting symptom→cause→solution troubleshooting. |
| [Troubleshoot issues in private endpoints tests](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/troubleshoot-private-endpoint-tests) | troubleshooting | 0.85 | Explicit troubleshooting article for private endpoint tests; likely includes specific RBAC requirements, network configuration checks, and symptom→cause→solution steps unique to Azure Load Testing with virtual network injection. |
| [Troubleshoot test run failures](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/troubleshoot-test-run-failures) | troubleshooting | 0.85 | Explicit troubleshooting article for test run issues; likely organized by error messages/symptoms with causes and resolutions specific to Playwright Workspaces. |
| [Configure customer-managed keys](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-configure-customer-managed-keys) | security | 0.80 | Product-specific instructions for enabling CMK via Key Vault and understanding encryption behavior for load testing data. |
| [Determine optimal test suite configuration](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/concept-determine-optimal-configuration) | decision-making | 0.80 | Article explicitly about factors affecting test completion time and determining optimal configuration; likely includes scenario-based guidance and possibly numeric examples for parallelism levels, fitting decision-making with product-specific trade-offs. |
| [Diagnose failing load tests](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-diagnose-failing-load-test) | troubleshooting | 0.80 | Maps test run status and failure symptoms to causes and solutions, including use of JMeter worker logs and dashboard metrics. |
| [Manage access tokens](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/how-to-manage-access-tokens) | security | 0.80 | Access token management article; likely includes token scopes, lifetimes, and how tokens interact with Azure RBAC roles—product-specific security configuration details. |
| [Manage usage limits](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-manage-usage-limits) | limits-quotas | 0.80 | Article is specifically about managing usage limits and monthly Virtual User Hours (VUH); likely includes concrete numeric limits, thresholds, and possibly tier-specific behaviors that qualify as limits/quotas expert knowledge. |
| [Manage users and roles](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-assign-roles) | security | 0.80 | Uses Azure RBAC with specific role-based access patterns for load testing resources; product-specific security configuration. |
| [Test secure endpoints](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-test-secured-endpoints) | security | 0.80 | Lists supported authentication options (tokens, credentials, managed identity, certificates) and how to configure them for tests. |
| [Troubleshoot private workspace](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/troubleshoot-private-websites) | troubleshooting | 0.80 | Explicitly a troubleshooting article for private workspace creation. Summary mentions subnet delegation, region, and permission errors, which implies specific error conditions and their fixes for Playwright Workspaces with private traffic mode. This matches symptom → cause → solution guidance unique to this product. |
| [Troubleshoot the remote MCP server](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/troubleshoot-remote-mcp-server) | troubleshooting | 0.80 | Explicitly a troubleshooting article for the remote MCP server; likely includes concrete error conditions, causes, and resolutions for browser automation flows, which are product-specific diagnostic and remediation details. |
| [Use a managed identity](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-use-a-managed-identity) | security | 0.80 | Explains enabling managed identity on the load testing resource and using it to access Key Vault and simulate auth flows. |
| [Use multiple certificates in tests](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-use-multiple-certificates) | security | 0.80 | Product-specific instructions for using multiple certificates via JKS and Azure Key Vault integration for secure test communication. |
| [Configure server-side monitoring](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-monitor-server-side-metrics) | configuration | 0.75 | Describes how to add Azure app components and which metrics are collected automatically for server-side monitoring. |
| [Configure visual comparisons](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/how-to-configure-visual-comparisons) | best-practices | 0.75 | Addresses unexpected failures due to snapshot differences between local and remote browsers; likely includes concrete configuration tweaks and patterns specific to Playwright Workspaces visual testing, fitting best-practices with product-specific gotchas. |
| [Define test fail criteria](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-define-test-criteria) | configuration | 0.75 | Details supported metrics and threshold configuration for fail/auto-stop criteria, including product-specific behavior. |
| [Parameterize load tests](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-parameterize-load-tests) | configuration | 0.75 | Product-specific parameterization patterns for JMeter/Locust scripts using Azure secrets and environment variables. |
| [Supported Apache JMeter features](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/resource-jmeter-support) | integrations | 0.75 | Details which Apache JMeter features are supported; likely includes lists/tables of supported/unsupported elements and behaviors specific to this integration, which is product-specific integration knowledge. |
| [Secret stores (preview)](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/capabilities/secret-store) | configuration | 0.72 | The page describes using secret stores in Playwright Workspaces to manage credentials for browser automation. Secret store documentation typically includes specific configuration parameters, how to reference secrets from tests or agents, and constraints on usage. These are product-specific configuration options and patterns, not just conceptual security advice, so it qualifies as expert configuration knowledge. |
| [Add HTTP requests to URL-based tests](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-add-requests-to-url-based-test) | configuration | 0.70 | Details specific request definition methods, variable usage, and cURL-based configuration for URL tests—product-specific config patterns. |
| [Analyze test results using AI](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-analyze-test-results-using-actionable-insights) | troubleshooting | 0.70 | Product-specific AI analysis of test data with recommended next steps for resolving performance problems. |
| [Analyze tests using the results dashboard](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-understand-test-run-results-dashboard) | configuration | 0.70 | Details dashboard sections, metrics, and AI insights specific to Azure Load Testing for interpreting test outcomes. |
| [Browser proxies (preview)](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/capabilities/browser-proxies) | configuration | 0.70 | The page explains routing outbound traffic from cloud browsers through user-managed proxy servers. Such capability docs for Playwright Workspaces typically include specific workspace settings, parameters, and constraints for configuring browser proxies (for example, how to specify proxy endpoints, authentication, and supported protocols). These are product-specific configuration details that go beyond generic proxy concepts, so it fits the configuration sub-skill. |
| [Configure for high scale loads](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-high-scale-load) | best-practices | 0.70 | Provides product-specific recommendations on scaling engine instances and interpreting engine health metrics to optimize high-scale tests. |
| [Customize tests with JMeter plugins](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-use-jmeter-plugins) | integrations | 0.70 | Covers how to upload and reference JMeter plugins on Azure test engines, including Azure-specific plugin deployment behavior. |
| [Export test results](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-export-test-results) | configuration | 0.70 | Details export mechanisms (portal, CI artifacts, JMeter backend listener, Locust hooks, storage) specific to Azure Load Testing. |
| [Free trial](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/how-to-try-playwright-workspaces-free) | limits-quotas | 0.70 | Explicitly states free trial duration and usage limits (30 days and 100 browser minutes), which are numeric quotas specific to this service. |
| [Generate load from multiple regions](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-generate-load-from-multiple-regions) | configuration | 0.70 | Explains how to configure multiple Azure regions and load percentages per region—service-specific configuration details. |
| [Monitor data reference](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/monitor-load-testing-reference) | configuration | 0.70 | Described as a data reference for what Azure Monitor collects from Azure Load Testing; likely includes tables of metric names, dimensions, and log categories, which are product-specific configuration/telemetry references. |
| [Optimize Azure Functions](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-optimize-azure-functions) | decision-making | 0.70 | Focuses on optimizing performance and cost using the Flex Consumption plan and a performance optimizer tool; likely includes concrete configuration comparisons (memory size, scale-out settings) and guidance on selecting configurations, fitting decision-making with product-specific thresholds/trade-offs. |
| [Optimize regional latency](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/how-to-optimize-regional-latency) | best-practices | 0.70 | Focuses on minimizing network latency by choosing regions; likely includes concrete recommendations and gotchas specific to how Playwright Workspaces routes tests and results, which are product-specific best practices. |
| [Run load tests in CI/CD](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-configure-load-test-cicd) | deployment | 0.70 | Shows how to wire existing tests into GitHub Actions, Azure Pipelines, and other CI tools with Azure-specific configuration. |
| [Run tests for local and private apps](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/how-to-test-local-applications) | integrations | 0.70 | Describes connecting cloud-hosted browsers to localhost/private networks; likely includes specific configuration patterns and parameters for network exposure in Playwright, which are integration patterns unique to this service. |
| [Run tests in debug mode](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-run-tests-in-debug-mode) | troubleshooting | 0.70 | Explains debug mode constraints (single engine, 10 minutes) and how to use debug logs and request/response data to diagnose issues. |
| [Secure Azure Load Testing with Azure Policy](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-use-azure-policy) | security | 0.70 | Shows how to apply Azure Policy definitions to enforce security and compliance on Load Testing resources. |
| [Supported Azure resource types](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/resource-supported-azure-resource-types) | configuration | 0.70 | The page enumerates exactly which Azure resource types are supported for server-side monitoring in Azure Load Testing and how metrics can be selected per resource. This is product-specific configuration knowledge (what can be configured and monitored) that an LLM is unlikely to know from training. It is not about limits, troubleshooting, or architecture, but about supported resource-type configuration options. |
| [Use JMeter user properties](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-configure-user-properties) | configuration | 0.70 | Describes how to upload and use JMeter user properties files and environment variables in Azure Load Testing, including supported behavior. |
| [CAPTCHA - Web bot auth (preview)](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/capabilities/captcha-handling) | configuration | 0.68 | Page is about configuring Web Bot Auth for Playwright Workspaces to reduce CAPTCHA and anti-bot defenses. While the summary is truncated, this type of capability page typically includes product-specific configuration options (headers, tokens, request patterns, or workspace settings) and concrete guidance on how to enable and tune Web Bot Auth for browser automation. This is configuration-focused rather than generic conceptual content, and the details are specific to Azure App Testing Playwright Workspaces. |
| [Remote MCP server for AI agents](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/how-to-playwright-workspaces-remote-mcp) | integrations | 0.68 | How-to article for connecting AI agents to the Playwright Workspaces remote MCP server, including MCP-specific tools, capabilities, and interaction patterns that are product- and protocol-specific integration knowledge beyond generic browser automation. |
| [Automate load tests with Azure Pipelines](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/quickstart-add-load-test-cicd) | deployment | 0.65 | Shows how to wire Azure Load Testing into Azure Pipelines directly from the portal; product-specific CI/CD integration and constraints. |
| [Compare test runs](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-compare-multiple-test-runs) | configuration | 0.65 | Explains how to select runs, mark baselines, and interpret trends metrics—product-specific analysis workflow. |
| [Create a load test with a JMeter script](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-create-and-run-load-test-with-jmeter-script) | integrations | 0.65 | Product-specific guidance on using Apache JMeter scripts with Azure Load Testing, including supported JMeter functionality and Azure-specific integration behavior. |
| [Move across resource groups or subscriptions](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-move-between-resource-groups-subscriptions) | decision-making | 0.65 | Explains when and how to move resources, including metadata-only nature of moves and impact on data and configuration. |
| [Move between regions](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-move-between-regions) | decision-making | 0.65 | Provides guidance and constraints for recreating resources in another region, including implications for data and capacity planning. |
| [Read data from a CSV file](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-read-csv-data) | integrations | 0.65 | Explains product-specific handling of CSV data for JMeter and Locust scripts within Azure Load Testing. |
| [Schedule load tests](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-schedule-tests) | configuration | 0.65 | Describes how to configure multiple schedules per test and scheduling behavior—product-specific configuration details. |
| [Test private endpoints](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-test-private-endpoint) | architecture-patterns | 0.65 | Describes architecture and flow for testing private endpoints via VNet injection, including when and how to use this pattern. |
| [Create & manage test runs (Azure portal)](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-create-manage-test-runs) | configuration | 0.60 | Describes how test runs are created, associated, and managed, including Azure-specific run lifecycle behavior. |
| [Create & manage tests (Azure portal)](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-create-manage-test) | configuration | 0.60 | Product-specific management operations and configuration options for test objects within an Azure Load Testing resource. |
| [Create a load test with a Locust script](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/quickstart-create-run-load-test-with-locust) | integrations | 0.60 | Describes using Locust Python test scripts with Azure Load Testing, a product-specific integration pattern beyond generic SDK usage. |
| [Create and run a load test from Visual Studio Code](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/quickstart-create-run-load-tests-from-visual-studio-code) | integrations | 0.60 | Details integration of Azure Load Testing with the VS Code extension and GitHub Copilot, including product-specific workflow and configuration. |
| [Identify performance bottlenecks](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/tutorial-identify-bottlenecks-azure-portal) | best-practices | 0.60 | Tutorial focuses on diagnosing bottlenecks with specific Azure metrics and dashboard usage patterns for App Service and Cosmos DB. |
| [Load test Azure App Service apps](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/concept-load-test-app-service) | best-practices | 0.60 | Provides product-specific guidance on using environment variables, metrics, and diagnostics when testing App Service-hosted apps. |
| [Scenarios for VNET deployment](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/concept-azure-load-testing-vnet-injection) | architecture-patterns | 0.60 | Explains when to use virtual network injection for different scenarios; product-specific deployment patterns and trade-offs. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Monitor Azure Load Testing](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/monitor-load-testing) | 0.40 | Monitoring overview/reference description but no clear indication of specific metric tables, config parameters, or error mappings; likely conceptual/use overview of Azure Monitor integration. |
| [Private website access (preview)](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/capabilities/private-website-access) | 0.40 | Overview of accessing privately hosted websites with Playwright Workspaces MCP, including preview disclaimer. While it discusses scenarios and use cases, the summary does not show specific configuration tables, limits, or decision matrices; likely high-level configuration/overview rather than expert-level details. |
| [Accelerate Playwright test run and troubleshoot efficiently](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/tutorial-run-end-to-end-tests) | 0.30 | Tutorial for integrating and running tests; primarily step-by-step without clear indication of detailed config matrices, limits, or troubleshooting mappings. |
| [Access privately hosted applications](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/how-to-access-private-websites) | 0.30 | How-to for accessing private websites; summary doesn’t indicate detailed config tables, limits, or error-code-based troubleshooting. |
| [Create a URL-based load test](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/quickstart-create-and-run-load-test) | 0.30 | Portal quickstart for URL-based tests; shows how to create a test but not detailed configuration matrices or quotas. |
| [Create a test from a recording](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/quickstart-create-run-load-tests-from-recording) | 0.30 | Quickstart workflow for recording tests; primarily step-by-step usage without deep config tables or limits. |
| [Enable notifications](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-create-notification-rules) | 0.30 | How-to for configuring notifications; description doesn’t indicate detailed parameter tables, limits, or error mappings beyond standard tutorial content. |
| [Get started with the remote MCP server](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/quickstart-automate-browser-tasks-remote-mcp) | 0.30 | Quickstart focuses on a basic end-to-end example of connecting an AI agent to the remote MCP server and running a simple task; it’s primarily tutorial content without detailed configuration tables, error mappings, or other expert-only specifics. |
| [Run end-to-end tests at scale](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/quickstart-run-end-to-end-tests) | 0.30 | Quickstart for running tests at scale; mostly procedural without indication of detailed config matrices, limits, or troubleshooting mappings. |
| [Session recordings](https://learn.microsoft.com/en-us/azure/app-testing/playwright-cloud-browsers/capabilities/session-recording) | 0.30 | Describes how session recording works and how to save/replay browser sessions. The summary suggests conceptual and procedural content, not tables of configuration parameters, limits, or error-code-based troubleshooting. Lacks clear evidence of expert-only details. |
| [Set up continuous end-to-end testing](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/quickstart-automate-end-to-end-testing) | 0.30 | Quickstart for CI integration; likely step-by-step workflow setup rather than deep configuration reference or limits. |
| [Test App Service web apps](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-create-load-test-app-service) | 0.30 | Tutorial-style guidance for creating a load test from App Service; no indication of numeric limits, config reference tables, or troubleshooting mappings. |
| [Test Azure Functions](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-create-load-test-function-app) | 0.30 | Tutorial for creating a load test for Azure Functions; appears procedural without detailed configuration matrices or limits. |
| [Key concepts](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/concept-load-testing-concepts) | 0.25 | Conceptual key concepts article; likely definitions and high-level behavior without numeric limits or detailed configs. |
| [Manage workspaces](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/how-to-manage-playwright-workspace) | 0.25 | Portal-based management how-to (create/view/delete workspaces); mostly UI steps without detailed configuration parameter tables or limits. |
| [Perform advanced diagnostics with Playwright Workspaces observability](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/quickstart-observability-with-playwright-workspaces) | 0.20 | Quickstart-style observability guide; likely step-by-step instructions for saving recordings and reports to Azure Storage and viewing them in the portal. No indication of specific limits, error codes, config tables, or product-unique diagnostic mappings. |
| [Responsible AI FAQs](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/responsible-ai-faq) | 0.20 | Responsible AI FAQ is likely policy/usage/ethics oriented; not focused on technical limits, configuration, or troubleshooting details. |
| [Run Playwright tests at scale](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/overview-run-playwright-tests-at-scale) | 0.20 | Describes running tests at scale conceptually; no concrete limits, config tables, or troubleshooting mappings. |
| [What is Azure App Testing?](https://learn.microsoft.com/en-us/azure/app-testing/overview-what-is-azure-app-testing) | 0.20 | High-level overview of Azure App Testing; no detailed limits, configs, or error mappings. |
| [What is Azure Load Testing?](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/overview-what-is-azure-load-testing) | 0.20 | Conceptual overview of Azure Load Testing; lacks numeric limits, config tables, or troubleshooting details. |
| [What is Playwright Workspaces?](https://learn.microsoft.com/en-us/azure/app-testing/playwright-workspaces/overview-what-is-microsoft-playwright-workspaces) | 0.20 | High-level overview of Playwright Workspaces; no specific limits, configs, or error details. |
