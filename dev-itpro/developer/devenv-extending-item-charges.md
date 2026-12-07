---
title: "Extending Item Charge Distribution in Business Central"
description: "Add custom item-charge distribution methods in Business Central with AL events. Extend the suggestion menu and allocate charges using a custom weighting rule."
author: SusanneWindfeldPedersen
ms.date: 12/04/2026
ms.topic: how-to
ms.author: solsen
ms.reviewer: jswymer
ai-usage: ai-assisted
---

# Extending item charge distribution methods

To ensure correct valuation, your inventory items must carry any added costs, such as freight, physical handling, insurance, and transportation that you incur when purchasing or selling the items.

Users add these costs with a **Charge (Item)** line on a purchase or sales document. Learn more about assigning item charges in [Use item charges to account for extra trade costs](/dynamics365/business-central/payables-how-assign-item-charges).

Item charges are distributed over eligible item lines according to a distribution method. Assignments can also refer to posted receipts and shipments, not just lines on the same document. [!INCLUDE[d365fin_long_md](includes/d365fin_long_md.md)] includes four built-in methods: **Equally**, **By Amount**, **By Weight**, and **By Volume**. For purchase assignments that include transfer receipts, the suggested menu omits **By Amount**.

This article explains how to add or remove distribution options for purchases. For sales, use the corresponding events in codeunit 5807, `Item Charge Assgnt. (Sales)`.

## How the extension events work

Codeunit 5805, `Item Charge Assgnt. (Purch.)`, exposes two events for this scenario:

- `OnBeforeShowSuggestItemChargeAssignStrMenu` lets you add, remove, or reorder the comma-separated menu options. Other extensions can change the same menu, so don't assume that an option exists or remove another extension's option.
- `OnAssignItemCharges` handles a custom option that the built-in methods don't recognize. Check the selected option text, and return without changes if it isn't your option or another subscriber has already handled it. Set `ItemChargesAssigned` to `true` after your method handles the assignment. Otherwise, the branch for custom methods raises an error.

The menu's numeric `Selection` is its position and default selection. The assignment event receives the selected text, so compare that text with your option label instead of relying on a fixed position.

The following example adds **By Fairy Dust** to the string menu and handles it through the assignment event. You don't modify the base application's `case` statement.

## Prepare the custom weighting field

Before using the example, add and populate a custom `Fairy Dust` field of type `Decimal` on each table that the allocation helper reads:

- `Purchase Line`
- `Purch. Rcpt. Line`
- `Return Shipment Line`
- `Transfer Receipt Line`
- `Sales Shipment Line`
- `Return Receipt Line`

Extend the relevant entry pages so users can supply the value, and preserve it when documents are posted. Sales and transfer posting paths also need a way to populate and propagate the value from their source lines. Don't assume that adding the field automatically copies it through every posting path. The field, page, and posting extensions aren't included in the following code.

## Add a distribution menu option

Create a codeunit and subscribe to `OnBeforeShowSuggestItemChargeAssignStrMenu`. The example checks for a complete comma-delimited option rather than a substring of another option.

```al
using Microsoft.Finance.Currency;
using Microsoft.Inventory.Transfer;
using Microsoft.Purchases.Document;
using Microsoft.Purchases.History;
using Microsoft.Sales.History;

codeunit 50100 "Item Ch. Assign by Fairy Dust"
{
    var
        ByFairyDustTok: Label 'By Fairy Dust';

    local procedure AssignByFairyDustMenuText(): Text
    begin
        exit(ByFairyDustTok);
    end;

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Item Charge Assgnt. (Purch.)", 'OnBeforeShowSuggestItemChargeAssignStrMenu', '', false, false)]
    local procedure AddByFairyDustOnBeforeShowSuggestItemChargeAssignStrMenu(PurchLine: Record "Purchase Line"; var SuggestItemChargeMenuTxt: Text; var SuggestItemChargeMessageTxt: Text; var Selection: Integer)
    begin
        if StrPos(',' + SuggestItemChargeMenuTxt + ',', ',' + AssignByFairyDustMenuText() + ',') = 0 then begin
            if SuggestItemChargeMenuTxt <> '' then
                SuggestItemChargeMenuTxt += ',';
            SuggestItemChargeMenuTxt += AssignByFairyDustMenuText();
            // Select the appended option without assuming a fixed menu position.
            Selection := StrLen(DelChr(SuggestItemChargeMenuTxt, '=', DelChr(SuggestItemChargeMenuTxt, '=', ','))) + 1;
        end;
    end;
}
```

## Add the custom allocation method

