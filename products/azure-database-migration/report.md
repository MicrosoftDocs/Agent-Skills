---
generated_at: '2026-12-27'
category_descriptions:
  security: Security guidance for Azure DMS migrations, including SQL best practices
    (network, auth, encryption) and configuring custom RBAC roles for MySQL migration
    scenarios.
  decision-making: Guidance on choosing Azure migration tools and understanding which
    database migration scenarios Azure Database Migration Service supports and how
    to select the right approach.
  troubleshooting: Diagnosing and fixing Azure DMS migration failures, MySQL-specific
    issues, classic DMS problems, and source database connectivity errors and timeouts.
  deployment: Using Azure DMS to redeploy or migrate SSIS packages to Azure SQL Database
    or SQL Managed Instance, including configuration steps and migration considerations.
  limits-quotas: Migration-specific limits, unsupported features, and constraints
    when using Azure DMS to move MySQL, PostgreSQL, SQL Managed Instance, MongoDB,
    and hybrid deployments.
  integrations: Automating MySQL-to-Azure Database for MySQL migrations using Azure
    Database Migration Service with PowerShell scripts, parameters, and end-to-end
    workflow examples.
skill_description: Expert knowledge for Azure Database Migration Service development
  including troubleshooting, decision making, limits & quotas, security, integrations
  & coding patterns, and deployment. Use when planning Azure DMS migrations for MySQL,
  PostgreSQL, MongoDB, SSIS-to-Azure SQL, or hybrid workloads, and other Azure Database
  Migration Service related development tasks. Not for Azure Migrate (use azure-migrate),
  Azure SQL Database (use azure-sql-database), Azure SQL Managed Instance (use azure-sql-managed-instance),
  SQL Server on Azure Virtual Machines (use azure-sql-virtual-machines).
use_when: Use when planning Azure DMS migrations for MySQL, PostgreSQL, MongoDB, SSIS-to-Azure
  SQL, or hybrid workloads, and other Azure Database Migration Service related development
  tasks.
confusable_not_for: Not for Azure Migrate (use azure-migrate), Azure SQL Database
  (use azure-sql-database), Azure SQL Managed Instance (use azure-sql-managed-instance),
  SQL Server on Azure Virtual Machines (use azure-sql-virtual-machines).
---
# Azure Database Migration Service Crawl Report

## Summary

- **Total Pages**: 31
- **Fetched**: 31
- **Fetch Failed**: 0
- **Classified**: 15
- **Unclassified**: 16

### Incremental Update
- **New Pages**: 0
- **Updated Pages**: 1
- **Unchanged**: 30
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-database-migration/azure-database-migration.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| decision-making | 2 | 6.5% |
| deployment | 2 | 6.5% |
| integrations | 1 | 3.2% |
| limits-quotas | 4 | 12.9% |
| security | 2 | 6.5% |
| troubleshooting | 4 | 12.9% |
| *(Unclassified)* | 16 | 51.6% |

## Changes

### Updated Pages

