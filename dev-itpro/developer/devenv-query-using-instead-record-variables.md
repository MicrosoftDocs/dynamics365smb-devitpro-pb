---
title: "Using Queries Instead of Record Variables"
description: Learn how to replace nested record reads with a query in Business Central while preserving filters, grouped quantities, sort order, and row limits.
ms.date: 12/07/2026
ms.topic: concept-article
author: jswymer
ai-usage: ai-assisted
---

# Using queries instead of record variables

When you read records from multiple tables in Business Central, consider using a query instead of nested record loops. A query can simplify AL code and improve retrieval performance. Measure performance with representative data before choosing an approach.

The following examples summarize sale quantities by item and posting date. Both approaches output up to five complete groups, ordered by item number and posting date. Compare them on the same unchanged source data, in the same company and permission context.

Both procedures require a sample-local `OutputData` procedure in the surrounding codeunit. Give it these parameters: `Approach: Integer`, `ItemNo: Code[20]`, `ItemDescription: Text[100]`, `PostingDate: Date`, and `Quantity: Decimal`. Use the same processing for both approaches. The first argument identifies the approach: `1` for record variables and `2` for the query. The remaining arguments contain the grouped values. Don't change the source data in `OutputData` while comparing results.

## Code example using record variables

The following procedure uses the `Item` table 27 and `Item Ledger Entry` table 32 to summarize item movements where `Entry Type` equals `Sale`. Each completed group's item number, description, posting date, and negated total quantity are passed to `OutputData`.

Add this procedure to a codeunit. The `HasGroup` variable tracks whether a group has entries. The procedure stops after it outputs the fifth complete group.

```al
local procedure ReadWithRecords()
var
    Item: Record Item;
    ItemLedgerEntry: Record "Item Ledger Entry";
    Count: Integer;
    PrevDate: Date;
    TotalQty: Decimal;
    HasGroup: Boolean;
begin
    Count := 0;
    Item.Reset();
    Item.SetCurrentKey("No.");
    Item.Ascending(true);
    if Item.FindSet() then
        repeat
            HasGroup := false;
            TotalQty := 0;
            ItemLedgerEntry.Reset();
            ItemLedgerEntry.SetCurrentKey("Item No.", "Posting Date");
            ItemLedgerEntry.Ascending(true);
            ItemLedgerEntry.SetRange("Item No.", Item."No.");
            ItemLedgerEntry.SetRange("Entry Type", ItemLedgerEntry."Entry Type"::Sale);
            if ItemLedgerEntry.FindSet() then
                repeat
                    if HasGroup and (ItemLedgerEntry."Posting Date" <> PrevDate) then begin
                        OutputData(1, Item."No.", Item.Description, PrevDate, -TotalQty);
                        Count := Count + 1;
                        if Count = 5 then
                            exit;
                        TotalQty := 0;
                    end;
                    PrevDate := ItemLedgerEntry."Posting Date";
                    TotalQty := TotalQty + ItemLedgerEntry.Quantity;
                    HasGroup := true;
                until ItemLedgerEntry.Next() = 0;
            if HasGroup then begin
                OutputData(1, Item."No.", Item.Description, PrevDate, -TotalQty);
                Count := Count + 1;
            end;
        until (Item.Next() = 0) or (Count = 5);
end;
```

## Corresponding query implementation

The following query and invocation produce the same grouped values as the record example under the comparison conditions above. The `DataItemLink` matches the record loop's range on `Item No.`. `InnerJoin` excludes items without matching sales entries. `Method = Sum` replaces the `TotalQty` accumulation, and the nonaggregated columns define the groups.

The explicit `OrderBy` matches the record example's item number and posting date order.

```al
query 50100 "Item Movements Query"
{
    QueryType = Normal;
    OrderBy = ascending(No_, Posting_Date);

    elements
    {
        // Corresponds to the Item record variable.
        dataitem(Item; Item)
        {
            column(No_; "No.")
            {
            }
            column(Description; Description)
            {
            }

            // Corresponds to the ItemLedgerEntry record variable.
            dataitem(Item_Ledger_Entry; "Item Ledger Entry")
            {
                DataItemLink = "Item No." = Item."No.";
                SqlJoinType = InnerJoin;

                filter(Entry_Type; "Entry Type")
                {
                }
                column(Posting_Date; "Posting Date")
                {
                }
                column(Sum_Quantity; Quantity)
                {
                    Method = Sum;
                }
            }
        }
    }
}
```

Add the following procedure to the codeunit to run the query.

```al
local procedure ReadWithQuery()
var
    ItemMovements: Query "Item Movements Query";
begin
    Clear(ItemMovements);
    ItemMovements.TopNumberOfRows(5);
    ItemMovements.SetRange(Entry_Type, Enum::"Item Ledger Entry Type"::Sale);
    ItemMovements.Open();
    while ItemMovements.Read() do
        OutputData(2, ItemMovements.No_, ItemMovements.Description,
            ItemMovements.Posting_Date, -ItemMovements.Sum_Quantity);
    ItemMovements.Close();
end;
```

The `ItemMovements.TopNumberOfRows(5)` call limits the dataset to at most five grouped rows in the query's sort order. This limit matches the record example's limit of five completed output groups.

Both approaches pass the negative of the group's summed `Quantity` to `OutputData`. The query procedure calls `Close` after reading its results.

## Related information

[Query object](devenv-query-object.md)  
[Linking and joining data items](devenv-query-links-joins.md)  
[Aggregating data in query objects](devenv-query-totals-grouping.md)  
[Filtering data in query objects](devenv-query-filters.md)  
[Query.SetRange method](methods-auto/query/queryinstance-setrange-method.md)  
[Query.Open method](methods-auto/query/queryinstance-open-method.md)  
[Query.TopNumberOfRows method](methods-auto/query/queryinstance-topnumberofrows-method.md)  
[API query type](devenv-api-querytype.md)  
[Developing extensions](devenv-dev-overview.md)  
[AL development environment](devenv-reference-overview.md)  
