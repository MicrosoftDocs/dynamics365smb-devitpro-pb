---
title: "Enabling Microsoft Dataverse Tables for Extension Development"
description: "Learn how to map Microsoft Dataverse tables and columns to AL proxy tables, set external field properties, and distinguish access from synchronization."
ms.date: 12/07/2026
ms.topic: concept-article
author: SusanneWindfeldPedersen
ai-usage: ai-assisted
---

# Integrating Microsoft Dataverse for extension development

Use AL proxy tables to access [!INCLUDE[cds_long_md](../includes/cds_long_md.md)] data from [!INCLUDE[d365fin_long_md](../includes/d365fin_long_md.md)] extensions. These tables support integration scenarios, such as synchronizing sales data.

The properties in this article map a proxy table and its fields to existing Dataverse tables and columns. They don't configure synchronization between Business Central business tables and Dataverse. For synchronization, configure the Dataverse connection and the required integration table and field mappings.

You can extend an AL proxy table to expose additional columns that already exist in Dataverse. An AL table extension doesn't change the Dataverse schema. You can also write data through a proxy table when the Dataverse connection, permissions, and field access allow the operation.

## Associated table and field properties

The following properties are used for integrating with [!INCLUDE[cds_long_md](../includes/cds_long_md.md)]:

|Properties | Applies to | Description |
|-----------|------------|-------------|
|[TableType property](properties/devenv-tabletype-property.md)|Tables|Specifies the table type. Set `TableType = CDS` for an AL proxy table that accesses Dataverse data.|
|[ExternalName property](properties/devenv-externalname-property.md)|Tables, fields|Specifies the logical name of the Dataverse table when set on a proxy table, or the logical name of the Dataverse column when set on a proxy field.|
|[ExternalAccess property](properties/devenv-externalaccess-property.md)|Fields in `CDS` and `CRM` tables|Controls whether an external field is included in insert and modify operations. Values are `Full`, `Insert`, `Modify`, and `Read`. The default is `Full`. This property doesn't grant Dataverse security permissions.|
|[ExternalType property](properties/devenv-externaltype-property.md)|Fields|Specifies the external data type of the Dataverse column. This string-valued property describes the external type, not the AL field data type.|
|[OptionMembers property](./properties/devenv-optionmembers-field-property.md)|Option fields|Defines the named members of an AL `Option` field.|
|[OptionOrdinalValues property](properties/devenv-optionordinalvalues-property.md)|Option fields in `CDS` and `CRM` tables|Maps each AL option member to its numeric value in Dataverse, in the same order as `OptionMembers`. Use this property when `ExternalType` is `Picklist`, `State`, or `Status`. Provide one numeric value for each option member.|

## Enable a proxy table for Dataverse

Set `TableType` to `CDS` on the AL proxy table and use `ExternalName` to identify the Dataverse table. For example, a proxy table can represent the Dataverse `account` table. Define the external field mappings and configure the Dataverse connection before accessing data.

Use the AL Table Proxy Generator to generate proxy tables from your Dataverse environment's metadata. The generator derives `ExternalAccess` from each column's create and update metadata. It emits `Insert`, `Modify`, or `Read` when appropriate and omits the property when the default `Full` applies. Learn more about generating proxy tables in [AL Table Proxy Generator](devenv-al-table-proxy-generator.md).

## Start with an AL table snippet

Type the shortcut `ttable` to create the basic layout for a table object when using the [!INCLUDE[d365al_ext_md](../includes/d365al_ext_md.md)] in Visual Studio Code. This general table snippet doesn't generate Dataverse metadata. Add the external properties yourself or use the AL Table Proxy Generator.

## Example of Dataverse field mappings

The following example illustrates the properties with a small subset of the Dataverse `account` table. The external table and columns must already exist in your environment. Use generated metadata for your target environment rather than treating this sample as a complete integration.

```al
table 50100 "Dataverse Account Example"
{
    Caption = 'Dataverse Account Example';
    TableType = CDS;
    ExternalName = 'account';
    DataClassification = CustomerContent;

    fields
    {
        field(1; AccountId; Guid)
        {
            Caption = 'Account';
            ExternalName = 'accountid';
            ExternalAccess = Insert;
            ExternalType = 'Uniqueidentifier';
        }
        field(2; AccountCategoryCode; Option)
        {
            Caption = 'Category';
            ExternalName = 'accountcategorycode';
            ExternalAccess = Full;
            ExternalType = 'Picklist';
            InitValue = " ";
            OptionCaption = ' ,Preferred Customer,Standard';
            OptionMembers = " ",PreferredCustomer,Standard;
            OptionOrdinalValues = -1, 1, 2;
        }
        field(19; Name; Text[160])
        {
            Caption = 'Account Name';
            ExternalName = 'name';
            ExternalAccess = Full;
            ExternalType = 'String';
        }
        field(49; ModifiedOn; DateTime)
        {
            Caption = 'Modified On';
            ExternalName = 'modifiedon';
            ExternalAccess = Read;
            ExternalType = 'DateTime';
        }
    }

    keys
    {
        key(PK; AccountId)
        {
            Clustered = true;
        }
    }
}
```

The `AccountId` GUID identifies the external record and forms the primary key. The `Name` field maps AL `Text[160]` to the external `String` type and allows writes. In contrast, the proxy doesn't write the `ModifiedOn` field because its `ExternalAccess` is `Read`.

The `AccountCategoryCode` option members map to external values `-1`, `1`, and `2`. The blank first member represents an unset choice, rather than a named category.

## Related information

[Table properties](properties/devenv-table-property-overview.md)  
[TableType property](properties/devenv-tabletype-property.md)  
[AL Table Proxy Generator](devenv-al-table-proxy-generator.md)  
