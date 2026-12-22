---
title: "Setting Table Relationships in Business Central"
description: "Define table relationships in Business Central with the TableRelation property. Learn about conditional relations, lookups, validation, and renaming."
ms.author: solsen
ms.date: 12/09/2026
ms.topic: concept-article
author: SusanneWindfeldPedersen
ms.reviewer: solsen
ai-usage: ai-assisted
---

# Setting relationships between tables

In Business Central, use table relationships to connect related records. Relational database design distinguishes among these types of relationships:

- One-to-many relationships

- Many-to-many relationships

- One-to-one relationships

These relationship types describe how records are associated. Implement a many-to-many relationship with a junction table that has a one-to-many relationship with each of the other tables. A one-to-one relationship can be useful when related data needs to be stored separately. If the data doesn't need to be separated, consider whether one table is sufficient.

## Uses of table relationships

If your database contains tables with related data, define a relationship between them. Relate tables by specifying one or more fields that contain the same value in related records. These matching fields often have the same name in each table. Use relationships to:

- Validate data entries

- Perform lookup functions in other tables

- Automatically update eligible related records when a referenced primary key value changes during a rename operation.

<!--
> [!NOTE]
>  For performance reasons, in pages that use the Field virtual table, the **RelationFieldNo** field is blank for fields with complex table relations. To parse all fields that have any table relationships in the **Field** virtual table is time consuming. Accordingly, data such as complex table relations is not available in windows such as the [!INCLUDE[rim](includes/rim_md.md)] configuration worksheet. For more information, see [Field Virtual Table](Field-Virtual-Table.md).  -->


## Table relationships and the TableRelation property

Define table relationships in [!INCLUDE[d365_dev_long_md](includes/d365_dev_long_md.md)] with the [TableRelation property](properties/devenv-tablerelation-property.md). You can define simple relations or use conditions and filters.

> [!NOTE]
> You can specify a field in the related table. If you omit the field name, the relation uses the first field of that table's primary key.

The following syntax summarizes table relations. Square brackets indicate optional elements, and braces indicate repetition. Conditions test fields on the record that contains the relation. Filters in `WHERE` apply to the related table.

```text
<TableRelation> ::=
    <TableName>[.<FieldName>] [WHERE(<TableFilters>)] |
    IF (<Conditions>) <TableName>[.<FieldName>]
        [WHERE(<TableFilters>)] [ELSE <TableRelation>]
<Conditions> ::= <Condition> {, <Condition>}
<Condition> ::=
    <SrcFieldName> = CONST(<FieldConst>) |
    <SrcFieldName> = FILTER(<Filter>)
<TableFilters> ::= <TableFilter> {, <TableFilter>}
<TableFilter> ::=
    <DstFieldName> = CONST(<FieldConst>) |
    <DstFieldName> = FILTER(<Filter>) |
    <DstFieldName> = FIELD(<SrcFieldName>)
```

The following example selects a customer or item relation based on the `Type` field. Add the enum and table as separate AL files in your extension.

```al
enum 50121 TypeEnum
{
    Extensible = false;

    value(0; Customer)
    {
        Caption = 'Customer';
    }
    value(1; Item)
    {
        Caption = 'Item';
    }
}
```

```al
using Microsoft.Inventory.Item;
using Microsoft.Sales.Customer;

table 50120 TableWithRelation
{
    fields
    {
        field(1; Id; Integer) { }
        field(2; Type; Enum TypeEnum) { }
        field(3; Relation; Code[20])
        {
            TableRelation =
                if (Type = const(Customer)) Customer."No."
                else if (Type = const(Item)) Item."No.";
        }
    }

    keys
    {
        key(PK; Id)
        {
            Clustered = true;
        }
    }
}
```


The following table describes each of the symbols.

|Symbol|Description|
|------------|-----------------|
|`TableName`|Specifies the related table.|
|`FieldName`|Specifies the field in the related table. If omitted, the first primary key field is used.|
|`Conditions`|Tests fields on the record that contains the relation.|
|`TableFilters`|A list of filters on the related table.|
|`TableFilter`|A constant expression, filter expression, or field-value mapping.|
|`DstFieldName`|Specifies a field in the related table.|
|`SrcFieldName`|Specifies a field on the record that contains the relation. In `FIELD(SrcFieldName)`, its value filters the destination field.|
|`FieldConst`|Specifies a constant value.|
|`Filter`|A filter expression, such as `10\|20..30`.|

## Examples of table relationships

For example, you have an `Orders` table that stores orders and a `Salesperson` table that stores the names of all salespeople in your company. In the `Orders` table, you can include a `Salesperson` field that identifies the salesperson. By setting up a relationship between these two tables, you can check whether the `Salesperson` field in the `Orders` table contains a valid code.

:::image type="content" source="../media/NAV_ADG_7_Diag_7.png" alt-text="Diagram showing how the Salesperson field on an Orders table relates to the Code field on a Salesperson table.":::

For example, the `Vendor` table has a `Currency Code` field whose `TableRelation` refers to the `Currency` table. This relation lets users look up valid currency codes.

When a record in the `Currency` table is renamed to change its primary key `Code` value, Business Central updates eligible related records, including the vendor's currency reference. This behavior applies to relations that participate in rename maintenance. It doesn't mean that ordinary field assignments, `Validate`, or `Modify` operations automatically update all related tables.

## Related information

[Overview of tables](devenv-tables-overview.md)  
<!-- [How to: Synchronize Table and SQL Server Relationships](How-to--Synchronize-Table-and-SQL-Server-Relationships.md)
[Maintaining Table Relationships on SQL Server](Maintaining-Table-Relationships-on-SQL-Server.md)   -->
