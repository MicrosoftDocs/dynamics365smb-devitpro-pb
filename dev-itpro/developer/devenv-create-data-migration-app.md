---
title: Create a Data Migration App Using Facades
description: Learn how to create a Business Central data migration app using facades, staging tables, and events, with C5 and QuickBooks source examples.
author: SusanneWindfeldPedersen
ms.author: solsen
ms.reviewer: solsen
ms.topic: how-to
ms.devlang: al
ms.date: 12/14/2026
ai-usage: ai-assisted
---

# Create a data migration app by using migration facades

Create a data migration app that imports data from another system while reusing record handling in [!INCLUDE[prod_long](../includes/prod_long.md)]. The migration framework provides *facades*, codeunits that expose operations and events for your app to use. Your app handles the source format and mapping. The framework coordinates migration and tracks progress and errors.

The framework includes facades for entities such as customers, vendors, G/L accounts, and items.

This article describes the app creation workflow. Use the C5 and QuickBooks apps as implementation examples, rather than copying an entire app or treating its settings as requirements for your app.

> [!NOTE]
> This framework isn't the SQL replication framework used for cloud migration. If you're extending that process, use [Create custom migration solutions](../administration/cloud-migration-custom-migration.md) instead.

## Prepare your app and source mapping

Before you begin:

- Set up an AL project and download symbols for the [!INCLUDE[prod_short](../includes/prod_short.md)] version you target. Learn more in [Get started with AL](devenv-get-started.md).
- Identify the source entities, their keys, and their relationships. Define how you map them to destination records, dimensions, posting setup, and transactions.
- Plan a test company with the setup and permissions that your migration requires. Decide how to handle existing destination data before importing.
- Check the events, methods, dependencies, and deployment target available in your target version.

> [!IMPORTANT]
> The linked BCApps `main` branch contains development code, not a guarantee of availability in a released version. The C5 and QuickBooks example apps declare `target: OnPrem` in their `app.json` files, and some wizard events have `Scope('OnPrem')`. Don't assume that copying these examples produces a `Cloud`-target app. Check your target version's symbols and scope restrictions. An example app's target setting alone doesn't establish Microsoft's deployment support for that app.

Keep the responsibilities separate:

| Component | Responsibility |
|---|---|
| Your import logic and staging tables | Read the source format and retain source records for mapping and troubleshooting. |
| Your registration and wizard subscribers | Register the migrator, import data, offer entity selection, and start the selected migration. |
| Your entity subscribers | Map staged records through the supplied entity facade. |
| Migration framework and facades | Coordinate processing and expose destination operations, migration status, and error handling. |

Learn more about the general facade pattern in [Module architecture](devenv-blueprint.md).

## Connect your app to the migration workflow

Start with one entity, such as customers, and complete its flow before adding related data.

1. Create staging tables for the source data. Preserve stable source keys so you can trace a destination record or an error back to the imported row. Keep source parsing separate from destination mapping.
2. Create a codeunit for migration registration and wizard integration. Subscribe to `OnRegisterDataMigrator` on `Data Migration Facade`. Call `RegisterDataMigrator` on the supplied `Data Migrator Registration` record with your registration codeunit ID and a description.
3. Subscribe to the wizard callbacks you need, including `OnDataImport`, `OnSelectDataToApply`, and `OnApplySelectedData`. In each callback, first compare the registration record's `No.` with your registration codeunit ID. Exit for other migrators, and set `Handled` only when your app handles the callback.
4. In your import callback, read and validate the source data into staging tables. Report import problems before starting destination processing.
5. In your selection callback, populate the supplied `Data Migration Entity` records for the entities you offer. Use `InsertRecord` with the destination table ID and the source record count. In the apply callback, honor the user's selections and prepare any required setup.
6. Initialize status for each selected entity through `Data Migration Status Facade.InitStatusLine`. Supply the migration type, destination table ID, number of records, staging table ID, and migration codeunit ID. Keep the migration type consistent with the value you use to start migration.
7. Connect each entity's processing to its facade. For customers, the examples associate the customer staging table with `Customer Data Migration Facade` through the status setup. Add the event subscribers described in the next section.
8. Start the initial run with `Data Migration Facade.StartMigration`, using your migration type and `Retry` set to `false`. Let the framework coordinate processing rather than creating a separate loop that bypasses its status and error handling.

