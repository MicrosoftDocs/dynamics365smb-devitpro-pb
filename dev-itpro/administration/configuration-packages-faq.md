---
title: Configuration Package FAQ for Business Central
description: Find answers about configuration package imports, validation, permissions, dependencies, Excel workbooks, and performance when you set up a new company.
author: brentholtorf
ms.topic: faq
ms.devlang: al
ms.date: 12/14/2026
ms.author: bholtorf
ms.reviewer: bholtorf
ai-usage: ai-assisted
---

# FAQ about configuration packages

This article answers common questions about using configuration packages to set up a new company in [!INCLUDE [prod_short](../includes/prod_short.md)]. Learn more about planning a load in [Best practices for configuration packages](configuration-packages-best-practices.md).

## What's the difference between importing and applying?

Importing an Excel workbook loads records into package staging data. Review this data through **Package Data** and resolve validation errors before you apply it.

**Apply Package** writes the package data to the business tables. **Apply Data** applies data for selected tables. Use **Database Data**, or open the normal application pages, to verify the result. Import success alone doesn't mean that the company contains the new business records.

## Should I use Excel or a .rapidstart file?

Use Excel when you need to prepare, transform, or review data with a customer. Start with a workbook exported from the target package and preserve its mapped columns.

Use a `.rapidstart` file to transfer a configuration package between compatible environments. Check the application version, installed extensions, table structure, primary keys, and field types before importing. A package file doesn't make incompatible schemas compatible.

## Can I use packages for an existing production company?

Configuration packages are intended for first-time company setup, not ongoing production maintenance. For production import and export, use a purpose-built approach such as an XMLport. For supported page-based edits, consider **Edit in Excel**. For recurring integration, use an API or a dedicated integration extension.

Learn more about choosing an approach in [Decide whether to use configuration packages](configuration-packages-best-practices.md#decide-whether-to-use-configuration-packages).

## How do I avoid unintended changes to existing data?

Review the primary keys and the destination data before applying a package. Don't assume that applying a package is an append-only operation that can't affect existing data. Test against a sandbox with representative destination records, and compare the results before any target-company load.

Deleting rows from an Excel workbook isn't a way to request deletion of selected business records. Don't use **Delete Table Records Before Processing** for this purpose: that option deletes existing table records before processing the package data.

## Can I import posted ledger entries?

No. Don't include posted customer, vendor, or item ledger-entry tables. Import opening balances through journal lines, review the lines, and post them by using the normal journal process.

Learn more about opening balances in [Apply company configuration packages](apply-company-configuration-packages.md#to-import-customer-data).

## Why doesn't Get Related Tables add every dependency?

The action doesn't add related tables when the relation is conditional or filtered. Review the codes used by your imported records, and add the required tables manually. Apply prerequisite data before dependent records.

Learn more about dependency planning in [Prepare related tables before dependent records](configuration-packages-best-practices.md#prepare-related-tables-before-dependent-records).

## Can dimensions appear as Excel columns?

Yes. Include the **Default Dimension** and **Dimension Value** tables in the package before selecting **Dimensions as Columns** on the configuration worksheet. Test the resulting dimension assignments after applying the package.

> [!NOTE]
> Use caution when you move dimensions. Dimension set entries and dimension set tree nodes can cause issues because they use auto-incrementing integers, which can easily break and become out of sync.

## Which permissions do I need?

The exporting user needs **Direct Read** effective permissions for every table being exported. The importing user needs **Direct Insert** and **Direct Modify** effective permissions for the tables being imported. Indirect permissions aren't sufficient. You can't include tables that don't support the required direct permissions.

Learn more about the requirements in [Permissions](set-up-standard-company-configuration-packages.md#permissions).

## What should I check after installing or upgrading an extension?

Review whether the expected tables and fields are available and selected in the package. Compare the package definition with your tested copy, check schema compatibility, and export a new workbook if the definition changes. Retest the import and apply sequence in a sandbox. Don't assume that an older workbook matches the updated field list.

## Can I move Excel columns or rely on package filters to protect the import?

Don't move, change, or delete mapped columns. Change field selection and processing order in the package, and then export a new workbook.

Review all workbook rows and imported package data before applying. Don't use a package filter as a substitute for checking which records you're about to apply.

## Is there a safe record count for every package?

A record count isn't a performance guarantee. Field count, validation, triggers, extensions, and environment activity affect processing time. Start with a small representative load and measure it before increasing the batch size. Don't interpret a performance warning threshold as a supported maximum or a guarantee for smaller loads.

Learn more about measuring a load in [Plan for performance](configuration-packages-best-practices.md#plan-for-performance).

## Can I use Excel for every BLOB field?

Don't assume that all BLOB content can be handled in the same way. Before including a BLOB field, verify support for the specific field, application version, and import method with your implementation partner. For supported multiline-text BLOB fields, also check the encoding required by the app. A successful text-field test doesn't establish support for pictures or other binary content.

For item pictures, use the dedicated import capability. Learn more about that task in [Import multiple item pictures](/dynamics365/business-central/inventory-how-import-item-pictures).

## Where are the predefined setup and evaluation packages?

Starting with version 25.3, the **Create New Company** assisted setup guide uses the **Contoso Coffee demo data** app for setup and evaluation data instead of the earlier predefined configuration packages. You can still create your own configuration packages.

Learn more about the change in [Configuration packages for setup and evaluation data](../whatsnew/whatsnew-update-25-3.md#configuration-packages-for-setup-and-evaluation-data).

## Related information

[Best practices for configuration packages](configuration-packages-best-practices.md)  
[Troubleshoot configuration packages](configuration-packages-troubleshooting.md)  
[Set up company configuration packages](set-up-standard-company-configuration-packages.md)  
[Apply company configuration packages](apply-company-configuration-packages.md)  
