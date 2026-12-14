---
title: Troubleshoot Business Central Configuration Packages
description: Diagnose configuration package errors by stage, fix workbook and validation issues, and use telemetry to investigate slow imports and apply operations.
author: jswymer
ms.topic: troubleshooting
ms.devlang: al
ms.date: 12/14/2026
ms.author: jswymer
ms.reviewer: jswymer
ai-usage: ai-assisted
---

# Troubleshoot configuration packages

Identify whether a configuration package problem occurs during definition, export, workbook editing, import, validation, or apply. This approach helps you correct the cause without bypassing the checks that protect business data in [!INCLUDE [prod_short](../includes/prod_short.md)].

Use a sandbox to reproduce the issue with a small, representative set of records. Configuration packages are intended for initial company setup, not for repairing data in an established production company.

## Check the package definition and export

| Symptom | Checks and corrective action |
|---|---|
| A related table is missing | **Get Related Tables** doesn't include conditional or filtered relations. Add required tables manually, and plan to apply prerequisite codes before dependent records. |
| A table or field is missing in the target environment | Compare application versions, installed extensions, table IDs, primary keys, field IDs, and data types. Align the required schema and review the package fields before exporting a new workbook. |
| Export or import fails with a permission error | Check effective permissions for each table. Export requires **Direct Read**; import requires **Direct Insert** and **Direct Modify**. Indirect permissions aren't sufficient. Don't try to bypass a table's direct-permission restrictions. |
| A `.rapidstart` export or import reports conflicting names | Check names that differ only by special characters. The XML processor removes unsupported characters, which can produce duplicate names. Have the extension owner review the affected table or field names. |

Learn more about these requirements in [Before you create a configuration package](set-up-standard-company-configuration-packages.md#before-you-create-a-configuration-package).

## Check the workbook and import

| Symptom | Checks and corrective action |
|---|---|
| The workbook is rejected before data is loaded | Check whether columns were moved, changed, or deleted. Export a fresh workbook from the target package and copy only the required data values into its mapped worksheets. |
| Import fails after data was copied from another workbook | In a fresh exported workbook, use **Paste Values** to avoid carrying over formulas or source formatting. Check field lengths and explicitly review date and decimal cell formats before retrying. |
| Dates, decimals, or identifiers are incorrect | Compare the source values, Excel cell types, and regional settings. Check identifiers with leading zeros. Correct the values and verify a small sample before importing the full workbook. |
| Import finishes, but no business records appear | Open **Package Data** to inspect staged records. Import isn't apply. Validate the package and resolve errors before using **Apply Package** or **Apply Data**. |
| Expected fields disappear after a package change | Compare the selected fields with the tested package definition. Export a workbook that matches the revised definition rather than adding columns to the old workbook. |

Keep transformation formulas and source data in a separate worksheet. Learn more about workbook preparation in [Import business data into Business Central with Excel](/dynamics365/business-central/across-import-data-configuration-packages).

## Resolve validation and apply errors

On the **Configuration Package** page, check the **No. of Package Errors** field. Open the error count to review affected records, and use **Show Error** for the details. Correct the source workbook or the staged package records, and validate again before applying.

| Symptom | Checks and corrective action |
|---|---|
| A value can't be found in a related table | Check that the code is correct and that the related record exists. Add any missing prerequisite table and apply its records first. Don't turn off validation to conceal a missing relation. |
| An option value is invalid | Review the error's list of valid options. Correct the source value or the field mapping, and validate again. |
| A value is overwritten or an unexpected default appears | Review the field processing order and any configuration template. Compare with a record entered manually on the normal page. Earlier field validation can change later values. |
| Document headers or lines fail | Check **Parent Table ID**, table processing order, and all key fields. Reproduce with one complete document and its lines before scaling up. |
| Incomplete records appear after non-key field errors | Review **Delayed Insert**, resolve the validation errors, and check destination records before retrying. Don't use trigger or validation bypasses as the fix. |
| Apply reports errors even though import succeeded | Import loads staging data; applying it can encounter additional business-data checks. Review the errors and the records already present in the destination before correcting and retrying. |
| Removing an Excel row doesn't remove a business record | Omission from the workbook isn't a request to delete that record. Use an appropriate application correction process. Don't enable **Delete Table Records Before Processing** to delete selected records. |

> [!WARNING]
> **Delete Table Records Before Processing** deletes existing table records before processing package data. It isn't a troubleshooting step. Don't select it to clear validation errors or remove a few unwanted rows.

After applying, verify the resulting records on their normal pages, including dimensions, defaults, and dependent records. Successful completion of an operation doesn't replace this review.

## Diagnose slow import or apply

Large packages can affect performance and prevent other users from using [!INCLUDE [prod_short](../includes/prod_short.md)]. Don't repeatedly start the same operation while investigating a slow run.

First determine whether the delay is in uploading and importing the workbook or in applying staged records. Reduce the test to a small representative batch, remove unnecessary fields, and check table dependencies. Compare timings with the same validation settings. Don't disable **Validate Field** or enable **Skip Table Triggers** just to make the run faster.

If performance remains unsuitable for the intended volume, review the import approach with your implementation partner. For established production companies, use a purpose-built import such as an XMLport instead of a configuration package.

### Use configuration-package telemetry

**APPLIES TO:** [!INCLUDE [prod_short](../includes/prod_short.md)] version 17.2 and later

When you send telemetry to Application Insights, an administrator can use these events to locate the slow stage:

| Stage | Start event | Completion event | Useful completion dimensions |
|---|---|---|---|
| Export | `AL0000E3F` | `AL0000E3G` | `alExecutionTimeInMs` |
| Import | `AL0000E3H` | `AL0000E3I` | `alExecutionTimeInMs`, `alFileSizeInBytes` |
| Apply | `AL0000E3N` | `AL0000E3O` | `alExecutionTimeInMs`, `alRecordCount`, `alFieldCount`, `alErrorCount` |

Use `alExecutionId` to correlate the start and completion of an operation. Check `alErrorCount` on the apply completion event even if the event message says that the package applied successfully. If you see a start without a completion, investigate the session and error telemetry; don't assume that no data changed.

Learn more about event dimensions in [Analyze configuration package telemetry](telemetry-configuration-package-trace.md). Learn more about enabling collection in [Enable sending telemetry to Application Insights](telemetry-enable-application-insights.md).

## Collect information for further investigation

If a small sandbox reproduction still fails, provide your administrator or implementation partner with the following information:

- The application version and relevant extension versions.
- The failing stage, exact error text, table IDs, field IDs, and processing order.
- The included field count, approximate record count, file size, and measured duration.
- The validation, template, trigger, and delete settings.
- The operation time and time zone, plus the telemetry event IDs and `alExecutionId`, when available.

Share only the minimum sample needed to reproduce the issue. Remove customer data, credentials, and other sensitive values from workbooks, screenshots, and diagnostic samples.

## Related information

[Best practices for configuration packages](configuration-packages-best-practices.md)  
[Configuration package FAQ](configuration-packages-faq.md)  
[Set up company configuration packages](set-up-standard-company-configuration-packages.md)  
[Apply company configuration packages](apply-company-configuration-packages.md)  
[Analyze configuration package telemetry](telemetry-configuration-package-trace.md)  