- [MySQL Schema Migration](https://learn.microsoft.com/en-us/azure/dms/concepts-migrate-azure-mysql-schema-migration)
  - Updated: 2025-10-16T08:00:00.000Z → 2026-12-21T18:12:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Common errors](https://learn.microsoft.com/en-us/azure/dms/known-issues-troubleshooting-dms) | troubleshooting | 0.90 | Explicitly describes common issues/errors and how to resolve them; classic symptom → cause → solution troubleshooting content. |
| [Source database connectivity](https://learn.microsoft.com/en-us/azure/dms/known-issues-troubleshooting-dms-source-connectivity) | troubleshooting | 0.90 | Organized by source type with specific errors and troubleshooting steps; clear symptom → diagnosis → resolution mappings. |
| [MySQL Custom roles](https://learn.microsoft.com/en-us/azure/dms/resource-custom-roles-mysql-database-migration-service) | security | 0.80 | Custom role setup for DMS with specific permissions/scope is product-specific security configuration. |
| [Services and tools available for data migration scenarios](https://learn.microsoft.com/en-us/azure/dms/dms-tools-matrix) | decision-making | 0.80 | The tools matrix provides detailed, product-specific comparison tables of Microsoft and third‑party migration tools, indicating which tools apply to which database types, migration phases, and scenarios. This is explicit decision guidance for choosing between options based on capabilities and use cases, which fits the decision-making sub-skill and represents expert knowledge not inferable from general training. |
| [MySQL DB to Azure DB for MySQL](https://learn.microsoft.com/en-us/azure/dms/known-issues-azure-mysql-fs-online) | troubleshooting | 0.78 | A 'known issues' page for Azure Database for MySQL migrations typically lists specific error messages, migration failures, and product-specific behaviors with their causes and workarounds. This aligns with troubleshooting (symptom → cause → resolution) and contains expert knowledge about DMS and Azure MySQL migration quirks that are not generic or obvious from training data. |
| [DMS security best practices](https://learn.microsoft.com/en-us/azure/dms/dms-security-best-practices) | security | 0.70 | Security best practices for SQL Server to Azure SQL via DMS likely include product-specific settings (network, storage, Azure SQL security options). |
| [Database migration scenario status](https://learn.microsoft.com/en-us/azure/dms/resource-scenario-status) | decision-making | 0.70 | Scenario support matrix (source/target pairs, online vs offline, preview vs GA) is concrete decision guidance unique to the service. |
| [Frequently asked questions](https://learn.microsoft.com/en-us/azure/dms/faq) | troubleshooting | 0.70 | FAQ pages for a specific migration service typically include product-specific error messages, behavioral quirks, and clarifications (for example, supported scenarios, limitations, and how to address common problems) that go beyond generic concepts. These symptom→answer mappings and service-specific constraints qualify as expert troubleshooting knowledge rather than just conceptual overview. |
| [MongoDB to Azure Cosmos DB for MongoDB](https://learn.microsoft.com/en-us/azure/dms/known-issues-mongo-cosmos-db) | limits-quotas | 0.70 | Describes known issues and limitations for MongoDB to Cosmos DB migrations; these are concrete scenario constraints. |
| [PostgreSQL to Azure DB for PostgreSQL](https://learn.microsoft.com/en-us/azure/dms/known-issues-azure-postgresql-online) | limits-quotas | 0.70 | Lists known issues and migration limitations for this specific scenario, which are product-specific constraints. |
| [SQL Managed Instance](https://learn.microsoft.com/en-us/azure/dms/known-issues-azure-sql-db-managed-instance-online) | limits-quotas | 0.70 | Known issues and limitations for online migrations to SQL Managed Instance (e.g., unsupported data types) are concrete product constraints. |
| [Using hybrid mode](https://learn.microsoft.com/en-us/azure/dms/known-issues-dms-hybrid-mode) | limits-quotas | 0.70 | Known issues/limitations for hybrid mode likely enumerate specific constraints and unsupported scenarios that function as product limits. |
| [Azure SQL Database](https://learn.microsoft.com/en-us/azure/dms/how-to-migrate-ssis-packages) | deployment | 0.60 | Covers how to redeploy SSIS packages to Azure SQL Database via DMS, including deprecation timelines and likely DMS-specific deployment constraints. |
| [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/dms/how-to-migrate-ssis-packages-managed-instance) | deployment | 0.60 | Similar to 20 but for SQL Managed Instance; focuses on DMS-based deployment/migration specifics and deprecation constraints. |
| [MySQL to Azure Database for MySQL (offline)](https://learn.microsoft.com/en-us/azure/dms/migrate-mysql-to-azure-mysql-powershell) | integrations | 0.60 | Collection of DMS PowerShell scripts for offline MySQL migration likely includes specific cmdlet parameters and required configuration values unique to DMS. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [MySQL Consistent Snapshot](https://learn.microsoft.com/en-us/azure/dms/migrate-azure-mysql-consistent-backup) | 0.40 | Describes a feature (consistent snapshot) and options conceptually; summary doesn’t indicate detailed config tables or limits. |
| [MySQL Login Migration](https://learn.microsoft.com/en-us/azure/dms/concepts-migrate-azure-mysql-login-migration) | 0.40 | Explains login migration capability; summary doesn’t indicate specific config parameters, limits, or error mappings. |
| [Migrate databases at scale using automation](https://learn.microsoft.com/en-us/azure/dms/migration-dms-powershell-cli) | 0.30 | Scale migration via PowerShell/CLI tutorial; likely step-by-step commands but not focused on config matrices, limits, or troubleshooting mappings. |
| [MySQL Replicate Changes](https://learn.microsoft.com/en-us/azure/dms/concepts-migrate-azure-mysql-replicate-changes) | 0.30 | High-level description of replicate changes scenario; no explicit expert-level configs or limits in summary. |
| [to Azure DB for PostgreSQL](https://learn.microsoft.com/en-us/azure/dms/tutorial-rds-postgresql-server-azure-db-for-postgresql-online) | 0.30 | RDS PostgreSQL migration tutorial; procedural guidance, not focused on limits, configs, or troubleshooting reference. |
| [to Azure DB for PostgreSQL (Az CLI)](https://learn.microsoft.com/en-us/azure/dms/tutorial-postgresql-azure-postgresql-online) | 0.30 | PostgreSQL online migration via CLI tutorial; likely commands and steps rather than config matrices or error mappings. |
| [to Azure DB for PostgreSQL (Portal)](https://learn.microsoft.com/en-us/azure/dms/tutorial-postgresql-azure-postgresql-online-portal) | 0.30 | PostgreSQL online migration tutorial via portal; summary suggests a walkthrough, not expert reference (limits/configs/troubleshooting). |
| [to Azure Database for MySQL (Replicate Changes)](https://learn.microsoft.com/en-us/azure/dms/tutorial-mysql-azure-external-replicate-changes-portal) | 0.30 | Replicate Changes tutorial; likely step-by-step portal usage without deep config tables or limits. |
| [to Azure Database for MySQL (offline)](https://learn.microsoft.com/en-us/azure/dms/tutorial-mysql-azure-mysql-offline-portal) | 0.30 | Offline MySQL migration tutorial; primarily procedural steps, not focused on limits, configs, or troubleshooting tables. |
| [to Azure Database for MySQL (online)](https://learn.microsoft.com/en-us/azure/dms/tutorial-mysql-azure-external-to-flex-online-portal) | 0.30 | Online MySQL Flexible Server migration tutorial; summary doesn’t show detailed configuration matrices or error mappings. |
| [to Azure Database for MySQL (physical migration)](https://learn.microsoft.com/en-us/azure/dms/tutorial-mysql-azure-external-online-portal-physical) | 0.30 | Physical migration tutorial using Percona XtraBackup; mostly procedural, not configuration or troubleshooting reference content. |
| [Dashboards in Azure Database Migration Service](https://learn.microsoft.com/en-us/azure/dms/database-migration-service-dashboard) | 0.20 | Dashboard overview; likely UI description rather than detailed config matrices or troubleshooting mappings. |
| [to Azure Cosmos DB for MongoDB (offline)](https://learn.microsoft.com/en-us/azure/dms/tutorial-mongodb-cosmos-db) | 0.20 | MongoDB offline migration tutorial; summary is high-level and part of a series, not clearly a reference for limits/configs/errors. |
| [to Azure Cosmos DB for MongoDB (online)](https://learn.microsoft.com/en-us/azure/dms/tutorial-mongodb-cosmos-db-online) | 0.20 | MongoDB online migration tutorial; similar to 17, mainly process-oriented. |
| [What is Azure Database Migration Service?](https://learn.microsoft.com/en-us/azure/dms/dms-overview) | 0.10 | High-level service overview without concrete limits, configs, or error details. |
| [MySQL Schema Migration](https://learn.microsoft.com/en-us/azure/dms/concepts-migrate-azure-mysql-schema-migration) | - | Appears to be a conceptual/feature overview of MySQL Schema Migration for Azure Database for MySQL without visible tables of limits, configuration parameter matrices, error-code-based troubleshooting, or decision matrices. No clear evidence of product-specific numeric limits, config ranges, or detailed error mappings from the provided summary. |