Add the following procedures inside the same codeunit, before its closing brace. The helper uses quantity multiplied by **Fairy Dust** as each line's allocation basis and skips invoiced purchase lines.

The example qualifies record fields explicitly rather than using the deprecated `with` statement. Learn more about this syntax change in [Deprecating explicit and implicit with statements](devenv-deprecating-with-statements-overview.md).

```al
    local procedure AssignByFairyDust(var ItemChargeAssignmentPurch: Record "Item Charge Assignment (Purch)"; Currency: Record Currency; TotalQtyToAssign: Decimal; TotalAmtToAssign: Decimal)
    var
        TempItemChargeAssgntPurch: Record "Item Charge Assignment (Purch)" temporary;
        LineArray: array[2] of Decimal;
        TotalFairyDust: Decimal;
        QtyRemaining: Decimal;
        AmountRemaining: Decimal;
    begin
        // copy lines to temp variable and calculate total Fairy Dust
        repeat
            if not ItemChargeAssignmentPurch.PurchLineInvoiced then begin
                TempItemChargeAssgntPurch.Init();
                TempItemChargeAssgntPurch := ItemChargeAssignmentPurch;
                TempItemChargeAssgntPurch.Insert(false);
                GetItemValues(TempItemChargeAssgntPurch, LineArray);
                TotalFairyDust += (LineArray[2] * LineArray[1]);
            end;
        until ItemChargeAssignmentPurch.Next = 0;

        if TempItemChargeAssgntPurch.Findset(true) then
            repeat
                // Calculate Fairy Dust to assign to the line
                GetItemValues(TempItemChargeAssgntPurch, LineArray);
                if TotalFairyDust <> 0 then
                    TempItemChargeAssgntPurch."Qty. to Assign" :=
                      (TotalQtyToAssign * LineArray[2] * LineArray[1]) / TotalFairyDust + QtyRemaining
                else
                    TempItemChargeAssgntPurch."Qty. to Assign" := 0;

                // Assign Fairy Dust to the line and calculate the remaining Fairy Dust to assign
                ItemChargeAssignmentPurch.Get(
                  TempItemChargeAssgntPurch."Document Type",
                  TempItemChargeAssgntPurch."Document No.",
                  TempItemChargeAssgntPurch."Document Line No.",
                  TempItemChargeAssgntPurch."Line No.");
                ItemChargeAssignmentPurch."Qty. to Assign" := Round(TempItemChargeAssgntPurch."Qty. to Assign", 0.00001);
                ItemChargeAssignmentPurch."Amount to Assign" :=
                  ItemChargeAssignmentPurch."Qty. to Assign" * ItemChargeAssignmentPurch."Unit Cost" + AmountRemaining;
                AmountRemaining := ItemChargeAssignmentPurch."Amount to Assign" -
                  Round(ItemChargeAssignmentPurch."Amount to Assign", Currency."Amount Rounding Precision");
                QtyRemaining := TempItemChargeAssgntPurch."Qty. to Assign" - ItemChargeAssignmentPurch."Qty. to Assign";
                ItemChargeAssignmentPurch."Amount to Assign" :=
                  Round(ItemChargeAssignmentPurch."Amount to Assign", Currency."Amount Rounding Precision");
                ItemChargeAssignmentPurch."Qty. to Handle" :=
                  ItemChargeAssignmentPurch."Qty. to Assign";
                ItemChargeAssignmentPurch."Amount to Handle" :=
                  ItemChargeAssignmentPurch."Amount to Assign";
                ItemChargeAssignmentPurch.Modify(false);

            until TempItemChargeAssgntPurch.Next = 0;
        TempItemChargeAssgntPurch.DeleteAll(false);
    end;

    procedure GetItemValues(TempItemChargeAssgntPurch: Record "Item Charge Assignment (Purch)" temporary; var DecimalArray: array[2] of Decimal)
    var
        PurchaseLine: Record "Purchase Line";
        PurchRcptLine: Record "Purch. Rcpt. Line";
        ReturnShptLine: Record "Return Shipment Line";
        TransferRcptLine: Record "Transfer Receipt Line";
        SalesShptLine: Record "Sales Shipment Line";
        ReturnRcptLine: Record "Return Receipt Line";
    begin
        // Get the Fairy Dust for the line
        Clear(DecimalArray);
        case TempItemChargeAssgntPurch."Applies-to Doc. Type" of
            TempItemChargeAssgntPurch."Applies-to Doc. Type"::Quote,
            TempItemChargeAssgntPurch."Applies-to Doc. Type"::Order,
            TempItemChargeAssgntPurch."Applies-to Doc. Type"::Invoice,
            TempItemChargeAssgntPurch."Applies-to Doc. Type"::"Return Order",
            TempItemChargeAssgntPurch."Applies-to Doc. Type"::"Credit Memo":
                begin
                    PurchaseLine.Get(
                        TempItemChargeAssgntPurch."Applies-to Doc. Type",
                        TempItemChargeAssgntPurch."Applies-to Doc. No.",
                        TempItemChargeAssgntPurch."Applies-to Doc. Line No.");
                    DecimalArray[1] := PurchaseLine.Quantity;
                    DecimalArray[2] := PurchaseLine."Fairy Dust";
                end;
            TempItemChargeAssgntPurch."Applies-to Doc. Type"::Receipt:
                begin
                    PurchRcptLine.Get(TempItemChargeAssgntPurch."Applies-to Doc. No.", TempItemChargeAssgntPurch."Applies-to Doc. Line No.");
                    DecimalArray[1] := PurchRcptLine.Quantity;
                    DecimalArray[2] := PurchRcptLine."Fairy Dust";
                end;

            TempItemChargeAssgntPurch."Applies-to Doc. Type"::"Return Receipt":
                begin
                    ReturnRcptLine.Get(TempItemChargeAssgntPurch."Applies-to Doc. No.", TempItemChargeAssgntPurch."Applies-to Doc. Line No.");
                    DecimalArray[1] := ReturnRcptLine.Quantity;
                    DecimalArray[2] := ReturnRcptLine."Fairy Dust";
                end;
            TempItemChargeAssgntPurch."Applies-to Doc. Type"::"Return Shipment":
                begin
                    ReturnShptLine.Get(TempItemChargeAssgntPurch."Applies-to Doc. No.", TempItemChargeAssgntPurch."Applies-to Doc. Line No.");
                    DecimalArray[1] := ReturnShptLine.Quantity;
                    DecimalArray[2] := ReturnShptLine."Fairy Dust";
                end;
            TempItemChargeAssgntPurch."Applies-to Doc. Type"::"Transfer Receipt":
                begin
                    TransferRcptLine.Get(TempItemChargeAssgntPurch."Applies-to Doc. No.", TempItemChargeAssgntPurch."Applies-to Doc. Line No.");
                    DecimalArray[1] := TransferRcptLine.Quantity;
                    DecimalArray[2] := TransferRcptLine."Fairy Dust";
                end;
            TempItemChargeAssgntPurch."Applies-to Doc. Type"::"Sales Shipment":
                begin
                    SalesShptLine.Get(TempItemChargeAssgntPurch."Applies-to Doc. No.", TempItemChargeAssgntPurch."Applies-to Doc. Line No.");
                    DecimalArray[1] := SalesShptLine.Quantity;
                    DecimalArray[2] := SalesShptLine."Fairy Dust";
                end;
        end;
    end;
```

