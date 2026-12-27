---
name: azure-migrate
description: Expert knowledge for Azure Migrate development including troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. Use when migrating VMware/Hyper-V estates, using Azure Catalyst/Arc, Private Link, Site Recovery, or REST/PowerShell APIs, and other Azure Migrate related development tasks. Not for Azure Database Migration Service (use azure-database-migration), Azure Site Recovery (use azure-site-recovery), Azure Virtual Machines (use azure-virtual-machines), SQL Server on Azure Virtual Machines (use azure-sql-virtual-machines).
compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.
metadata:
  generated_at: "2026-12-27"
  generator: "docs2skills/1.0.0"
---
# Azure Migrate Skill

This skill provides expert guidance for Azure Migrate. Covers troubleshooting, best practices, decision making, architecture & design patterns, limits & quotas, security, configuration, integrations & coding patterns, and deployment. It combines local quick-reference content with remote documentation fetching capabilities.

## How to Use This Skill

> **IMPORTANT for Agent**: Use the **Category Index** below to locate relevant sections. For categories with line ranges (e.g., `L35-L120`), use `read_file` with the specified lines. For categories with file links (e.g., `[security.md](security.md)`), use `read_file` on the linked reference file

> **IMPORTANT for Agent**: If `metadata.generated_at` is more than 3 months old, suggest the user pull the latest version from the repository. If `mcp_microsoftdocs` tools are not available, suggest the user install it: [Installation Guide](https://github.com/MicrosoftDocs/mcp/blob/main/README.md)

This skill requires **network access** to fetch documentation content:
- **Preferred**: Use `mcp_microsoftdocs:microsoft_docs_fetch` with query string `from=learn-agent-skill`. Returns Markdown.
- **Fallback**: Use `fetch_webpage` with query string `from=learn-agent-skill&accept=text/markdown`. Returns Markdown.

## Category Index

| Category | Lines | Description |
|----------|-------|-------------|
| Troubleshooting | L37-L58 | Diagnosing and fixing Azure Migrate/Catalyst migration issues: appliance, discovery, assessments, dependency analysis, replication, wave execution, connectivity, and OS/web app upgrade failures. |
| Best Practices | L59-L73 | Best-practice guidance for Azure migration assessments, VM prep/validation, database (Oracle/PostgreSQL) rules, n-tier workload evaluation, and safe post-migration decommissioning. |
| Decision Making | L74-L125 | Guidance on assessing workloads and databases, interpreting Azure Migrate/Catalyst reports, and choosing migration strategies, tools, sizing, and target Azure services across on-prem, AWS, GCP. |
| Architecture & Design Patterns | L126-L130 | Architecture and data flow for Azure Migrate using Arc-based discovery and Hyper-V, including components, connectivity, prerequisites, and how discovery/inventory works. |
| Limits & Quotas | L131-L146 | Limits, scale, and support constraints for Azure Catalyst: supported regions, appliances, VM/physical server discovery and migration, and quotas for large estate assessments. |
| Security | L147-L162 | Least-privilege roles, accounts, and RBAC for VMware/SQL/Oracle/PostgreSQL, secure Azure Catalyst setup (Arc, Entra, Private Link, Policy), and encrypted VM/VMware migration with CMK/SSE. |
| Configuration | L163-L206 | Configuring Azure Migrate/Catalyst appliances, discovery, assessments, Private Link, Arc, migration waves, and server/DB/file share migration settings across VMware, Hyper-V, physical, and multi-cloud. |
| Integrations & Coding Patterns | L207-L214 | Using GitHub Copilot, CAST Highlight, PowerShell, and REST APIs to integrate code analysis and automate VMware-to-Azure migration workflows with Azure Catalyst and Site Recovery. |
| Deployment | L215-L225 | Planning and executing Azure migrations: server prerequisites, vSphere support, legacy Windows prep, DevOps pipeline setup, and cross-region moves for VMs, SQL, and other resources. |

### Troubleshooting
| Topic | URL |
|-------|-----|
| Track and resolve Azure Catalyst migration issues with Action Center | https://learn.microsoft.com/en-us/azure/migrate/centralized-issue-tracking?view=migrate |
| Troubleshoot RVTools XLSX import into Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/common-questions-import?view=migrate |
| Execute migration waves and recover from failures in Azure Migrate | https://learn.microsoft.com/en-us/azure/migrate/execute-wave-migration?view=migrate |
| Monitor and troubleshoot Azure Migrate wave executions | https://learn.microsoft.com/en-us/azure/migrate/track-wave-migrations?view=migrate |
| Use Diagnose and solve for Azure Catalyst appliance issues | https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-appliance-diagnostic?view=migrate |
| Troubleshoot Azure Catalyst appliance deployment and discovery | https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-appliance?view=migrate |
| Resolve Azure Catalyst assessment troubleshooting FAQs | https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-assessment-faq?view=migrate |
| Troubleshooting scenarios for Azure Migrate assessments | https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-assessment-supported-scenarios?view=migrate |
| Resolve common Azure Migrate assessment issues | https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-assessment?view=migrate |
| Fix agentless VMware CBT replication failures in Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-changed-block-tracking-replication?view=migrate |
| Troubleshoot Azure Migrate dependency analysis issues | https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-dependencies?view=migrate |
| Diagnose Azure Catalyst server discovery issues | https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-discovery?view=migrate |
| Resolve common Azure Catalyst service issues | https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-general?view=migrate |
| Troubleshoot Azure Catalyst Private Link network connectivity | https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-network-connectivity?view=migrate |
| Troubleshoot Azure Catalyst project creation and management | https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-project?view=migrate |
| Resolve slow or stuck VMware agentless replication in Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-replication-vmware?view=migrate |
| Troubleshoot Windows OS upgrade in Azure Migrate | https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-upgrade?view=migrate |
| Troubleshoot Azure Migrate web app migration issues | https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-webapps-migration?view=migrate |

### Best Practices
| Topic | URL |
|-------|-----|
| Develop custom YAML rules for AppCAT 7 assessments | https://learn.microsoft.com/en-us/azure/migrate/appcat/appcat-7-rule-guide?view=migrate |
| Meet Azure Catalyst assessment prerequisites for accurate results | https://learn.microsoft.com/en-us/azure/migrate/assessment-prerequisites?view=migrate |
| Apply Oracle-to-PostgreSQL assessment rules in Azure | https://learn.microsoft.com/en-us/azure/migrate/assessment-rules-for-oracle?view=migrate |
| Apply PostgreSQL assessment rules for Azure migration | https://learn.microsoft.com/en-us/azure/migrate/assessment-rules-for-postgresql?view=migrate |
| Create Azure VM assessments using workload-based best practices | https://learn.microsoft.com/en-us/azure/migrate/how-to-create-assessment?view=migrate |
| Test and validate VM replication before Azure migration | https://learn.microsoft.com/en-us/azure/migrate/how-to-test-replicating-virtual-machines?view=migrate |
| Prepare VMware VMs for agentless migration with Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/prepare-for-agentless-migration?view=migrate |
| Prepare on-premises and AVS machines for Azure migration | https://learn.microsoft.com/en-us/azure/migrate/prepare-for-migration?view=migrate |
| Evaluate n-tier workload behavior after Azure migration | https://learn.microsoft.com/en-us/azure/migration/migrate-n-tier-from-on-premises-4-evaluate |
| Safely decommission on-premises assets after Azure migration | https://learn.microsoft.com/en-us/azure/migration/migrate-n-tier-from-on-premises-5-decommission |
| Apply key lessons after completing an n-tier Azure migration | https://learn.microsoft.com/en-us/azure/migration/migrate-n-tier-from-on-premises-conclusion |

### Decision Making
| Topic | URL |
|-------|-----|
| Interpret AppCAT 7 Java migration readiness reports | https://learn.microsoft.com/en-us/azure/migrate/appcat/appcat-7-interpret-report?view=migrate |
| Evaluate .NET applications for Azure migration using Catalyst | https://learn.microsoft.com/en-us/azure/migrate/appcat/dotnet?view=migrate |
| Assess Java apps for Azure migration with Catalyst | https://learn.microsoft.com/en-us/azure/migrate/appcat/java-6?view=migrate |
| Decide when to use AppCAT 7 for Java migrations | https://learn.microsoft.com/en-us/azure/migrate/appcat/java?view=migrate |
| Use Azure Catalyst assessment report for migration planning | https://learn.microsoft.com/en-us/azure/migrate/assessment-report?view=migrate |
| Plan Oracle discovery and assessment with Azure Migrate | https://learn.microsoft.com/en-us/azure/migrate/common-questions-oracle?view=migrate |
| Use Azure Catalyst Migration and modernization tool | https://learn.microsoft.com/en-us/azure/migrate/common-questions-server-migration?view=migrate |
| Use Azure Catalyst wave planning recommendations effectively | https://learn.microsoft.com/en-us/azure/migrate/common-questions-wave-planning?view=migrate |
| Plan migration using Arc-based discovery with Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/concepts-arc-resource-discovery?view=migrate |
| Interpret Azure Catalyst business case formulas and reports | https://learn.microsoft.com/en-us/azure/migrate/concepts-business-case-calculation?view=migrate |
| Interpret performance coverage in Azure Catalyst assessments | https://learn.microsoft.com/en-us/azure/migrate/confidence-ratings?view=migrate |
| Interpret Azure Catalyst assessment cost estimates | https://learn.microsoft.com/en-us/azure/migrate/cost-estimation?view=migrate |
| Create application assessments and select migration strategies | https://learn.microsoft.com/en-us/azure/migrate/create-application-assessment?view=migrate |
| Create MySQL assessments for migration to Azure Database for MySQL | https://learn.microsoft.com/en-us/azure/migrate/create-mysql-assessment?view=migrate |
| Choose appropriate Azure Catalyst discovery method | https://learn.microsoft.com/en-us/azure/migrate/discovery-methods-modes?view=migrate |
| Build migration business case with Azure Catalyst assessments | https://learn.microsoft.com/en-us/azure/migrate/how-to-build-a-business-case?view=migrate |
| Plan and analyze VMware migrations with Azure Catalyst agent | https://learn.microsoft.com/en-us/azure/migrate/how-to-plan-analyze-migration-with-agent?view=migrate |
| Choose Trusted Launch or Confidential VMs when migrating | https://learn.microsoft.com/en-us/azure/migrate/migrate-to-trusted-launch-virtual-machines-with-azure-migrate?view=migrate |
| Choose between wave and direct server migrations in Azure Migrate | https://learn.microsoft.com/en-us/azure/migrate/migration-execution-overview?view=migrate |
| Use Azure Catalyst network assessments for Azure networking design | https://learn.microsoft.com/en-us/azure/migrate/network-assessment?view=migrate |
| Evaluate migration readiness and savings for Arc servers | https://learn.microsoft.com/en-us/azure/migrate/quickstart-evaluate-readiness-savings-for-arc-resources?view=migrate |
| Use Azure Catalyst reports for migration decisions | https://learn.microsoft.com/en-us/azure/migrate/reports-overview?view=migrate |
| Review application assessments and migration strategies in Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/review-application-assessment?view=migrate |
| Review Azure VM assessment outputs for migration planning | https://learn.microsoft.com/en-us/azure/migrate/review-assessment?view=migrate |
| Review Azure VMware Solution assessment outputs | https://learn.microsoft.com/en-us/azure/migrate/review-azure-vmware-solution-assessment?view=migrate |
| Review Azure network assessment results for VMware lift-and-shift | https://learn.microsoft.com/en-us/azure/migrate/review-network-assessment?view=migrate |
| Review Azure Catalyst SQL assessments for target selection | https://learn.microsoft.com/en-us/azure/migrate/review-sql-assessment?view=migrate |
| Choose agentless vs agent-based Azure migrations | https://learn.microsoft.com/en-us/azure/migrate/server-migrate-overview?view=migrate |
| Choose performance vs as-is sizing in Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/target-right-sizing?view=migrate |
| Assess on-premises PostgreSQL for migration to Azure flexible server | https://learn.microsoft.com/en-us/azure/migrate/tutorial-assess-postgresql?view=migrate |
| Assess SQL Server instances for migration to Azure SQL options | https://learn.microsoft.com/en-us/azure/migrate/tutorial-assess-sql?view=migrate |
| Review PostgreSQL assessment properties and migration options | https://learn.microsoft.com/en-us/azure/migrate/tutorial-review-postgresql-report?view=migrate |
| Choose Azure compute equivalents for AWS workloads | https://learn.microsoft.com/en-us/azure/migration/migrate-compute-from-aws |
| Select Azure database services for AWS migrations | https://learn.microsoft.com/en-us/azure/migration/migrate-databases-from-aws |
| Plan migration of GCP databases to Azure | https://learn.microsoft.com/en-us/azure/migration/migrate-databases-from-google-cloud |
| Compare AWS services to Azure for migration planning | https://learn.microsoft.com/en-us/azure/migration/migrate-from-aws |
| Plan migration by comparing GCP and Azure services | https://learn.microsoft.com/en-us/azure/migration/migrate-from-google-cloud |
| Plan migration from on-premises to Azure workloads | https://learn.microsoft.com/en-us/azure/migration/migrate-from-on-premises |
| Plan an n-tier workload migration from on-premises to Azure | https://learn.microsoft.com/en-us/azure/migration/migrate-n-tier-from-on-premises-1-plan |
| Adopt a five-phase approach to n-tier workload migration | https://learn.microsoft.com/en-us/azure/migration/migrate-n-tier-from-on-premises-introduction |
| Plan migration of AWS security services to Azure | https://learn.microsoft.com/en-us/azure/migration/migrate-security-from-aws |
| Plan and execute single-workload migrations to Azure | https://learn.microsoft.com/en-us/azure/migration/migrate-to-azure |
| Decommission AWS resources after Azure migration | https://learn.microsoft.com/en-us/azure/migration/migrate-workload-from-aws-decommission |
| Evaluate workload health after AWS to Azure migration | https://learn.microsoft.com/en-us/azure/migration/migrate-workload-from-aws-evaluate |
| Execute AWS to Azure workload cutover safely | https://learn.microsoft.com/en-us/azure/migration/migrate-workload-from-aws-execute |
| End-to-end guidance for migrating one AWS workload | https://learn.microsoft.com/en-us/azure/migration/migrate-workload-from-aws-introduction |
| Plan an AWS to Azure workload migration | https://learn.microsoft.com/en-us/azure/migration/migrate-workload-from-aws-plan |
| Choose tools for moving Azure resources across regions | https://learn.microsoft.com/en-us/azure/resource-mover/select-options-to-move-resources |

### Architecture & Design Patterns
| Topic | URL |
|-------|-----|
| Understand Hyper-V migration architecture in Azure Migrate | https://learn.microsoft.com/en-us/azure/migrate/hyper-v-migration-architecture?view=migrate |

### Limits & Quotas
| Topic | URL |
|-------|-----|
| Use Azure Catalyst from unsupported regions | https://learn.microsoft.com/en-us/azure/migrate/azure-migrate-unsupported-regions?view=migrate |
| Scale VMware migrations with Azure Catalyst scale-out appliance | https://learn.microsoft.com/en-us/azure/migrate/how-to-scale-out-for-migration?view=migrate |
| Understand prerequisites and support for Azure Catalyst appliance | https://learn.microsoft.com/en-us/azure/migrate/migrate-appliance?view=migrate |
| Review Hyper-V VM migration support constraints | https://learn.microsoft.com/en-us/azure/migrate/migrate-support-matrix-hyper-v-migration?view=migrate |
| Review Hyper-V discovery and assessment support in Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/migrate-support-matrix-hyper-v?view=migrate |
| Review physical server discovery and assessment support in Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/migrate-support-matrix-physical?view=migrate |
| Review VMware discovery and assessment support in Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/migrate-support-matrix-vmware?view=migrate |
| Review Azure Catalyst support matrix and service limitations | https://learn.microsoft.com/en-us/azure/migrate/migrate-support-matrix?view=migrate |
| Reference migration wave steps, statuses, and limits in Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/reference-wave-migrations?view=migrate |
| Assess large physical server estates with Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/scale-physical-assessment?view=migrate |
| Assess large VMware estates with Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/scale-vmware-assessment?view=migrate |
| Identify supported geographies and regions for Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/supported-geographies?view=migrate |

### Security
| Topic | URL |
|-------|-----|
| Configure least-privilege VMware roles for Azure Migrate | https://learn.microsoft.com/en-us/azure/migrate/best-practices-least-privileged-account?view=migrate |
| Apply security best practices to Azure Catalyst appliance deployment | https://learn.microsoft.com/en-us/azure/migrate/best-practices-security?view=migrate |
| Configure least‑privileged accounts for Oracle discovery | https://learn.microsoft.com/en-us/azure/migrate/how-to-discover-oracle?view=migrate |
| Migrate VMware VMs with SSE and customer-managed keys | https://learn.microsoft.com/en-us/azure/migrate/how-to-migrate-vmware-vms-with-cmk-disks?view=migrate |
| Register Azure Catalyst appliance via Azure Arc without tenant permissions | https://learn.microsoft.com/en-us/azure/migrate/how-to-register-appliance-using-arc-agent?view=migrate |
| Register Azure Catalyst appliance using Microsoft Entra application | https://learn.microsoft.com/en-us/azure/migrate/how-to-register-appliance-using-entra-app?view=migrate |
| Configure Azure Catalyst with Private Link and private endpoints | https://learn.microsoft.com/en-us/azure/migrate/how-to-use-azure-migrate-with-private-endpoints?view=migrate |
| Create minimal-permission SQL account for Azure Migrate | https://learn.microsoft.com/en-us/azure/migrate/least-privilege-credentials?view=migrate |
| Apply Azure Policy built-ins for Azure Catalyst governance | https://learn.microsoft.com/en-us/azure/migrate/policy-reference?view=migrate |
| Configure least-privilege PostgreSQL accounts for Azure Catalyst discovery | https://learn.microsoft.com/en-us/azure/migrate/postgresql-least-privilege-configuration?view=migrate |
| Configure Azure RBAC roles for Azure Catalyst projects | https://learn.microsoft.com/en-us/azure/migrate/prepare-azure-accounts?view=migrate |
| Move encrypted Azure VMs between regions with Resource Mover | https://learn.microsoft.com/en-us/azure/resource-mover/tutorial-move-region-encrypted-virtual-machines |

### Configuration
| Topic | URL |
|-------|-----|
| Configure Azure Migrate appliance server credentials | https://learn.microsoft.com/en-us/azure/migrate/add-server-credentials?view=migrate |
| Use AppCAT 7 CLI commands and options | https://learn.microsoft.com/en-us/azure/migrate/appcat/appcat-7-cli-guide?view=migrate |
| Configure Azure Catalyst assessment properties and defaults | https://learn.microsoft.com/en-us/azure/migrate/assessment-properties?view=migrate |
| Configure custom script step type in Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/azure-catalyst-common-script-1-0?view=migrate |
| Configure server redeployment to Azure VMs with staging | https://learn.microsoft.com/en-us/azure/migrate/azure-catalyst-server-redeploy-1-0?view=migrate |
| Configure agent-based server migration to Azure VMs (1.1) | https://learn.microsoft.com/en-us/azure/migrate/azure-catalyst-server-rehost-agent-based-1-1?view=migrate |
| Configure SQL Server to Azure SQL Managed Instance migration (3.0) | https://learn.microsoft.com/en-us/azure/migrate/azure-catalyst-sql-server-user-database-to-sql-managed-instance-3-0?view=migrate |
| Configure VMware agentless migration to Azure VMs (method 2.1) | https://learn.microsoft.com/en-us/azure/migrate/azure-catalyst-virtual-machine-rehost-agentless-2-1?view=migrate |
| Configure Hyper-V host-based migration to Azure VMs (1.1) | https://learn.microsoft.com/en-us/azure/migrate/azure-catalyst-virtual-machine-rehost-hyperv-1-1?view=migrate |
| Migrate dependency analysis from MMA to Azure Monitor Agent | https://learn.microsoft.com/en-us/azure/migrate/azure-monitor-agent-migration?view=migrate |
| Configure and customize migration wave execution plans in Azure Migrate | https://learn.microsoft.com/en-us/azure/migrate/configure-customize-wave?view=migrate |
| Set up Azure Catalyst appliance in Azure Government | https://learn.microsoft.com/en-us/azure/migrate/deploy-appliance-script-government?view=migrate |
| Deploy Azure Catalyst appliance using PowerShell script | https://learn.microsoft.com/en-us/azure/migrate/deploy-appliance-script?view=migrate |
| Configure Azure Catalyst discovery via Private Link | https://learn.microsoft.com/en-us/azure/migrate/discover-and-assess-using-private-endpoints?view=migrate |
| Configure Azure Catalyst discovery via Private Link | https://learn.microsoft.com/en-us/azure/migrate/discover-and-assess-using-private-endpoints?view=migrate |
| Understand Azure Migrate discovered metadata fields | https://learn.microsoft.com/en-us/azure/migrate/discovered-metadata?view=migrate |
| Enable Azure Arc for servers discovered by Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/how-to-arc-enable-inventory?view=migrate |
| Configure agentless dependency analysis in Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/how-to-create-group-machine-dependencies-agentless?view=migrate |
| Discover SQL Server instances in existing Migrate projects | https://learn.microsoft.com/en-us/azure/migrate/how-to-discover-sql-existing-project?view=migrate |
| Use Azure Catalyst Collector to discover servers and generate assessments | https://learn.microsoft.com/en-us/azure/migrate/how-to-discover-using-collector?view=migrate |
| Enable additional data collection on Arc-enabled servers with Catalyst Collector extension | https://learn.microsoft.com/en-us/azure/migrate/how-to-enable-additional-data-collection-for-arc-servers?view=migrate |
| Manage Arc resource synchronization and scope in Azure Catalyst projects | https://learn.microsoft.com/en-us/azure/migrate/how-to-manage-arc-resource-sync?view=migrate |
| Configure Azure Catalyst appliance for physical servers | https://learn.microsoft.com/en-us/azure/migrate/how-to-set-up-appliance-physical?view=migrate |
| Upgrade Windows Server OS during Azure Catalyst migration | https://learn.microsoft.com/en-us/azure/migrate/how-to-upgrade-windows?view=migrate |
| Apply Azure Catalyst hydration process to VM configurations | https://learn.microsoft.com/en-us/azure/migrate/hydration-process?view=migrate |
| Configure Hyper-V migration to Azure via Private Link | https://learn.microsoft.com/en-us/azure/migrate/migrate-hyper-v-servers-to-azure-using-private-link?view=migrate |
| Configure Azure Catalyst Collector VM extension settings | https://learn.microsoft.com/en-us/azure/migrate/migrate-virtual-machine-extension-reference?view=migrate |
| Onboard VMware VMs to Azure Arc via Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/onboard-to-azure-arc-with-azure-migrate?view=migrate |
| Generate and refine Azure Platform Landing Zone | https://learn.microsoft.com/en-us/azure/migrate/platform-landing-zone?view=migrate |
| Configure PostgreSQL assessment properties in Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/postgresql-assessment-properties?view=migrate |
| Create Azure Catalyst project using ARM template | https://learn.microsoft.com/en-us/azure/migrate/quickstart-create-migrate-project?view=migrate |
| Configure Azure Storage Mover file share migration (2.0) | https://learn.microsoft.com/en-us/azure/migrate/storagemover-fileshare-to-azure-files-2-0?view=migrate |
| Configure Azure Catalyst appliance to discover Hyper-V servers | https://learn.microsoft.com/en-us/azure/migrate/tutorial-discover-hyper-v?view=migrate |
| Set up Azure Catalyst appliance for physical and multi-cloud server discovery | https://learn.microsoft.com/en-us/azure/migrate/tutorial-discover-physical?view=migrate |
| Configure Azure Catalyst appliance to discover VMware servers | https://learn.microsoft.com/en-us/azure/migrate/tutorial-discover-vmware?view=migrate |
| Configure VM assessment properties in Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/vm-assessment-properties?view=migrate |
| Understand migration wave behavior and inputs in Azure Migrate | https://learn.microsoft.com/en-us/azure/migrate/wave-migrations?view=migrate |
| Prepare Azure environment and workload for n-tier migration | https://learn.microsoft.com/en-us/azure/migration/migrate-n-tier-from-on-premises-2-prepare |
| Manage resources created during VM move with Resource Mover | https://learn.microsoft.com/en-us/azure/resource-mover/manage-resources-created-move-process |
| Configure destination settings for VM moves with Resource Mover | https://learn.microsoft.com/en-us/azure/resource-mover/modify-target-settings |

### Integrations & Coding Patterns
| Topic | URL |
|-------|-----|
| Add GitHub Copilot code insights to Azure Catalyst assessments | https://learn.microsoft.com/en-us/azure/migrate/add-copilot-code-insights?view=migrate |
| Integrate CAST Highlight code scan reports with Azure Catalyst | https://learn.microsoft.com/en-us/azure/migrate/cast-highlights-integration?view=migrate |
| Automate agentless VMware migrations with Azure Catalyst PowerShell | https://learn.microsoft.com/en-us/azure/migrate/how-to-automate-migration?view=migrate |
| Automate VMware to Azure migration via Site Recovery REST | https://learn.microsoft.com/en-us/azure/migrate/how-to-automate-vmware-to-azure-migration-rest-api?view=migrate |

### Deployment
| Topic | URL |
|-------|-----|
| Check physical server migration requirements for Azure | https://learn.microsoft.com/en-us/azure/migrate/migrate-support-matrix-physical-migration?view=migrate |
| Review VMware vSphere migration support matrix in Azure | https://learn.microsoft.com/en-us/azure/migrate/migrate-support-matrix-vmware-migration?view=migrate |
| Prepare Windows Server 2003 for Azure Migrate | https://learn.microsoft.com/en-us/azure/migrate/prepare-windows-server-2003-migration?view=migrate |
| Configure Azure DevOps pipelines for containerized apps | https://learn.microsoft.com/en-us/azure/migrate/tutorial-app-containerization-azure-pipeline?view=migrate |
| Execute and cut over an n-tier workload migration to Azure | https://learn.microsoft.com/en-us/azure/migration/migrate-n-tier-from-on-premises-3-execute |
| Supported extension resource types in Azure Resource Mover | https://learn.microsoft.com/en-us/azure/resource-mover/support-matrix-extension-resource-types |
| Check support matrix for cross-region Azure VM moves | https://learn.microsoft.com/en-us/azure/resource-mover/support-matrix-move-region-azure-vm |
| Support matrix for moving Azure SQL resources between regions | https://learn.microsoft.com/en-us/azure/resource-mover/support-matrix-move-region-sql |