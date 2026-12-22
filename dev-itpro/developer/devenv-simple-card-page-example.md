---
title: Simple Card Page Example for Business Central
description: Build a simple Business Central card page in AL. Display customer details in FastTabs and add actions for sales quotes, bank accounts, and statements.
author: jswymer
ms.date: 12/09/2026
ms.topic: reference
ms.author: jswymer
ms.reviewer: jswymer
ai-usage: ai-assisted
---

# Simple card page code example

The AL code in this article defines a simple card page that displays one customer record at a time from the `Customer` table. The example uses objects from the Base Application.

The following screenshot illustrates the **General** and **Contact** FastTabs with example customer data. The action bar and field arrangement can differ in your client.

:::image type="content" source="media/sample-card-page.png" alt-text="Screenshot of a customer card with General and Contact FastTabs showing the four fields used in the example." lightbox="media/sample-card-page.png":::

Learn more about the card page layout in [Designing card and document pages](devenv-designing-card-pages.md).

The `General` and `Contact` groups define the two FastTabs. The `PromotedActionCategories` property names the action categories. In this example, `Category7` refers to the seventh category, **Customer**.

```al
namespace Samples;

using Microsoft.Sales.Customer;
using Microsoft.Sales.Document;

page 50112 SampleCustomerCard
{
    Caption = 'Sample Customer Card';
    PageType = Card;
    ApplicationArea = All;
    UsageCategory = Administration;
    SourceTable = Customer;

    PromotedActionCategories = 'New,Process,Report,Manage,New Document,Request Approval,Customer';

    layout
    {
        area(Content)
        {
            group(General)
            {
                Caption = 'General';
                field("No."; Rec."No.")
                {
                    ApplicationArea = All;
                    Caption = 'No.';
                    ToolTip = 'Specifies the customer number.';
                }
                field(Customer; Rec.Name)
                {
                    ApplicationArea = All;
                    Caption = 'Name';
                    ToolTip = 'Specifies the customer name.';
                }
            }

            group(Contact)
            {
                Caption = 'Contact';
                field(Name; Rec.Contact)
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
            action("Banks Account")
            {
                ApplicationArea = All;
                Caption = 'Bank Accounts';
                RunObject = page "Customer Bank Account List";
                RunPageLink = "Customer No." = field("No.");
                Promoted = true;

                PromotedCategory = Category7;
                Image = BankAccount;
                ToolTip = 'View the customer bank accounts.';
            }

        }
        area(Reporting)
        {

            action("Statement")
            {
                ApplicationArea = All;
                Caption = 'Statement';
                ToolTip = 'Run customer statements and choose the customers on the request page.';

                trigger OnAction()
                var
                    CustomerLayoutStatement: Codeunit "Customer Layout - Statement";
                begin
                    CustomerLayoutStatement.RunReport();
                end;
            }
        }
    }
}
```

The **New Sales Quote** action opens a new quote for the customer. **Bank Accounts** opens the customer's bank account list. **Statement** starts the customer statement reporting flow and lets you choose customers on the request page. It doesn't prefilter the report to the customer shown on this card.

## Related information

[AL development environment](devenv-reference-overview.md)  
[Page extension object](devenv-page-ext-object.md)  
[Actions overview](devenv-actions-overview.md)  
[Adding pages and reports to search](devenv-al-menusuite-functionality.md)  
[Personalizing your workspace](/dynamics365/business-central/ui-personalization-user)  
[Use Designer](devenv-inclient-designer.md)  
