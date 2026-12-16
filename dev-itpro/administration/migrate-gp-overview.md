---
title: Dynamics GP Migration to Business Central Online
description: Plan your Dynamics GP migration to Business Central online. Explore the migration roadmap, supported data, readiness checks, and links to detailed guidance.
author: jswymer
ms.topic: overview
ms.reviewer: jswymer
ms.search.keywords: cloud, edge
ms.search.form: 2502, 4003
ms.date: 12/15/2026
ms.author: jswymer
ms.custom: bap-template
ai-usage: ai-assisted
---

# Migrate from Dynamics GP to Business Central online

Migrating from Dynamics GP on-premises to Business Central online involves assessing your environment, configuring migration, migrating and validating data, and completing the transition to Business Central.

Use this overview to understand the stages of migrating from Dynamics GP on-premises to Business Central online and find guidance for each task.

> [!IMPORTANT]
> [!INCLUDE [bc-cloud-migrate-prod](../includes/bc-cloud-migrate-prod.md)]

## Migration roadmap

Use the roadmap to find your next task. Typically, you first test migration in a sandbox environment before running the final migration in production.

### Assess and prepare

Establish whether your Dynamics GP environment is ready for migration and agree on the scope and approach.

1. **Assess readiness:** Evaluate migration options and review source data for potential issues. Learn more in [Prepare and plan for cloud migration from Dynamics GP](cloud-migration-plan-prepare-gp.md).
1. **Plan the migration:** Decide which companies and data to migrate, define the timeline and resources, and plan the final cutover. Learn more in [Determine your migration approach](cloud-migration-plan-prepare-gp.md#determine-your-migration-approach).
1. **Verify prerequisites:** Confirm that your source and destination environments meet the requirements before setup. Learn more in [Cloud migration prerequisites for Dynamics GP](cloud-migration-prerequisites-gp.md).

### Configure the migration

Connect your Dynamics GP environment to Business Central online and choose the data to migrate.

1. **Set up cloud migration:** Establish the connection to the GP database and select the companies to migrate. Learn more in [Run cloud migration setup for Dynamics GP migration](migration-setup-gp.md).
1. **Configure company migration:** Choose company data and review migration options before your first replication run. Learn more in [Configure Dynamics GP company migration](migrate-gp-configure-companies.md).

### Migrate and validate

Move the GP data to Business Central and confirm that the results meet your business requirements.

1. **Replicate the data:** Copy GP data into migration tables in the online environment, review results, and resolve replication errors. Learn more in [Run and manage data replication](migrate-data-replication-run.md).
1. **Transform the data:** Data upgrade transforms the replicated GP data into Business Central data. Learn more in [Upgrade data for Dynamics GP cloud migration](migration-data-upgrade-gp.md).
1. **Validate the results:** Investigate migration validation discrepancies and review the migrated data against your business requirements. Learn more in [Validate Dynamics GP data migration](migrate-gp-validation.md).

### Complete and go live

Complete the migration and prepare Business Central for production use.

1. **Finish migration:** Complete transformation, posting, historical migration, and validation before disabling cloud migration.
1. **Set up user access:** Confirm that users have the required accounts, licenses, and permissions in Business Central.
1. **Go live:** Complete the planned cutover, including stopping data entry in GP before the final migration. After migration and validation are complete, switch production work to Business Central.

Learn more in [Complete Dynamics GP cloud migration to Business Central online](migration-finish-gp.md).

## Decide what data to migrate

Before configuring migration, determine which companies and data you want to move. In general, the cloud migration tool migrates the following data:

- System and company setup, such as payment terms, shipping method, and sites
- Master data for accounts, customers, vendors, and items
- Transactional data
- Classes for customers, vendors, and items
- Vendor 1099
- Historical data

The company data that is migrated is configurable as part of the cloud migration setup. Learn more in [Configure Dynamics GP company migration](migrate-gp-configure-companies.md) and [Dynamics GP data migrated to Business Central online](migrate-dynamics-gp.md).

## Protect the Business Central target environment

Keep GP as the operative environment until you complete migration. Avoid entering data in the target online companies because rerunning migration can overwrite it.

Review user access before configuring migration to help prevent unintended changes to the target companies. Learn more in [Protect target company data](migration-setup-gp.md#protect-target-company-data).

## Next steps

Start with [Prepare and plan for cloud migration from Dynamics GP](cloud-migration-plan-prepare-gp.md). If you already planned your migration and verified the prerequisites, continue to [Run cloud migration setup for Dynamics GP migration](migration-setup-gp.md).

## Related information

Learn more about replication, transformation, and the migration components in [How cloud migration moves Dynamics GP data](migrate-gp-how-it-works.md).

[FAQ about migrating to Business Central online from on-premises solutions](faq-migrate-data.md)\
[Dynamics GP data migrated to Business Central online](migrate-dynamics-gp.md)\
[Managing capacity](tenant-admin-center-capacity.md)