## Map records through the supplied facade

Subscribe to the entity facade events for the data you migrate. For example, `Customer Data Migration Facade` raises `OnMigrateCustomer` with a staging record ID and supplies its codeunit instance as `Sender` to the subscriber.

In your customer subscriber:

1. Check that `RecordIdToMigrate.TableNo()` identifies your staging table. Exit for other tables so your subscriber doesn't process another app's data.
2. Get the staging row from the supplied record ID.
3. Use the supplied `Sender` to call `CreateCustomerIfNeeded`, map values through the appropriate setters, and save the changes with `ModifyCustomer(true)`.
4. Add subscribers for related data as needed, such as `OnMigrateCustomerDimensions`, `OnMigrateCustomerPostingGroups`, and `OnMigrateCustomerTransactions`. Apply the staging table check in those subscribers too.

Use the supplied facade instance throughout the callback. The customer facade holds the current destination customer as state. A new, unrelated instance doesn't carry that state. Keep source-specific conversions in your app and use the facade's operations for the destination work they support.

Decide how your app handles dependencies, such as posting groups and accounts, before migrating transactions. Don't assume that creating a customer also migrates its balances or historical entries.

## Follow the C5 and QuickBooks examples

Read each example from wizard integration through status initialization to an entity subscriber. These paths are relative to the app's `src` folder.

| Example | Source files to follow |
|---|---|
| [C5 migration app](https://github.com/microsoft/BCApps/tree/main/src/Apps/DK/C52012DataMigration/app) | `general/wizard/C5WizardIntegration.Codeunit.al` registers the migrator and guards callbacks. `general/wizard/C5DataMigrationMgt.Codeunit.al` handles selection and starts migration. `general/dashboard/C5MigrDashboardMgt.Codeunit.al` initializes status. `customers/C5CustTableMigrator.Codeunit.al` maps staged customers using the supplied facade. |
| [QuickBooks migration app](https://github.com/microsoft/BCApps/tree/main/src/Apps/W1/QBMigration/app) | `Support/MigrationQBWizardIntegration.Codeunit.al`, `Support/MigrationQBMgt.Codeunit.al`, and `Support/MigrationQBDashboardMgt.Codeunit.al` show the corresponding workflow. `Customers/MigrationQBCustomerMigrator.Codeunit.al` shows customer mapping through the same facade pattern. |

Use the [C5 tests](https://github.com/microsoft/BCApps/tree/main/src/Apps/DK/C52012DataMigration/test) and [QuickBooks tests](https://github.com/microsoft/BCApps/tree/main/src/Apps/W1/QBMigration/test) as starting points for your test design. Adapt the mapping and setup to your source system rather than retaining source-specific assumptions.

## Test migration and recovery

Publish your app to a test environment that matches your intended version and target. Run the complete workflow, not only individual mapping procedures.

- Verify registration, import validation, entity selection, counts, and status updates.
- Confirm that subscribers ignore another migrator's registration and another app's staging table.
- Check destination values, dimensions, posting setup, and transactions against the source. Test missing dependencies and existing destination records.
- Introduce an invalid staged record and verify that the framework reports a useful migration error. Correct the data or setup, and test the framework's retry flow.
- Test repeated processing and recovery after partial completion. Define stable mappings and duplicate prevention for records and transactions. Retry support doesn't by itself make your mapping safe to repeat.
- Reconcile record counts and financial totals before treating a migration as complete. Define when staging data can be removed under your retention requirements.

## Extend your app or contribute framework improvements

Use the available events and facade operations to implement source-specific behavior in your own extension. You don't need to change Microsoft code to add mapping through existing extension points.

If the framework lacks an extension point or operation you need, distinguish that product change from your migration app. Partners can also propose and contribute migration facades for additional entities in the Base Application through the BCApps contribution process. Follow the [BCApps contribution guidelines](https://github.com/microsoft/BCApps/blob/main/CONTRIBUTING.md): search existing issues, propose the change, and get Microsoft's approval for the GitHub issue before opening a contribution PR. Link the PR to the approved issue.

## Related information

[Module architecture](devenv-blueprint.md)  
[Get started with AL](devenv-get-started.md)  
[Create custom migration solutions](../administration/cloud-migration-custom-migration.md)  
[BCApps contribution guidelines](https://github.com/microsoft/BCApps/blob/main/CONTRIBUTING.md)
