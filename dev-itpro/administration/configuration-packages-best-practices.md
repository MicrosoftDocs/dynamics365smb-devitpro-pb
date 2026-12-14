---
title: Configuration Package Best Practices
description: Choose configuration package settings, plan table dependencies, and test imports to configure new Business Central companies reliably and manage performance.
author: jswymer
ms.topic: best-practice
ms.devlang: al
ms.date: 12/14/2026
ms.author: jswymer
ms.reviewer: jswymer
ai-usage: ai-assisted
---

# Best practices for configuration packages

Configuration packages help you reuse setup and load data when you implement a new company in [!INCLUDE [prod_short](../includes/prod_short.md)]. Plan the package boundaries, field validation, and processing sequence before you import data. These decisions affect both the resulting records and the time it takes to apply a package.

## Decide whether to use configuration packages

Use configuration packages for initial company setup and migration into a new company. They work well for reusable setup and master data, such as customers, vendors, and items.

| Your task | Recommended approach |
|---|---|
| Reuse setup across new companies | Create and test configuration packages for each functional area. |
| Load setup and master data for a new implementation | Use configuration packages when a supported migration tool doesn't meet the requirement. Test the load in a sandbox first. |
| Migrate from a supported product or version | Start with the supported migration tools or migration app. Learn more about available paths in [Migrate on-premises data to Business Central online](migrate-data.md). |
| Import or export data in an established production company | Use a purpose-built import, such as an XMLport, rather than a configuration package. Learn more about XMLports in [XMLport overview](../developer/devenv-xmlport-overview.md). |
| Edit records through a supported page | Consider **Edit in Excel** when the page supports it. Learn more about this option in [View and edit in Excel from Business Central](/dynamics365/business-central/across-work-with-excel). |
| Transfer opening balances | Import journal lines, review them, and post through journals. Don't import directly into posted ledger-entry tables. |
| Build a recurring integration | Use APIs or an integration extension designed for the business process, rather than repeated package imports. Learn more about integration options in [Integrating with Business Central](../developer/integration-overview.md). |

> [!IMPORTANT]
> Configuration packages are intended for first-time company setup, not for maintaining companies that are already in production. Large imports can affect performance and prevent other users from using [!INCLUDE [prod_short](../includes/prod_short.md)] during processing.

## Design small, reusable packages

Create separate packages for functional areas, such as sales or manufacturing, or for migration phases, such as setup and master data. Smaller packages are easier to test, diagnose, and reuse.

For a few tables, add the tables directly on the **Configuration Package** page. For a larger implementation, use the **Configuration Worksheet** page to organize tables into areas and groups, and then assign them to packages. Worksheet grouping helps you organize the work; still review the processing order and dependencies in each package.

