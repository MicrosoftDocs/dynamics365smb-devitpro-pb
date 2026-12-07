---
title: "Extending Price Calculations in Business Central"
description: "Extend Business Central price calculations with AL interfaces and events. Explore setup, bundled prices, fixed assets, location sources, and source priorities."
ms.date: 12/04/2026
ms.topic: concept-article
author: bholtorf
ai-usage: ai-assisted
---

# Extending price calculations

Use AL interfaces and events to extend price calculations in [!INCLUDE[d365fin_long_md](includes/d365fin_long_md.md)]. The application calculates applicable prices and line discounts on sales and purchase documents and on project and item journal lines. When selecting the lowest price, the application considers the applicable discounted amount, not just the undiscounted unit price. Learn more about the standard calculation in [Best price calculation](/dynamics365/business-central/sales-how-record-sales-price-discount-payment-agreements#best-price-calculation).

This article explains the extensible framework introduced in 2020 release wave 1 and compares it with the legacy calculation. The original diagrams use **Business Central (Version 15.0)** for the legacy-compatible implementation and **Business Central (Version 16.0)** for the extensible implementation. These implementation names don't identify the version of the environment that you're running.

> [!NOTE]
> The diagrams and screenshots retain the original examples. They illustrate the architecture and sample configuration, not the current appearance or default setup of every environment. The extension scenarios are separate examples, not a single production-ready app. Add the required namespace imports and dependencies for your target version, and test each scenario with your business rules.

## Price calculation setup

Price calculations are based on the `Price Calculation Setup` table, where you can choose an existing implementation, as shown in the following image.

:::image type="content" source="../media/best-pricing-diagram1-setup.png" alt-text="Diagram showing a price calculation implementation.":::

The `Price Calculation Setup` table has the `Code` field as its primary key. Its generated value combines the method, price type, product type, and implementation. For example, the code is `[1-1-0]-7003` when the setup line has these values:

- **Method** contains **Lowest Price**
- **Type** contains **Sale**
- **Product Type** contains **All**
- **Implementation** contains **Business Central (Version 15.0)**

You can have multiple setups with the same combination of method, type, and product type if they use different implementations. The **Default** field identifies the default implementation for a combination. The following table illustrates a configuration with the V15-compatible implementation selected as default. It doesn't represent a universal product default.

|Method  |Type  |Product Type  |Implementation  |Default  |
|---------|---------|---------|---------|---------|
|Lowest Price|Sale|All|Business Central (Version 15.0)|X|
|Lowest Price|Sale|All|Business Central (Version 16.0)| |

In this illustrated configuration, sales lines use **Business Central (Version 15.0)** unless a matching detailed setup selects another implementation. The extensibility examples later in this article require **Business Central (Version 16.0)** for the relevant calculation unless stated otherwise.

The lookup for price calculation setup matches the document line's method, price type, and product type. It can select a detailed exception for the source group and product. Source groups include Customer, Vendor, and Project. If no detailed exception matches, the lookup uses a product-specific default, then the default for all product types.

For example, a sales order line for customer 20000 contains item 1000. The default implementation for the sale of any asset is **Business Central (Version 15.0)**, but **Business Central (Version 16.0)** has a matching detailed setup for item 1000. The detailed setup selects **Business Central (Version 16.0)** to calculate the price.

You can enter detailed setup records for non-default setup lines. The following image shows the relation between a setup line and a detailed setup.

:::image type="content" source="../media/best-pricing-diagram2-detailed-setup.png" alt-text="Diagram linking price calculation setup records to detailed source and product exceptions.":::

Codeunits that subscribe to the `OnFindSupportedSetup` event in `Price Calculation Mgt.` register supported setup records. The two calculation implementations register records for sales and purchases.

The physical primary key remains `Code`. Subscribe to `OnAfterDefineCode` to incorporate additional identifying values into the generated code and grouping logic. This event doesn't add fields to the table's key definition.

Register each implementation by subscribing to `OnFindSupportedSetup` in `Price Calculation Mgt.` and adding its supported setup records. Setup refresh uses these registrations to maintain the available options.

### Price type values

The `Type` field uses the extensible `Price Type` enum:

* Any (0)
* Sale (1)
* Purchase (2)

The type contributes to the generated setup code. Sales and service price calculations use `Sale`, and purchase calculations use `Purchase`. Project journal lines calculate sales prices and purchase costs separately; item journal lines select the type according to the entry type. `Any` is the enum's zero/default value and represents an unspecified or general price type. It doesn't automatically calculate both price and cost.

### Product type values

The **Product Type** field uses the extensible `Price Asset Type` enum:

* All (0)
* Item (10)
* Item Discount Group (20)
* Resource (30)
* Resource Group (40)
* Service Cost (50)
* G/L Account (60)

The product type contributes to the generated setup code. A default setup for **All** can serve product types without a more specific default. To use different implementations by product type, add a setup line for the required type. For example, the following table shows a Resource Pricing implementation for resources.

|Method  |Type  |Product Type  |Implementation  |Default  |
|---------|---------|---------|---------|---------|
|Lowest Price |Sale |All|Business Central (Version 15.0)|X|
|Lowest Price |Sale |Resource|Resource Pricing |X|

Set the Resource Pricing record as the default for the **Lowest Price**, **Sale**, and **Resource** combination, as shown in the table. In this example, sales lines for resources use Resource Pricing. Other products use the illustrated **Business Central (Version 15.0)** default.

### Price calculation methods

The **Method** field uses the extensible `Price Calculation Method` enum:

* Blank/unspecified (0; AL member `" "`)
* Lowest Price (1)

The method contributes to the generated setup code. A sales document line inherits the method from the sales header, which gets it from the following sources in order of precedence:

* Customer
* Customer price group
* Sales & Receivables Setup table

The **Sales & Receivables Setup** page defines the default method, **Lowest Price**, for sales prices. To use a different method, specify it on a customer price group or customer. You can't edit the method on sales document headers or lines.

:::image type="content" source="../media/best-pricing-method-sales-setup.png" alt-text="Diagram showing sales price method inheritance from setup, customer price group, and customer.":::

The **Purchases & Payables Setup** page defines the default method for purchase prices. You can override it for a vendor. You can't edit the method on purchase document headers or lines.

:::image type="content" source="../media/best-pricing-method-purchase-setup.png" alt-text="Diagram showing purchase price method inheritance from setup and vendor to document lines.":::

## Compare pricing data structures
The Business Central (Version 15.0) calculation uses the following tables that store information about prices, costs, and discounts:

* table 7002 "Sales Price"
* table 7004 "Sales Line Discount"
* table 7012 "Purchase Price"
* table 7014 "Purchase Line Discount"
* table 201 "Resource Price"
* table 1014 "Job G/L Account Price"
* table 1013 "Job Item Price"
* table 1012 "Job Resource Price"

The Business Central (Version 16.0) calculation uses the following table:

<!--* table 7000 "Price List" -->
* table 7001 "Price List Line"

Codeunit `CopyFromToPriceListLine` converts records from the legacy pricing tables into table 7001 `Price List Line` records.

If you extended the legacy tables, also extend `Price List Line` and subscribe to the converter's events to transfer your fields. The following example extends `Sales Price` with a `Document No.` field.

```al
tableextension 50010 "Document No in Sales Price" extends "Sales Price"
{
    fields
    {
        field(50000; "Document No."; Code[20])
        { }
    }
}
```
Now we'll extend the Price List Line table with the same field.

```al
tableextension 50011 "Doc. No in Price List Line" extends "Price List Line"
{
    fields
    {
        field(50000; "Document No."; Code[20])
        { }
    }
}
```
Subscribe to `OnCopyFromSalesPrice` to copy the field from `Sales Price` to `Price List Line`.

```al
codeunit 50012 "Copy DocumentNo to Price List"
{
    [EventSubscriber(ObjectType::Codeunit, Codeunit::CopyFromToPriceListLine, 'OnCopyFromSalesPrice', '', false, false)]
    procedure CopyFromSalesPriceHandler(var SalesPrice: Record "Sales Price"; var PriceListLine: Record "Price List Line")
    begin
        PriceListLine."Document No." := SalesPrice."Document No.";
    end;
}
```
The Price Calculation Method field is added to all tables that need calculated prices and discounts:

* table 37 "Sales Line"
* table 5902 "Service Line"
* table 39 "Purchase Line"
* table 246 "Requisition Line"
* table 83 "Item Journal Line"
* table 753 "Standard Item Journal Line"
* table 210 "Job Journal Line"
* table 1003 "Job Planning Line"

The following image shows the schema of how the methods called in the Sales Line table get the price and discount amounts from either the Sales Price or Price List Line tables.

:::image type="content" source="../media/best-pricing-diagram3-data-sources.png" alt-text="Diagram showing a price calculation for a sales line.":::

## Interfaces for price calculation

AL interfaces define capabilities while allowing different implementations. Learn more about interface objects in [Interfaces in AL](devenv-interfaces-in-al.md).

Price calculation uses the following AL interface objects:

* Price Calculation
* Line With Price
* Price Source Group
* Price Source
* Price Asset

### Price calculation interface

The `Price Calculation` interface defines methods that calculate amounts and discount percentages on journal and document lines.

The V15-compatible implementation delegates to the legacy `Sales Price Calc. Mgt.` and `Purch. Price Calc. Mgt.` codeunits. The V16 implementation uses the extensible calculation framework for price lists.

`GetHandler` initializes the implementation selected by the setup's `Implementation` enum value. If setup lookup fails, its return value is `false`. Don't assume that a failed lookup selects `Price Calculation - Undefined`; the fallback depends on the handler enum mapping for the target release. The `Price Calculation - Undefined` codeunit raises an error identifying the missing setup combination when invoked.

:::image type="content" source="../media/best-pricing-diagram4-price-calculation.png" alt-text="Diagram of the historical price calculation handler enum and its implementation codeunits.":::

To add an implementation, create a codeunit that implements all methods of `Price Calculation`, or use an existing implementation as a starting point. Extend `Price Calculation Handler` to map an enum value to your codeunit. The following mapping example assumes that you've created codeunit 50000 `Price Calc. - Special Price`. Its enum value uses the codeunit ID expected by setup validation; the implementation codeunit itself isn't included in this example.

```al
enumextension 50007 "SpecialPriceHandler" extends "Price Calculation Handler"
{
    value(50000; "Special Price")
    {
        Implementation = "Price Calculation" = "Price Calc. - Special Price";
    }
}
```
Afterwards you can insert a record in the Price Calculation Setup table and set the new implementation as the default.

The following simplified excerpt from codeunit 7001 `Price Calculation Mgt.` shows initialization of the `Price Calculation` interface with a `Line With Price` instance and the selected setup:

```al
procedure GetHandler(
    LineWithPrice: Interface "Line With Price";
    var PriceCalculation: Interface "Price Calculation") Result: Boolean;
    var
        PriceCalculationSetup: Record "Price Calculation Setup";
    begin
        Result := FindSetup(LineWithPrice, PriceCalculationSetup);
        PriceCalculation := PriceCalculationSetup.Implementation;
        PriceCalculation.Init(LineWithPrice, PriceCalculationSetup);
    end;

```
After the price calculation implementation is defined, the document line typically calls the methods in the interface that calculate the price and discount. The following code is used in the Sales Line table:

```al
    var
        Line: Variant;
    begin
        PriceCalculation.ApplyDiscount();
        PriceCalculation.ApplyPrice(CalledByFieldNo);
        PriceCalculation.GetLine(Line);
        Rec := Line;
    end;
```

### Line with price interface

The `Line With Price` interface defines methods for lines that require the calculation of a price, cost, and line discount. The following image shows the codeunits that implement this interface.

:::image type="content" source="../media/best-pricing-diagram5-line-with-price.png" alt-text="Diagram showing an implementation of the Line With Price interface.":::

The following example shows a typical use of the codeunits in the Sales Line table.

```al
     var
        PriceCalculationMgt: codeunit "Price Calculation Mgt.";
        PriceCalculation: Interface "Price Calculation";
        SalesLinePrice: Codeunit "Sales Line - Price";
        PriceType: Enum "Price Type";
    begin
        SalesLinePrice.SetLine(PriceType::Sale, SalesHeader, Rec);
        PriceCalculationMgt.GetHandler(SalesLinePrice, PriceCalculation);
    end;
```
The `SalesLinePrice` instance is initialized in the context of the sales line by `SetLine`. It's then passed to `GetHandler` to initialize `PriceCalculation`. Each calculation implementation retains a `Line With Price` instance with the document or journal line data. Declare the interface variable as follows.

```al
    var
        CurrLineWithPrice: Interface "Line With Price";
```
### Price source group interface

The `Price Source Group` interface defines methods for a generic price source group. The `Price Source Group` enum defines these supported groups:

* All (0)
* Customer (11)
* Vendor (21)
* Job (31), displayed as **Project** in the current UI

This enum is a subset of `Price Source Type`. Both enums implement `Price Source Group`. The interface links `Price Source Type` with `Sales Price Source Type`, `Purchase Price Source Type`, and `Job Price Source Type`. The AL names retain `Job` even where the UI uses **Project**.

:::image type="content" source="../media/best-pricing-price-sources-group.png" alt-text="Diagram linking price source groups to the customer, vendor, and job implementations.":::

### Price source interface

The `Price Source` interface defines methods for price sources, such as vendors and customers. The `Price Source Type` enum defines the supported sources. The temporary `Price Source` table uses the interface to resolve and validate source identifiers and perform lookups. Its primary key is `Entry No.`.

:::image type="content" source="../media/best-pricing-diagram6-price-source-type.png" alt-text="Diagram showing methods for a generic price source.":::

#### Customer source lookup example

The `Price Source Type` enum implements `Price Source` and maps `Customer` to `Price Source - Customer`. The following three historical source excerpts omit other members and aren't standalone extension objects.

```al
enum 7003 "Price Source Type" implements "Price Source", "Price Source Group"
{
    value(11; Customer)
    {
        Implementation = "Price Source" = "Price Source - Customer",
                   "Price Source Group" = "Price Source Group - Customer";
    }
}
```
The `Price Source` table has a public `LookupNo` method that opens a lookup based on `Source Type`. It gets the interface implementation from the enum value, then calls `IsLookupOK`.

```al
table 7005 "Price Source"
{
    var
        PriceSourceInterface: Interface "Price Source";

    procedure LookupNo() Result: Boolean
    begin
        PriceSourceInterface := "Source Type";
        Result := PriceSourceInterface.IsLookupOK(Rec);
    end;
}
```

For the `Customer` source type, the interface calls `IsLookupOK` in `Price Source - Customer`. The historical excerpt opens **Customer List**; the current implementation opens the customer lookup page.

```al
codeunit 7032 "Price Source - Customer" implements "Price Source"
{
    var
        Customer: Record Customer;
    procedure IsLookupOK(var PriceSource: Record "Price Source"): Boolean
    begin
        if Customer.Get(PriceSource."Source No.") then;
        if Page.RunModal(Page::"Customer List", Customer) = ACTION::LookupOK then begin
            PriceSource.Validate("Source No.", Customer."No.");
            exit(true);
        end;
    end;
}
```
## Examples of extended price calculations

The following examples add sources, product types, combinations, and source priorities. Select the **Business Central (Version 16.0)** implementation for the relevant calculation, and ensure the price list lines used in your tests have **Active** status.

### Example: Change an item price when combined with another item
Let's say we want to make the price of one item depend on whether it's sold individually or bundled with one or more other items. We'll use software licenses in this example.

> [!NOTE]
> The prices, names, and combinations in this example are completely fictional and intended only to support the scenario described here. They do not reflect anything in the real-world.

We have the following licenses in our price list. If you buy 70061 or 70062 alone their prices do not change. However, let's say that we want to offer discounts when one license is purchased along with another. For example, we want to sell 70064 at a reduced monthly rate when it's purchased in combination with 70061 or 70062. Our list would then look like this.

|Asset Number  |Name  |Monthly Base Price Per User|Bundle Price|
|---------|---------|---------|---------|
|70061|BC Premium|$100|N/A|
|70062|BC Essentials|$75|N/A|
|70063|BC Team Member|$8|N/A|
|70064|Sales Professional|$65|$15 and $16 when bundled with 70061 or 70062.|
|70065|Customer Service Pro|$50|$20 and $21 when bundled with 70061 or 70062.|

The following original image shows sales lines extended with the **Attach To Line No.** field.

:::image type="content" source="../media/best-pricing-sales-lines.png" alt-text="Sales lines with an attachment field and the original, reversed example bundle prices.":::

> [!NOTE]
> The original image reverses the bundle prices for items 70064 and 70065. Use the table above as the scenario definition: 70064 has bundle prices of $15 and $16, and 70065 has bundle prices of $20 and $21. These are fictional example values, not current license prices.

Let's look at some sample extensions that will implement this logic for us.

The first table extension adds a new field named Attach to Line No. to the Sales Line table and recalculates pricing when we make a change. This field will let us create the combinations that determine our discounts. It also copies the GetPriceCalculationHandler() function from the Sales Line table.

```al
tableextension 50001 "Attach Price" extends "Sales Line"
{
    fields
    {
        field(50001; "Attach To Line No."; Integer)
        {
            trigger OnValidate()
            var
                PriceCalculation: Interface "Price Calculation";
            begin
                GetPriceCalculationHandler(PriceCalculation);
                ApplyPrice(FieldNo("Attach To Line No."), PriceCalculation);
                Rec.Validate("Unit Price");
            end;
        }
    }

    local procedure GetPriceCalculationHandler(var PriceCalculation: Interface "Price Calculation")
    var
        SalesHeader: Record "Sales Header";
        PriceCalculationMgt: codeunit "Price Calculation Mgt.";
        SalesLinePrice: Codeunit "Sales Line - Price";
        PriceType: Enum "Price Type";
    begin
        SalesHeader.Get("Document Type", "Document No.");
        SalesLinePrice.SetLine(PriceType::Sale, SalesHeader, Rec);
        PriceCalculationMgt.GetHandler(SalesLinePrice, PriceCalculation);
    end;
}
```

The following page extension adds the **Attach To Line No.** field to the sales order subform.

```al
pageextension 50001 "Attach Price" extends "Sales Order Subform"
{
    layout
    {
        addAfter(Quantity)
        {
            field("Attach To Line No."; Rec."Attach To Line No.")
            {
                ApplicationArea = All;
                Caption = 'Attach To Line No.';
                ToolTip = 'Specifies the sales line whose item determines the bundle price.';
            }
        }
    }
}
```
The following table extension adds the Attach to Item No. field to the "Price List line" table.
```al
tableextension 50002 "Attach To Price - Line" extends "Price List Line"
{
    fields
    {
        field(50001; "Attach To Item No."; Code[20])
        {
        }
    }
}
```
The following table extension adds the Attach to Item No. field to the "Price Calculation Buffer" table.

```al
tableextension 50003 "Attach To Price - Buffer" extends "Price Calculation Buffer"
{
    fields
    {
        field(50001; "Attach To Item No."; Code[20])
        {
        }
    }
}

```
The calculation links these fields through two integration events and a local helper:

- `OnAfterSetFilters` sets the filter on the price list line when searching for a price.
- `OnAfterFillBuffer` copies the value from the sales line to the buffer.
- `FindItemToAttachToInLine` is the example's local helper. It gets the item number from the referenced sales line.

```al
codeunit 50004 "Attached Price Mgt."
{
    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Price Calculation Buffer Mgt.", 'OnAfterSetFilters', '', false, false)]
    procedure OnAfterSetFilters(var PriceListLine: Record "Price List Line"; AmountType: Enum "Price Amount Type"; var PriceCalculationBuffer: Record "Price Calculation Buffer"; ShowAll: Boolean)
    begin
        PriceListLine.SetRange("Attach To Item No.", PriceCalculationBuffer."Attach To Item No.");
    end;

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Sales Line - Price", 'OnAfterFillBuffer', '', false, false)]
    procedure OnAfterFillBuffer(var PriceCalculationBuffer: Record "Price Calculation Buffer"; SalesHeader: Record "Sales Header"; SalesLine: Record "Sales Line")
    begin
        PriceCalculationBuffer."Attach To Item No." := FindItemToAttachToInLine(SalesLine);
    end;

    local procedure FindItemToAttachToInLine(CurrSalesLine: Record "Sales Line"): Code[20]
    var
        SalesLine: Record "Sales Line";
    begin
        if SalesLine.Get(CurrSalesLine."Document Type", CurrSalesLine."Document No.", CurrSalesLine."Attach To Line No.") then
            exit(SalesLine."No.");
    end;
}
```
The initial V16 framework preceded the later user interface for price lists. Price list pages are now available, but you still need a page extension to expose the custom attachment field. Add a control such as the following to the appropriate page for price list lines.

```al
field("Attach To Item No."; Rec."Attach To Item No.")
{
    ApplicationArea = All;
    Caption = 'Attach To Item No.';
    ToolTip = 'Specifies the item that must be on the attached sales line for this price to apply.';
}
```

> [!NOTE]
> This example recalculates a line when its attachment changes. It doesn't maintain dependent lines when the referenced line changes or is deleted. Before using it in production, define valid attachment rules, handle dependency changes, and decide how the filter should behave when showing all prices.

### Example: Add fixed assets as a product type

This example adds **Fixed Asset** as a product type for price lists and integrates its price calculation with sales lines. To integrate purchase lines, add the corresponding extensions for purchases.

The product type that is set for the price list line is implemented by the **Price Asset Type** enum. Extend the enum with a new value, **Fixed Asset**.

```al
enumextension 50000 "Fixed Asset Type" extends "Price Asset Type"
{
    value(5600; "Fixed Asset")
    {
        Caption = 'Fixed Asset';
        Implementation = "Price Asset" = "Price Asset - Fixed Asset";
    }
}
```

The `Price Asset Type` enum implements the `Price Asset` interface. Add a `Price Asset - Fixed Asset` codeunit for the new value. The example leaves methods for unsupported behavior empty. Compare it with the existing `Price Asset - G/L Account` implementation.

The example supplies logic to resolve and look up assets in `GetNo`, `GetId`, `IsLookupOK`, `IsAssetNoRequired`, `FilterPriceLines`, and `FillFromBuffer`, supported by the local `FillAdditionalFields` helper.

```al
codeunit 50002 "Price Asset - Fixed Asset" implements "Price Asset"
{
    var
        FixedAsset: Record "Fixed Asset";

    procedure GetNo(var PriceAsset: Record "Price Asset")
    begin
        PriceAsset."Table Id" := Database::"Fixed Asset";
        if FixedAsset.GetBySystemId(PriceAsset."Asset ID") then begin
            PriceAsset."Asset No." := FixedAsset."No.";
            FillAdditionalFields(PriceAsset);
        end else
            PriceAsset.InitAsset();
    end;

    procedure GetId(var PriceAsset: Record "Price Asset")
    begin
        PriceAsset."Table Id" := Database::"Fixed Asset";
        if FixedAsset.Get(PriceAsset."Asset No.") then begin
            PriceAsset."Asset ID" := FixedAsset.SystemId;
            FillAdditionalFields(PriceAsset);
        end else
            PriceAsset.InitAsset();
    end;

    procedure IsLookupOK(var PriceAsset: Record "Price Asset"): Boolean
    var
        xPriceAsset: Record "Price Asset";
    begin
        xPriceAsset := PriceAsset;
        if FixedAsset.Get(xPriceAsset."Asset No.") then;
        if Page.RunModal(Page::"Fixed Asset List", FixedAsset) = ACTION::LookupOK then begin
            xPriceAsset.Validate("Asset No.", FixedAsset."No.");
            PriceAsset := xPriceAsset;
            exit(true);
        end;
    end;

    procedure ValidateUnitOfMeasure(var PriceAsset: Record "Price Asset"): Boolean
    begin
    end;

    procedure IsLookupUnitOfMeasureOK(var PriceAsset: Record "Price Asset"): Boolean
    begin
    end;

    procedure IsLookupVariantOK(var PriceAsset: Record "Price Asset"): Boolean
    begin
        exit(false);
    end;

    procedure IsAssetNoRequired(): Boolean
    begin
        exit(true);
    end;

    procedure FillBestLine(PriceCalculationBuffer: Record "Price Calculation Buffer"; AmountType: Enum "Price Amount Type"; var PriceListLine: Record "Price List Line")
    begin
    end;

    procedure FilterPriceLines(PriceAsset: Record "Price Asset"; var PriceListLine: Record "Price List Line") Result: Boolean
    begin
        PriceListLine.SetRange("Asset Type", PriceAsset."Asset Type");
        PriceListLine.SetRange("Asset No.", PriceAsset."Asset No.");
    end;

    procedure PutRelatedAssetsToList(PriceAsset: Record "Price Asset"; var PriceAssetList: Codeunit "Price Asset List")
    begin
    end;

    procedure FillFromBuffer(var PriceAsset: Record "Price Asset"; PriceCalculationBuffer: Record "Price Calculation Buffer")
    begin
        PriceAsset.NewEntry(PriceCalculationBuffer."Asset Type", PriceAsset.Level);
        PriceAsset.Validate("Asset No.", PriceCalculationBuffer."Asset No.");
    end;
    local procedure FillAdditionalFields(var PriceAsset: Record "Price Asset")
    begin
        PriceAsset.Description := FixedAsset.Description;
        PriceAsset."Unit of Measure Code" := '';
        PriceAsset."Variant Code" := '';
    end;
}

```
Include the new product type in sales price calculations:

- Subscribe to `OnBeforeUpdateUnitPrice` on `Sales Line` to run the calculation for fixed assets. The example's `UpdateUnitPriceByField` helper is a simplified version of the standard calculation flow for sales lines.
- Subscribe to `OnAfterGetAssetType` in `Sales Line - Price` to return the custom `Price Asset Type` value when a sales line contains a fixed asset.

The following codeunit shows a sample implementation.

```al
codeunit 50001 "Fixed Asset Price Calc."
{
    [EventSubscriber(ObjectType::Table, Database::"Sales Line", 'OnBeforeUpdateUnitPrice', '', false, false)]
    local procedure OnBeforeUpdateUnitPrice(var SalesLine: Record "Sales Line"; xSalesLine: Record "Sales Line"; CalledByFieldNo: Integer; CurrFieldNo: Integer; var Handled: Boolean)
    begin
        if SalesLine.Type = SalesLine.Type::"Fixed Asset" then begin
            UpdateUnitPriceByField(SalesLine, xSalesLine, CalledByFieldNo, CurrFieldNo);
            Handled := true;
        end;
    end;

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Sales Line - Price", 'OnAfterGetAssetType', '', false, false)]
    local procedure OnAfterGetAssetType(SalesLine: Record "Sales Line"; var AssetType: Enum "Price Asset Type")
    begin
        if SalesLine.Type = SalesLine.Type::"Fixed Asset" then
            AssetType := AssetType::"Fixed Asset";
    end;

    local procedure UpdateUnitPriceByField(var SalesLine: Record "Sales Line"; xSalesLine: Record "Sales Line"; CalledByFieldNo: Integer; CurrFieldNo: Integer)
    var
        SalesHeader: Record "Sales Header";
        PriceCalculation: Interface "Price Calculation";
    begin
        SalesHeader.Get(SalesLine."Document Type", SalesLine."Document No.");
        SalesLine.TestField("Qty. per Unit of Measure");

        SalesLine.GetPriceCalculationHandler("Price Type"::Sale, SalesHeader, PriceCalculation);
        if not (SalesLine."Copied From Posted Doc." and SalesLine.IsCreditDocType()) then begin
            PriceCalculation.ApplyDiscount();
            SalesLine.ApplyPrice(CalledByFieldNo, PriceCalculation);
        end;
        SalesLine.Validate("Unit Price");

        SalesLine.ClearFieldCausedPriceCalculation();
    end;
}
```
To test the interface-based lookups, turn on **Use Your Custom Lookup** on **Sales & Receivables Setup**. Its AL field name is `Use Customized Lookup`. Close and reopen the price list after changing this setting.

On the **Sales Price List** page, add price lines for fixed assets with minimum quantities of 0 and 5, and activate the lines. The original example uses prices of 100,000 and 90,000.

:::image type="content" source="media/price-1.1-fa-sales-price-list.png" alt-text="Sales price list showing prices for fixed assets at minimum quantities of zero and five.":::

Create a sales order with lines for fixed assets. Use quantities 1 and 5, and verify the calculated prices. The following image shows the original illustrative result.

:::image type="content" source="media/price-1.2-fa-sales-order.png" alt-text="Sales order showing the fixed asset with different unit prices for quantities one and five.":::

> [!NOTE]
> This example covers sales. It doesn't implement rename or deletion maintenance for fixed assets, integration with purchase lines, or additional behavior for units of measure and related assets. Test those requirements separately before using it in production.

### Example: Add location as an applies-to type

This example adds a location source type to the price list header. The original illustrations call the field **Applies-to Type**; its current caption is **Assign-to Type**.

The `Price Source Type` enum defines the source types. `Sales Price Source Type`, `Purchase Price Source Type`, and `Job Price Source Type` are subsets. To expose a new value in sales, purchase, and project price lists, extend the corresponding subset enums.

In this example, we will extend the Price Source Type enum to display the value in the sales price lists by also extending the Sales Price Source Type enum. For compatibility, the new value must have the same ID in both enums.

```al
enumextension 50001 "Location Source Type" extends "Price Source Type"
{
    value(50001; Location)
    {
        Caption = 'Location';
        Implementation = "Price Source" = "Price Source - Location", "Price Source Group" = "Price Source Group - Customer";
    }
}

enumextension 50003 "Location Sales Source Type" extends "Sales Price Source Type"
{
    value(50001; Location)
    {
        Caption = 'Location';
    }
}
```

`Price Source Type` implements `Price Source` and `Price Source Group`. This sales example reuses `Price Source Group - Customer`. Add a `Price Source - Location` codeunit for the `Price Source` interface.

The following example enables the new Applies-to Type on price lists.

```al
codeunit 50003 "Price Source - Location" implements "Price Source"
{
    var
        Location: Record Location;
        ParentErr: Label 'Parent Source No. must be blank for Location source type.';

    procedure GetNo(var PriceSource: Record "Price Source")
    begin
        if Location.GetBySystemId(PriceSource."Source ID") then begin
            PriceSource."Source No." := Location.Code;
            FillAdditionalFields(PriceSource);
        end else
            PriceSource.InitSource();
    end;

    procedure GetId(var PriceSource: Record "Price Source")
    begin
        if Location.Get(PriceSource."Source No.") then begin
            PriceSource."Source ID" := Location.SystemId;
            FillAdditionalFields(PriceSource);
        end else
            PriceSource.InitSource();
    end;

    procedure IsForAmountType(AmountType: Enum "Price Amount Type"): Boolean
    begin
        exit(true);
    end;

    procedure IsSourceNoAllowed() Result: Boolean
    begin
        Result := true;
    end;

    procedure IsLookupOK(var PriceSource: Record "Price Source"): Boolean
    var
        xPriceSource: Record "Price Source";
    begin
        xPriceSource := PriceSource;
        if Location.Get(xPriceSource."Source No.") then;
        if Page.RunModal(Page::"Location List", Location) = ACTION::LookupOK then begin
            xPriceSource.Validate("Source No.", Location.Code);
            PriceSource := xPriceSource;
            exit(true);
        end;
    end;

    procedure VerifyParent(var PriceSource: Record "Price Source") Result: Boolean
    begin
        if PriceSource."Parent Source No." <> '' then
            Error(ParentErr);
    end;

    procedure GetGroupNo(PriceSource: Record "Price Source"): Code[20]
    begin
        exit(PriceSource."Source No.");
    end;

    local procedure FillAdditionalFields(var PriceSource: Record "Price Source")
    begin
        PriceSource.Description := Location.Name;
    end;
}
```
Include the new source type in sales price calculations:

* Subscribe to `OnValidateLocationCodeOnAfterSetOutboundWhseHandlingTime` on `Sales Line` to recalculate the price when the location changes. The example's `UpdateUnitPriceByLocationCode` helper is a simplified calculation flow for sales lines.
* Subscribe to `OnAfterAddSources` in `Sales Line - Price` to add **Location Code** as a Location source. Restrict this addition to `Sale` calculations so it doesn't add a sales source during calculation of purchase costs.

The following example shows how.

```al
codeunit 50006 "Location Source Price Calc."
{
    [EventSubscriber(ObjectType::Table, Database::"Sales Line", 'OnValidateLocationCodeOnAfterSetOutboundWhseHandlingTime', '', false, false)]
    local procedure OnValidateLocationCodeOnAfterSetOutboundWhseHandlingTime(var SalesLine: Record "Sales Line")
    begin
        UpdateUnitPriceByLocationCode(SalesLine);
    end;

    local procedure UpdateUnitPriceByLocationCode(var SalesLine: Record "Sales Line")
    var
        SalesHeader: Record "Sales Header";
        PriceCalculation: Interface "Price Calculation";
    begin
        SalesHeader.Get(SalesLine."Document Type", SalesLine."Document No.");
        SalesLine.TestField("Qty. per Unit of Measure");

        SalesLine.GetPriceCalculationHandler("Price Type"::Sale, SalesHeader, PriceCalculation);
        if not (SalesLine."Copied From Posted Doc." and SalesLine.IsCreditDocType()) then begin
            PriceCalculation.ApplyDiscount();
            SalesLine.ApplyPrice(SalesLine.FieldNo("Location Code"), PriceCalculation);
        end;
        SalesLine.Validate("Unit Price");
    end;

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Sales Line - Price", 'OnAfterAddSources', '', false, false)]
    local procedure OnAfterAddSources(
        SalesHeader: Record "Sales Header"; SalesLine: Record "Sales Line";
        PriceType: Enum "Price Type"; var PriceSourceList: Codeunit "Price Source List");
    begin
        if PriceType = "Price Type"::Sale then
            PriceSourceList.Add("Price Source Type"::Location, SalesLine."Location Code");
    end;
}
```

> [!NOTE]
> This example doesn't handle renames of location codes. Before using it in production, implement rename handling for references to Location sources in price list headers, price list lines, and price worksheet lines, including corresponding lookup and filter fields. Storing the location's SystemId doesn't update those references automatically. Also define deletion handling and guards for incomplete sales lines before recalculating prices.

For the custom source lookup, turn on **Use Your Custom Lookup** on **Sales & Receivables Setup**, then close and reopen the price list. This example uses location **EAST** and item 1896-S, with active price lines for all customers and for that location.

:::image type="content" source="media/price-2.1-location-prices.png" alt-text="Price list lines for all customers and the EAST location with quantity-dependent prices.":::

Create a sales order with four lines for the item and vary the quantity and location. Verify the **Unit Price Excl. VAT** values against the price list. The following image shows the original illustrative result.

:::image type="content" source="media/price-2.2-location-sales-order.png" alt-text="Sales order with four item lines showing quantity and location effects on unit price.":::

### Example: Add hierarchical price calculations

This example adds a calculation method that prioritizes a customer-specific price over lower-priority sources, even when the customer-specific price is higher. It changes the price source list to use hierarchical levels.

Extend the `Price Calculation Method` enum with a new value.

```al
enumextension 50005 "Hierarchical Price Method" extends "Price Calculation Method"
{
    value(50005; Hierarchical)
    {
        Caption = 'Hierarchical';
    }
}
```

We'll add a new codeunit that does the following:

* Adds setup for the new method. Subscribe to `OnFindSupportedSetup` in `Price Calculation Mgt.` and add the default setup for the new method, the Sale type, all product types, and **Business Central (Version 16.0)**.
* Replaces the sales price source list. Subscribe to `OnAfterAddSources` in `Sales Line - Price` and build source levels with increasing priority.

The following example shows how.

```al
codeunit 50005 "Hierarchical Price Calc."
{
    local procedure SetHierarchicalSourceList(SalesHeader: Record "Sales Header"; SalesLine: Record "Sales Line"; var PriceSourceList: Codeunit "Price Source List")
    begin
        PriceSourceList.Init();
        PriceSourceList.Add("Price Source Type"::"All Customers"); // "All Customers" will have lowest priority
        PriceSourceList.IncLevel();
        PriceSourceList.Add("Price Source Type"::"Customer Price Group", SalesLine."Customer Price Group");
        PriceSourceList.Add("Price Source Type"::"Customer Disc. Group", SalesLine."Customer Disc. Group");
        PriceSourceList.IncLevel();
        PriceSourceList.Add("Price Source Type"::Customer, SalesHeader."Bill-to Customer No."); // Customer will have highest priority
    end;

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Price Calculation Mgt.", 'OnFindSupportedSetup', '', false, false)]
    local procedure OnFindSupportedSetup(var TempPriceCalculationSetup: Record "Price Calculation Setup")
    begin
        TempPriceCalculationSetup.Init();
        TempPriceCalculationSetup.Method := TempPriceCalculationSetup.Method::Hierarchical;
        TempPriceCalculationSetup.Enabled := true;
        TempPriceCalculationSetup.Type := TempPriceCalculationSetup.Type::Sale;
        TempPriceCalculationSetup."Asset Type" := TempPriceCalculationSetup."Asset Type"::" ";
        TempPriceCalculationSetup.Validate(Implementation, TempPriceCalculationSetup.Implementation::"Business Central (Version 16.0)");
        TempPriceCalculationSetup.Default := true;
        TempPriceCalculationSetup.Insert(true);
    end;

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Sales Line - Price", 'OnAfterAddSources', '', false, false)]
    local procedure OnAfterAddSources(SalesHeader: Record "Sales Header"; SalesLine: Record "Sales Line"; PriceType: Enum "Price Type"; var PriceSourceList: Codeunit "Price Source List")
    begin
        if (PriceType = "Price Type"::Sale) and
           (SalesLine."Price Calculation Method" = "Price Calculation Method"::Hierarchical)
        then
            SetHierarchicalSourceList(SalesHeader, SalesLine, PriceSourceList);
    end;
}
```

> [!NOTE]
> This example replaces the incoming source list. If you combine it with the Location example or other subscribers that modify the source list, coordinate the list construction and priority levels in one implementation. Don't depend on the order in which event subscribers run.

Set up the **Hierarchical** method with one implementation for the Sale type, as shown in the original example images.

:::image type="content" source="media/price-3.0-price-calc-methods.png" alt-text="Price Calculation Methods page listing the custom Hierarchical method.":::

:::image type="content" source="media/price-3.1-hierarchical-method-setup.png" alt-text="Hierarchical method setup using the Business Central Version 16.0 implementation for sales.":::

On the **Customer Card** page for customer 10000, set **Price Calculation Method** to **Hierarchical** and **Customer Price Group** to **PRICEGROUP**.

:::image type="content" source="media/price-3.2-customer-card.png" alt-text="Customer card with Hierarchical selected as the price calculation method.":::

Create and activate price lines for item 1900-S with the lowest price for **All Customers** and the highest for customer 10000.

:::image type="content" source="media/price-3.3-hierarchical-sales-prices.png" alt-text="Price list with increasing prices for all customers, a price group, and a specific customer.":::

Create a sales order for customer 10000 and add item 1900-S. Verify that the customer-specific price takes priority, as illustrated below. Clearing the customer's **Price Calculation Method** restores the inherited method. For a comparison with **Lowest Price**, ensure the customer price group and sales setup resolve to that method, then create another order.

:::image type="content" source="media/price-3.4-hierarchical-sales-order.png" alt-text="Sales order showing the higher customer-specific price selected by the Hierarchical method.":::

## Related information

[Module System Application](/dynamics365/business-central/application/system-application/module/system-application)  
[Module Base Application](/dynamics365/business-central/application/base-application/module/base-application)  
[Extending application areas](devenv-extending-application-areas.md)  
