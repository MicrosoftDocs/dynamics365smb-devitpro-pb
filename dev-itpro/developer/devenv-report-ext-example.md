---
title: "Report Extension Example in Business Central"
description: "Extend a Business Central report with columns from a table extension and a related table. Use this AL example to understand dataset and layout changes."
author: SusanneWindfeldPedersen
ms.date: 04/01/2021
ms.topic: how-to
ms.author: solsen
ms.reviewer: solsen
ai-usage: ai-assisted
---

# Report extension example

This example shows how to extend a table and a report by using extension objects. The code snippets don't provide a complete scenario that you can deploy. They illustrate how to extend existing functionality by using a [table extension object](devenv-table-ext-object.md) and a [report extension object](devenv-report-ext-object.md). The example assumes a `Restaurant` table with `ID` and `Name` fields. The table definition and the report layout files aren't included.

## The base table - BaseFoodTable

The report extension is based on the following table, which holds information about food. The `Color` field uses the `FoodColor` enum defined in the next section.

```al
table 50100 BaseFoodTable
{
    DataClassification = ToBeClassified;
    DataPerCompany = false;

    fields
    {
        field(1; Name; Text[256]) { }
        field(2; Color; Enum FoodColor) { }
        field(3; Flavour; Text[256]) { }
        field(4; "Vegan Friendly"; Boolean) { }
        field(5; "Vegetarian Friendly"; Boolean) { }
        field(7; Price; Decimal)
        {
            DecimalPlaces = 2;
        }

        field(8; Restaurant; Integer) { }
    }

    keys
    {
        key(PK; Name)
        {
            Clustered = true;
        }
    }
}
```

### Define the FoodColor enum

The `FoodColor` enum defines the colors that you can select for an item in `BaseFoodTable`.

```al
enum 50100 FoodColor
{
    Extensible = true;

    value(0; White) { }
    value(1; Red) { }
    value(2; Black) { }
    value(3; Brown) { }
    value(4; Orange) { }
    value(5; Green) { }
    value(6; Blue) { }
}
```

## The base report - FoodReport

The following `FoodReport` object uses `BaseFoodTable` as its data source. A `DataItemLink` links each food record to restaurant information in a second table. The report uses an RDL layout. Learn more about defining the layout in [Creating an RDL layout report](devenv-howto-rdl-report-layout.md).

```al
report 50100 FoodReport
{
    UsageCategory = Administration;
    ApplicationArea = All;
    DefaultLayout = RDLC;
    RDLCLayout = 'FoodReport.rdl';
    AllowScheduling = true;

    dataset
    {
        dataitem(FoodTable; BaseFoodTable)
        {
            column(Name; Name) { }
            column(Color; Color) { }
            column(Flavour; Flavour) { }
            column(Vegan_Friendly; "Vegan Friendly") { }
            column(Vegetarian_Friendly; "Vegetarian Friendly") { }
            column(Price; Price) { }
            dataitem(Restaurant; Restaurant)
            {
                DataItemLink = ID = field(Restaurant);
                column(RestaurantName; Name) { }
            }

        }
    }
}
```

## The table extension - GMOFood

The following table extension, `GMOFood`, adds fields to `BaseFoodTable` to store more details about food. It includes a `ProducerID` integer field. The report extension uses this field to link the `Producer` data item to the `FoodTable` data item. The field isn't a key or a declared table relation.

```al
tableextension 50200 GMOFood extends BaseFoodTable
{
    fields
    {
        field(100; "GMO Free"; Boolean) { }
        field(101; Organic; Boolean) { }

        field(103; Calories; Decimal)
        {
            DecimalPlaces = 3;
        }
        field(102; ProducerID; Integer) { }
    }
}


table 50202 Producer
{
    DataPerCompany = false;
    fields
    {
        field(1; ID; Integer) { }
        field(2; Name; Text[256]) { }
    }
}
```

## The report extension - FoodExtension

The `FoodExtension` report extension adds the fields from `GMOFood` to the report dataset. It adds three columns to the existing `FoodTable` data item and a new `Producer` data item with a `ProducerName` column. Learn more about extending reports in [Report extension object](devenv-report-ext-object.md).

```al
reportextension 50200 FoodExtension extends FoodReport
{
    RDLCLayout = 'ExtendedFoodReport.rdl';

    dataset
    {
        add(FoodTable)
        {
            column(GMO_Free; "GMO Free") { }
            column(Organic; Organic) { }
            column(Calories; Calories) { }
        }

        addfirst(Restaurant)
        {
            dataitem(Producer; Producer)
            {
                DataItemLink = ID = field(ProducerID);
                DataItemLinkReference = FoodTable;
                column(ProducerName; Name) { }
            }
        }
    }
}
```

This example shows how a report extension can include fields added by a table extension and data from another table.

The `addfirst(Restaurant)` block adds `Producer` as the first child data item under the existing `Restaurant` data item. It doesn't add another `Restaurant` data item. The `DataItemLinkReference = FoodTable` setting makes the link use `ProducerID` from `FoodTable`, even though `Producer` is nested under `Restaurant`.

Learn more about using a `modify` block and a trigger on a data item in the [report extension example with a trigger](devenv-report-ext-object.md#report-extension-example).

## Related information

[Reports overview](devenv-reports.md)  
[Report object](devenv-report-object.md)  
[Report extension object](devenv-report-ext-object.md)  
[Using request pages with reports](devenv-request-pages-for-reports.md)  

Report extension triggers  
[OnPostReport (report extension) trigger](triggers-auto/reportextension/devenv-onpostreport-reportextension-trigger.md)  
[OnPreReport (report extension) trigger](triggers-auto/reportextension/devenv-onprereport-reportextension-trigger.md)  
[OnAfterAfterGetRecord (report extension dataset modify) trigger](triggers-auto/reportextensiondatasetmodify/devenv-onafteraftergetrecord-reportextensiondatasetmodify-trigger.md)  
[OnAfterPostDataItem (report extension dataset modify) trigger](triggers-auto/reportextensiondatasetmodify/devenv-onafterpostdataitem-reportextensiondatasetmodify-trigger.md)  
[OnAfterPreDataItem (report extension dataset modify) trigger](triggers-auto/reportextensiondatasetmodify/devenv-onafterpredataitem-reportextensiondatasetmodify-trigger.md)  
[OnBeforeAfterGetRecord (report extension dataset modify) trigger](triggers-auto/reportextensiondatasetmodify/devenv-onbeforeaftergetrecord-reportextensiondatasetmodify-trigger.md)  
[OnBeforePostDataItem (report extension dataset modify) trigger](triggers-auto/reportextensiondatasetmodify/devenv-onbeforepostdataitem-reportextensiondatasetmodify-trigger.md)  
[OnBeforePreDataItem (report extension dataset modify) trigger](triggers-auto/reportextensiondatasetmodify/devenv-onbeforepredataitem-reportextensiondatasetmodify-trigger.md)  