> [!NOTE]
> This example follows the allocation pattern used by the native **By Weight** method. It rounds quantities to `0.00001` and amounts to the currency's rounding precision. Amounts are derived from allocated quantity and unit cost; the helper doesn't use `TotalAmtToAssign` to enforce an independent amount total. If the total allocation basis is zero, or no lines are eligible, nothing is allocated. Decide how your extension should handle these cases before using the example in production.

## Call the custom allocation method

Add the following `OnAssignItemCharges` subscriber inside the same codeunit. The `ItemChargesAssigned` flag means that your method handled the option; it doesn't prove that a nonzero allocation occurred.

```al
    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Item Charge Assgnt. (Purch.)", 'OnAssignItemCharges', '', false, false)]
    local procedure AssignByFairyDustOnAssignItemCharges(SelectionTxt: Text; var ItemChargeAssignmentPurch: Record "Item Charge Assignment (Purch)"; Currency: Record Currency; PurchaseHeader: Record "Purchase Header"; TotalQtyToAssign: Decimal; TotalAmtToAssign: Decimal; var ItemChargesAssigned: Boolean)
    begin
        // if item charges are already assigned, exit
        if ItemChargesAssigned then
            exit;
        // if the user did not choose 'By Fairy Dust', exit
        if SelectionTxt <> AssignByFairyDustMenuText() then
            exit;
        // assign item charges by fairy dust
        AssignByFairyDust(ItemChargeAssignmentPurch, Currency, TotalQtyToAssign, TotalAmtToAssign);
        // Mark this custom option as handled.
        ItemChargesAssigned := true;
    end;
```


## Related information

[Extending application areas](devenv-extending-application-areas.md)  
[Module System Application](/dynamics365/business-central/application/system-application/module/system-application)  
[Module Base Application](/dynamics365/business-central/application/base-application/module/base-application)  
