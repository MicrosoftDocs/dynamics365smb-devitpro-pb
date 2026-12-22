---
title: "Adding Power BI Report Parts to Pages (Legacy)"
description: "Add legacy Power BI report parts to Business Central pages in version 20 and earlier, with examples for FactBoxes, shared contexts, and Role Centers."
ms.date: 12/10/2026
ms.topic: how-to
ms.search.keywords: Power BI, reports, faq, errors
author: jswymer
ai-usage: ai-assisted
---
# Add Power BI report parts to pages for legacy versions

> **APPLIES TO:** Business Central 2022 release wave 1, version 20, and earlier. Learn more about later versions in [Adding Power BI report parts to pages](devenv-power-bi-report-parts.md).

[!INCLUDE [prod_short](includes/prod_short.md)] integrates with Microsoft Power BI so users can view reports based on Business Central data in their Power BI workspaces or in the Business Central client. Learn more about the integration in [Business Central and Power BI](/dynamics365/business-central/admin-powerbi).

To display a Power BI report on a Business Central page, add a **Power BI Report** part. The part connects to the Power BI service and lets users choose a report. Several standard pages already include the part. Learn more about those pages in [Power BI FAQ](/dynamics365/business-central/power-bi-faq?tabs=designer#which-pages-in-business-central-have-the-power-bi-report-part).

## Power BI report part framework

The Business Central Base Application provides the framework for Power BI integration. Use Base Application source matching your target version. The original installation-media path documented for these versions is `Applications\BaseApp\Source\Base Application.Source.zip\Power BI framework`. If your media uses a different layout, locate the `Power BI framework` sources for that version.

Two page objects display the **Power BI Report** part on other pages:

|Page|Usage|
|----|-----------|
|`6306 "Power BI Report FactBox"`|Use this page in FactBoxes on list pages to show reports related to selected records.|
|`6303 "Power BI Report Spinner Part"`|Use this page in Role Centers to display reports related to the user's role and daily activities.|

These objects expose methods for controlling when the **Power BI Report** part appears and the data it contains. The next sections include code examples of how to extend pages with the **Power BI Report** part.

Use Base Application and platform symbols that match your target version. The following examples are alternatives. Add one example at a time to a test extension, or assign unique object IDs and names if you combine them. The user also needs Power BI access and the saved report configuration for the context. These legacy APIs aren't the APIs for version 21 and later.

## Add the Power BI report part to a FactBox

The **Power BI Report** part in a FactBox is intended for list pages to display reports that are related to records. You then design reports so that data updates as users select different records in the list. The Business Central base application comes ready with a **Power BI Report** part on many key list pages.

Add the part to the page's FactBox area in a page object or page extension object. Set the part control's page to `6306 "Power BI Report FactBox"`. Then use its `InitFactBox` and `SetCurrentListSelection` methods to control the part.

> [!NOTE]
> Learn more about preparing reports for selected records in [Creating Power BI reports for displaying list data](/dynamics365/business-central/across-how-use-powerbi-reports-factbox).

### InitFactBox method

`InitFactBox` sets up the part's context and report-name filter when the session has a recorded Power BI license. It returns the saved visibility setting through `PowerBIVisible` and uses that value to control initialization. Initialize `PowerBIVisible` to `false`, bind the part's `Visible` property to it, and keep the returned value when calling `SetCurrentListSelection`.

The method has the following signature:

```al
procedure InitFactBox(PageId: Text[30]; PageCaption: Text; var PowerBIVisible: Boolean)
```

|Parameter|Description|
|---------|-----------|
|`PageId`|Specifies a context identifier for the part. Use different identifiers for independent parts on one page, or the same identifier to share report selections across pages. For a single part, you can use the host page ID from `CurrPage.ObjectId(false)`. Learn more about these scenarios in [Add a Power BI part to a FactBox](#examples).|
|`PageCaption`|Specifies the initial report-name filter on the **Power BI Report Selection** page. Typically, use the host page caption from `CurrPage.Caption`. The filter lists reports whose names include this value, without case sensitivity. Users can clear the filter to see all available reports.|
|`PowerBIVisible`|Returns the saved visibility setting used for the part. Initialize the variable to `false` before calling `InitFactBox`. Use the same variable for the part's `Visible` property and `SetCurrentListSelection` calls.|

> [!NOTE]
> A license alone doesn't make a part visible. The saved visibility setting must also allow it. The following examples honor that setting but don't implement a new setup or show/hide action. In the legacy framework, `SetFactBoxVisibility` toggles and saves visibility for the context.

### SetCurrentListSelection method

The `SetCurrentListSelection` method sends the selected record's identifying value to the report. The Power BI report must already have a matching basic report-level filter. The method doesn't infer the filter target from the Business Central primary key or create the filter in the report.

The method has the following signature:

```al
procedure SetCurrentListSelection(CurrentSelection: Text; IsValueIntInput: Boolean; PowerBIVisible: Boolean)
```

|Parameter|Description|
|---------|-----------|
|`CurrentSelection`|Specifies the value that identifies the selected record, typically a primary key field value such as `No.`. The value filters the Power BI report.|
|`IsValueIntInput`|Specifies whether `CurrentSelection` contains an integer value. Use `true` for an integer so the value isn't quoted in the report filter. Use `false` for a text or code value, such as a document number.|
|`PowerBIVisible`|Specifies the visibility value returned by `InitFactBox`. When the value is `false`, `SetCurrentListSelection` returns without updating the selection.|

### <a name="examples"></a>Example - Add a Power BI part to a FactBox

The following example adds the **Power BI Report** part to the **Sales Invoice List** page using a page extension object.

The **Power BI Report FactBox** page applies a filter on the **Power BI Report Selection** page to list only reports that contain the caption of the page. In this case, the caption is **Sales Invoices**.  If users want to, they can clear this filter, so they can select from all reports in their Power BI workspace.

The `SetCurrentListSelection` method passes the selected invoice's `No.` value to the report. The page fixes the document type to invoice, so the document number identifies the record within this list.

```al
pageextension 50100 SalesInvoicesListPwrBiExt extends "Sales Invoice List"
{
    layout
    {
        addfirst(factboxes)
        {
            part("Power BI Report FactBox"; "Power BI Report FactBox")
            {
                ApplicationArea = Basic, Suite;
                Caption = 'Power BI Reports';
                Visible = PowerBIVisible;
            }
        }
    }

    trigger OnOpenPage()
    begin
        PowerBIVisible := false;
        CurrPage."Power BI Report FactBox".PAGE.InitFactBox(CurrPage.ObjectId(false), CurrPage.Caption, PowerBIVisible);
    end;

    trigger OnAfterGetCurrRecord()
    begin
        CurrPage."Power BI Report FactBox".PAGE.SetCurrentListSelection("No.", false, PowerBIVisible);
    end;

    var
        PowerBIVisible: Boolean;
}
```

### Example - Add multiple Power BI report parts to the same FactBox

This example adds two **Power BI Report** parts to the **Sales Invoice List** page so users can show different reports simultaneously. Give each part a different `PageId` and its own visibility variable so the parts can use different report selections and visibility settings:

```al
CurrPage."Power BI Report FactBox - First".PAGE.InitFactBox('First', CurrPage.Caption, PowerBIVisibleFirst);
CurrPage."Power BI Report FactBox - Second".PAGE.InitFactBox('Second', CurrPage.Caption, PowerBIVisibleSecond);
```

Here's the full example:

```al
pageextension 50100 SalesInvoicesListPwrBiExt extends "Sales Invoice List"
{
    layout
    {
        addfirst(factboxes)
        {   
            part("Power BI Report FactBox - First"; "Power BI Report FactBox")
            {
                ApplicationArea = Basic, Suite;
                Caption = 'Power BI Reports';
                Visible = PowerBIVisibleFirst;
            }
            part("Power BI Report FactBox - Second"; "Power BI Report FactBox")
            {
                ApplicationArea = Basic, Suite;
                Caption = 'Power BI Reports';
                Visible = PowerBIVisibleSecond;
            }
        }
    }

    trigger OnOpenPage()
    begin
        PowerBIVisibleFirst := false;
        PowerBIVisibleSecond := false;
        CurrPage."Power BI Report FactBox - First".PAGE.InitFactBox('First', CurrPage.Caption, PowerBIVisibleFirst);
        CurrPage."Power BI Report FactBox - Second".PAGE.InitFactBox('Second', CurrPage.Caption, PowerBIVisibleSecond);
    end;

    trigger OnAfterGetCurrRecord()
    begin
        CurrPage."Power BI Report FactBox - First".PAGE.SetCurrentListSelection("No.", false, PowerBIVisibleFirst);
        CurrPage."Power BI Report FactBox - Second".PAGE.SetCurrentListSelection("No.", false, PowerBIVisibleSecond);
    end;

    var
        PowerBIVisibleFirst: Boolean;
        PowerBIVisibleSecond: Boolean;
}
```

### Example - Display the same set of Power BI reports on different pages

This example explains how to set up **Power BI Report** parts on different pages, where the parts have the following behavior:

- For the same user and company, the parts share the enabled report selections saved for the context.
- Changes made in one part are used when another part loads or refreshes that context. Already-open parts don't automatically refresh each other.

Use the same `PageId` to share saved report selections. This example uses the **Sales Invoices** and **Sales Orders** document list pages. It also passes `Sales` as `PageCaption` on both pages so their report selection lists start with the same name filter. Users can clear this filter to see all available reports.

```al
CurrPage."Power BI Report FactBox".PAGE.InitFactBox('Sales', 'Sales', PowerBIVisible);
```

The `Sales Order List` page already includes a Power BI FactBox. This example adds a separate part for the shared `Sales` context and leaves the existing part unchanged.

These examples pass the selected document number. Design the Power BI report's filter and data model to distinguish document types if the same number can occur for both orders and invoices.

Here's the full example:

```al
pageextension 50100 SalesInvoicesListPwrBiExt extends "Sales Invoice List"
{
    layout
    {
        addfirst(factboxes)
        {         
            part("Power BI Report FactBox"; "Power BI Report FactBox")
            {
                ApplicationArea = Basic, Suite;
                Caption = 'Power BI Reports';
                Visible = PowerBIVisible;
            }
        }
    }

    trigger OnOpenPage()
    begin
        PowerBIVisible := false;
        CurrPage."Power BI Report FactBox".PAGE.InitFactBox('Sales', 'Sales', PowerBIVisible);
    end;

    trigger OnAfterGetCurrRecord()
    begin
        CurrPage."Power BI Report FactBox".PAGE.SetCurrentListSelection("No.", false, PowerBIVisible);
    end;

    var
        PowerBIVisible: Boolean;
}

pageextension 50102 SalesOrdersPwrBiExt extends "Sales Order List"
{
    layout
    {
        addfirst(factboxes)
        {
            part("Power BI Report FactBox - Sales"; "Power BI Report FactBox")
            {
                ApplicationArea = Basic, Suite;
                Caption = 'Shared Sales Reports';
                Visible = PowerBIVisible;
            }
        }
    }

    trigger OnOpenPage()
    begin
        PowerBIVisible := false;
        CurrPage."Power BI Report FactBox - Sales".PAGE.InitFactBox('Sales', 'Sales', PowerBIVisible);
    end;

    trigger OnAfterGetCurrRecord()
    begin
        CurrPage."Power BI Report FactBox - Sales".PAGE.SetCurrentListSelection("No.", false, PowerBIVisible);
    end;

    var
        PowerBIVisible: Boolean;
}
```

## Add the Power BI report part to a Role Center

The following example adds a **Power BI Report** part to the **Team Member Role Center**:

```al
pageextension 50101 TeamMemberRCPwrBiExt extends "Team Member Role Center"
{
    layout
    {
        addfirst(rolecenter)
        {
            part(PowerBIReportPart1; "Power BI Report Spinner Part")
            {
                ApplicationArea = Basic, Suite;
                Caption = 'Power BI Reports';
            }
        }
    }
}
```


## Related information

[Get started with AL](devenv-get-started.md)  
[Adding a FactBox to a page](devenv-adding-a-factbox-to-page.md)  
[Pages overview](devenv-pages-overview.md)  
[Publishing and installing an extension](devenv-how-publish-and-install-an-extension-v2.md)  
[Extract data from Business Central](devenv-extract-data.md)  