Before you export a package, check that the target environment has the required application version and extensions. The table IDs, primary keys, field IDs, and field data types must be compatible. Learn more about schema requirements in [Set up company configuration packages](set-up-standard-company-configuration-packages.md#database-schema).

Review the package-level settings as well as the table and field settings:

| Field or setting | Decision and implications |
|---|---|
| **Product Version** | Use this descriptive value to identify the intended application version. It doesn't replace checking the actual schema and installed extensions. |
| **Language ID** | Specifies the Windows language used for the configuration package. Review it when preparing a package for another language. |
| Package **Processing Order** | Record the intended package sequence, and apply prerequisite packages before dependent packages. Don't assume that setting the value schedules the loads. |
| **Exclude Configuration Tables** | Select this option when you don't want configuration questionnaires, templates, and worksheet tables added automatically during package export. Leave it cleared only when you intend to transfer those configuration artifacts too. |

## Select fields and plan validation

On the **Config. Package Fields** page, include the primary key fields and the fields that you normally enter when you create the record manually. Avoid including every available field without reviewing whether you need it.

Set the field processing order to match the normal entry sequence. Field validation can populate or change other fields. For example, validating a customer-related field can supply defaults that affect values processed later. Compare a representative imported record with one that you create manually to identify missing values or unexpected defaults.

| Field or setting | Decision and implications |
|---|---|
| **Include Field** | Include only the fields needed for the load, along with the primary key. Excluding unnecessary fields reduces the data you need to prepare and process. |
| **Validate Field** | Keep validation enabled unless you understand and have tested the consequences of bypassing it for that field. Validation can check values and populate dependent fields. Clearing the checkbox isn't just a performance change. |
| Field **Processing Order** | Process fields in the sequence required by their validation logic. Change this order in the package definition, not by moving Excel columns. |
| **Create Missing Codes** | Review this option with your implementation partner before enabling it. Creating a missing related code isn't a substitute for configuring a complete reference record. Prefer preparing and validating reference data explicitly. |

Don't assume that importing table fields reproduces every action on an application page. If the business process depends on page actions or other processing, verify the resulting application behavior in a sandbox.

## Prepare related tables before dependent records

Load prerequisite data, such as posting groups, payment terms, dimension values, and number series, before records that refer to it. For example, payment terms must exist before you apply customers that use those terms.

Use **Get Related Tables** as a starting point, not as a complete dependency check. It doesn't add tables for conditional or filtered relations. Add those tables manually when the data needs them. Learn more about these limitations in [Create a custom company configuration package](set-up-standard-company-configuration-packages.md#create-a-custom-company-configuration-package).

Review the following settings for each table:

| Field or setting | Decision and implications |
|---|---|
| Table **Processing Order** | Arrange prerequisite tables before dependent tables. If the tables are in separate packages, plan which package to apply first. |
| **Parent Table ID** | Review the parent relationship for dependent structures, such as document headers and lines. Test a complete header and its lines before loading a larger set. |
| **Data Template** | Review the defaults that the configuration template supplies. Test them with the values in the import so that you don't introduce unexpected defaults. |
| **Dimensions as Columns** | Use this option when you want dimensions in the exported workbook. Include the **Default Dimension** and **Dimension Value** tables in the package before selecting it. |
| **Delayed Insert** | Delays insertion until key and non-key fields have been validated. Review it when non-key validation errors could otherwise leave an incomplete record. It isn't a substitute for resolving errors. |
| **Skip Table Triggers** | Can bypass trigger processing associated with the table. Don't enable it as a general way to speed up an import. Have your implementation partner assess the required behavior and test the results. |
| **Delete Table Records Before Processing** | Deletes existing table records before processing package data. Leave it cleared for normal imports. |

> [!WARNING]
> **Delete Table Records Before Processing** can remove existing business data. Don't use it to delete selected records or fix an import error. Before any planned replacement, verify the affected table, the complete replacement data, and a tested recovery plan in a sandbox.

## Preserve the exported Excel structure

Start with a workbook exported from the package in the target environment. Don't reuse an unrelated spreadsheet as the import template.

- Keep the exported worksheet structure and mapped columns intact. Don't move, change, or delete columns.
- Prepare source data and formulas in a separate worksheet. Copy the final values into the mapped worksheet.
- Review date and decimal formats against the target environment's regional settings. Check identifiers with leading zeros.
- Remove unused data rows and check required values before importing.
- Review every row that you intend to import. Don't rely on a package filter as a substitute for reviewing the workbook and staged package records.

Learn more about workbook preparation in [Import business data into Business Central with Excel](/dynamics365/business-central/across-import-data-configuration-packages).

## Test import, validation, and apply separately

Importing an Excel workbook loads *package data*, which is staging data. It doesn't by itself write the records to the destination business tables. **Apply Package**, or **Apply Data** for selected tables, writes the package data to those tables.

Use this sequence for a trial load:

1. Prepare a sandbox with the application version, extensions, and prerequisite setup required by the target company.
1. Configure the package tables, fields, templates, validation, and processing order.
1. Export a workbook and populate a small, representative set of records, including related records and dimensions.
1. Import the workbook into package data.
1. Run **Validate Package**, or **Validate Relations** for the relevant tables, and inspect **No. of Package Errors**.
1. Correct all reported errors in the package data or source workbook, and validate again.
1. Apply the package in the sandbox.
1. Open the resulting records on their normal application pages and verify values, defaults, dimensions, and the business processes that use them.
1. Repeat the test with representative data volumes and record the processing time.
1. Retain the tested package definition, workbook, processing sequence, and results for the target-company load.

Successful validation doesn't replace checking the result after apply. If the apply operation reports errors, review the destination records before retrying; don't assume that no data changed.

Retest field selections and processing behavior after application or extension changes. Keep a copy of the tested package definition so that you can compare it with the updated package.

## Plan for performance

Record count alone doesn't predict processing time. The number of included fields, field validation, table triggers, extensions, and other work in the environment can all affect a load.

Start with a small representative batch, measure it, and increase the size only after you verify the results. Split larger loads by functional area or migration phase while preserving dependencies. Arrange the target load with the administrator so that other work doesn't compete with it.

Don't treat an import or apply warning threshold as a supported maximum or as evidence that smaller packages are safe. Use timings and application results from your own representative tests to plan the load. Don't disable validation or table triggers just to reduce processing time.

Configuration-package telemetry is available from version 17.2 onward. When Application Insights telemetry is enabled, an administrator can use export, import, and apply events to identify the slow stage. The apply completion event includes elapsed time, record count, field count, and error count. An event that says the operation completed successfully still requires checking the error count and the resulting records.

Learn more about diagnosing slow operations in [Troubleshoot configuration packages](configuration-packages-troubleshooting.md#diagnose-slow-import-or-apply). Learn more about event details in [Analyze configuration package telemetry](telemetry-configuration-package-trace.md).

## Related information

[Set up company configuration packages](set-up-standard-company-configuration-packages.md)  
[Apply company configuration packages](apply-company-configuration-packages.md)  
[Configuration package FAQ](configuration-packages-faq.md)  
[Troubleshoot configuration packages](configuration-packages-troubleshooting.md)  
[Configuration package tips from Business Central support](https://community.dynamics.com/blogs/post/?postid=7a2f7236-f5c5-41ee-a55b-672b68bd8d70)  
