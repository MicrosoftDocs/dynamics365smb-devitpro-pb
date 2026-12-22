---
title: Simple List Page Code Example in AL
description: "Create a customer list page in AL with four columns, a companion card page, and actions for ledger entries, sales quotes, and customer ranking."
author: jswymer
ms.date: 12/09/2026
ms.topic: reference
ms.author: jswymer
ms.reviewer: jswymer
ai-usage: ai-assisted
---

# Simple list page code example

The AL code in this article creates a simple list page that displays records from the `Customer` table. It includes actions to view a customer's ledger entries, create a sales quote for that customer, and rank customers in a report.

The screenshot illustrates the **No.**, **Name**, **Contact**, and **Phone No.** columns with example customer data. The action bar can differ in your client. This example doesn't create the customers shown.

:::image type="content" source="media/sample-list-page.png" alt-text="Customer list page showing the No., Name, Contact, and Phone No. columns with example customer records." lightbox="media/sample-list-page.png":::

Learn more about list page design in [Designing list pages](devenv-designing-list-pages.md).

## Prepare the example dependencies

This example uses objects from the Base Application. It also uses page `50112`, `SampleCustomerCard`, from [Simple card page code example](devenv-simple-card-page-example.md). Include that page in the same extension. The `CardPageId` property specifies the card page to open for a customer.

The reporting action requires Microsoft's **Dynamics BC Excel Reports** app in your target environment. Add a dependency on that app to your extension's `app.json`, using the app details and version from your environment, and download its symbols. Learn more about dependencies in [JSON files](devenv-json-files.md).

## Create the customer list page

```al
namespace Samples;

using Microsoft.Sales.Customer;
using Microsoft.Sales.Document;
using Microsoft.Sales.ExcelReports;
using Microsoft.Sales.Receivables;

page 50111 SampleCustomerList
{
    PageType = List;
    ApplicationArea = All;
    SourceTable = Customer;
    UsageCategory = Lists;
    CardPageId = 50112;
    Caption = 'Sample Customers';

    layout
    {
        area(Content)
        {
            repeater(Group)
            {
                field("No."; Rec."No.")
                {
                    ApplicationArea = All;
                    Caption = 'No.';
                    ToolTip = 'Specifies the customer number.';
                }
                field(Name; Rec.Name)
                {
                    ApplicationArea = All;
                    Caption = 'Name';
                    ToolTip = 'Specifies the customer name.';
                }
                field(Contact; Rec.Contact)
                {
                    ApplicationArea = All;
                    Caption = 'Contact';
                    ToolTip = 'Specifies the name of the contact person for the customer.';
                }
                field(Phone; Rec."Phone No.")
                {
                    ApplicationArea = All;
                    Caption = 'Phone No.';
                    ToolTip = 'Specifies the customer phone number.';
                }
            }
        }
    }

    actions
    {
        area(Processing)
        {
            action("Ledger Entries")
            {
                ApplicationArea = All;
                Caption = 'Ledger Entries';
                RunObject = page "Customer Ledger Entries";
                RunPageLink = "Customer No." = field("No.");
                ToolTip = 'View ledger entries for the customer.';
            }
        }

        area(Creation)
        {
            action("New Sales Quote")
            {
                ApplicationArea = All;
                Caption = 'New Sales Quote';
                RunObject = page "Sales Quote";
                RunPageLink = "Sell-to Customer No." = field("No.");
                RunPageMode = Create;
                Promoted = true;
                PromotedCategory = New;
                Image = NewSalesQuote;
                ToolTip = 'Create a sales quote for the customer.';
            }
        }

        area(Reporting)
        {
            action("Top 10 List")
            {
                ApplicationArea = All;
                Caption = 'Customer Top List';
                RunObject = report "EXR Customer Top List";
                ToolTip = 'Rank customers by sales or balance and choose the number of customers on the request page.';
            }
        }
    }
}
```

The **Customer Top List** action opens **Customer - Top List (Excel)**, the replacement for the obsolete **Customer - Top 10 List** report. On the request page, set **Quantity** to `10` for a top-10 list and use **Show** to choose sales or balance ranking. The action doesn't restrict the report to the current customer.

## Related information

[AL development environment](devenv-reference-overview.md)  
[Page extension object](devenv-page-ext-object.md)  
[Actions overview](devenv-actions-overview.md)  
[Add pages and reports to Tell me](devenv-al-menusuite-functionality.md)  
[Personalizing your workspace](/dynamics365/business-central/ui-personalization-user)  
[Use Designer](devenv-inclient-designer.md)  
