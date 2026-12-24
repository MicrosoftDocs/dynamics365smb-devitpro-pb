---
title: Query Data Item Links and Joins in Business Central
description: Link and join data items in Business Central AL queries, compare five join types, and understand their datasets with SQL examples.
ms.date: 12/23/2026
ms.topic: how-to
author: jswymer
ai-usage: ai-assisted
---
# Linking and joining data items to define the query dataset

[!INCLUDE[prod_short](includes/prod_short.md)] queries enable you to retrieve records from one or more tables and combine the specific records into rows in a single dataset. In AL, each table is specified as a data item. The data included in the dataset is a result of how the data items are linked and joined together.

> [!TIP]
> The concept of linking and joining data items in AL is similar to Join clauses in SQL Select statements on tables in SQL Server. For those familiar with SQL Joins, when describing links and joins in AL, this article provides the equivalent SQL SELECT statement in most cases.

## Sample tables and query

To demonstrate data item links and joins, this article uses the following sample tables and query.

The result tables illustrate SQL join results. In these tables, `null` means that no row matches on that side of the join. AL query columns expose the default value for their data type instead, such as an empty string for `Code` or `Text` and `0` for numeric fields.

### Salesperson/Purchaser table

The `Salesperson/Purchaser` table contains a list of salespersons. Each salesperson is identified by a unique code. The following table is a simplified version of the table for demonstration purposes.

|Code|Name|
|----------|----------|
|AA|Annette|
|BB|Bart|
|DD|Debra|
|JJ|John|

### Sales Header table

The `Sales Header` table stores sales documents, including orders. You identify documents by `Document Type` and `No.`, not by number alone. Each document includes a customer name and you can assign a salesperson through `Salesperson Code`.

The following four rows represent simplified sales orders used throughout this article. The query object in the following example doesn't filter `Document Type`, so running it against actual company data can also return other sales document types.

|No.|Sell-to Customer Name|Salesperson Code|
|--------|------------------------------|-----------------------|
|1000|Autohaus|AA|
|2000|Blanemark|DD|
|3000|Candoxy|JJ|
|4000|New Concepts||

### Sample query

The following query object links `Sales Header` with `Salesperson/Purchaser` on the `Salesperson Code` and `Code` fields, as specified by the [DataItemLink property](properties/devenv-dataitemlink-query-property.md). In this example, the [SqlJoinType property](properties/devenv-sqljointype-property.md) is `InnerJoin`.

```AL
query 50100 "Sample Query"
{
    QueryType = Normal;
    Caption = 'Sales Overview';

    elements
    {
        dataitem(Salesperson_Purchaser; "Salesperson/Purchaser")
        {
            column(Salesperson; Name)
            {

            }
            dataitem(Sales_Header; "Sales Header")
            {
                DataItemLink = "Salesperson Code" = Salesperson_Purchaser.Code;
                // Change SqlJoinType to LeftOuterJoin, InnerJoin, RightOuterJoin, FullOuterJoin, or CrossJoin.
                // For CrossJoin, also remove DataItemLink.
                SqlJoinType = InnerJoin;

                column(Order_Number; "No.")
                {

                }
                column(Sell_to_Customer; "Sell-to Customer Name")
                {

                }
            }
        }
    }
}
```

## How to link and join data items

When you add data items to a query object in AL, you define them in a specific hierarchy, one after another. Each lower data item is embedded within the definition of the upper data item. The order of the data items determines the sequence in which data items are linked and joined to produce the results in the dataset.

For a linked join, set [DataItemLink](properties/devenv-dataitemlink-query-property.md) on the lower data item and choose [SqlJoinType](properties/devenv-sqljointype-property.md) there. If you omit `SqlJoinType`, the default is `LeftOuterJoin`. For `CrossJoin`, don't set `DataItemLink`.


<!--

-   The DataItemLink property links one or more columns of the lower data item to the upper data item by associating a field in the lower table with a common field in the upper table.
  
-   The SqlJoinType property determines which records to combine into the results, based on the values of the fields that are linked by the DataItemLink property.  

    By default, the SqlJoinType property is set to **Left Outer Join**.  The remainder of this article desribes the 
-->

> [!NOTE]
> Some examples use explicit `JOIN ... ON` syntax, while others use a `WHERE` condition to express the same inner join. We recommend explicit joins because they separate join conditions from filters. Don't assume that syntax alone makes an equivalent query faster. Learn more about join syntax and optimization in [Joins in SQL Server](/sql/relational-databases/performance/joins).

### Set the DataItemLink property

The [DataItemLink property](properties/devenv-dataitemlink-query-property.md) associates fields in the lower data item's source table with fields in an upper data item's source table. For example, `Code` in `Salesperson/Purchaser` and `Salesperson Code` in `Sales Header` identify the salesperson. Set `DataItemLink` on the `Sales_Header` data item as follows:

```AL
DataItemLink = "Salesperson Code" = Salesperson_Purchaser.Code;
```

`DataItemLink` defines an equality comparison between the linked fields. Each pair of matching records can produce a row in the dataset. Use [SqlJoinType](properties/devenv-sqljointype-property.md) to control whether records without a match are also included.
<!--
The basic steps for linking and joining two data items are as follows:

1. First, two data items are *linked* together by associating a field in the table of one data item with a common field in the table of the other data item.
2. Then, records of the tables are combined into a dataset by *joining* the data items. There are several different join types that control which records that included in the resulting dataset depending on whether or not the values of the linked fields match.

> [!TIP]
> The concept of linking and joining data items in AL is similar to Join clauses in SQL Select statements on tables in SQL Server. If you are familiar with SQL Joins, when describing links and joins in AL, this article provides the equivalent SQL SELECT statement in most cases.-->

### Set the SqlJoinType property

The [SqlJoinType property](properties/devenv-sqljointype-property.md) determines which matching and unmatched records to include in the dataset, based on the fields linked by `DataItemLink`. If you omit `SqlJoinType`, the default is `LeftOuterJoin`.

> [!TIP]
> SQL joins designate tables as left or right. In AL query objects, data items are arranged vertically. The *left* table corresponds to the upper data item, and the *right* table corresponds to the lower data item.

### Linking more than two data items

A query links data items in the order that they appear in AL, starting from the top and then working downward. When you have more than two data items, lower data items link to the resulting dataset of the linked data items above them. For example, when you link the first two data items, the query generates a dataset. When you add another data item, you link it to the dataset of the first linked pair of data items, where it applies the conditions that you specify by using the [DataItemLink Property](properties/devenv-dataitemlink-query-property.md) and [SqlJoinType Property](properties/devenv-sqljointype-property.md). The following code adds another data item to the sample query:


```AL
query 50100 "Sample Query"
{
    QueryType = Normal;
    Caption = 'Sales Overview';

    elements
    {
        dataitem(Salesperson_Purchaser; "Salesperson/Purchaser")
        {
            column(Salesperson; Name)
            {

            }
            dataitem(Sales_Header; "Sales Header")
            {
                DataItemLink = "Salesperson Code" = Salesperson_Purchaser.Code;
                SqlJoinType = InnerJoin;

                column(Order_Number; "No.")
                {

                }
                column(Sell_to_Customer; "Sell-to Customer Name")
                {

                }
                dataitem(Sales_Line; "Sales Line")
                {
                    DataItemLink = "Document Type" = Sales_Header."Document Type",
                                   "Document No." = Sales_Header."No.";
                }
            }
        }
    }
}
```

This example links each sales line to its own header by both document type and document number. Linking only `Sell-to Customer No.` would also match lines from other documents for the same customer. The `Sales_Line` data item adds no output columns in this example. It illustrates another nesting level and uses the default `LeftOuterJoin`.

Continue nesting additional data items in a single chain. A query data item can contain at most one nested data item. The query doesn't support sibling branches, such as two data items directly under the same parent.

A lower data item's `DataItemLink` can refer to an earlier ancestor, not only its immediate parent. A single chain isn't equivalent to independent parallel sections: check its relationships and the number of rows it produces.


<!--   
 ![Query Designer inner join.](media/QueryJoin_InnerJoin.png "QueryJoin\_InnerJoin")  

## How Data Item Links Work  

When you add data items in AL, they are arranged in a hierarchy, one after another, where the lower dat item is embedded withing the upper dataitem.  The order of the data items determines the sequence in which data items are linked. In SQL SELECT statements, this hierarchy corresponds to designating tables as left and right, where the upper data item would be on the left and the lower data item would be on the right.  
  
 To create a link between two data items in Query Designer, you set the DataItemLink property and the DataItemLinkType property on the lower data item in Query Designer.  
  
-   The DataItemLink property links one or more columns of the lower data item table to the upper data item table.  
  
-   The SqlJoinType property determines which records to include in the results based on the value of fields in the columns that are linked by the DataItemLink property.  
  
> [!NOTE]  
>  By default, the SqlJoinType property is set to **Left Outer Join**.  
  
 For example, the following illustration shows the Query Designer and **Properties** window for linking the Sales Header table to the Salesperson/Purchaser table. You set the DataItemLink property and the DataItemLinkType property on the Sales Header data item because it's the lower data item in Query Designer.  
  
 ![Query Designer showing link between 2 data items.](media/NAV_Query_Designer_Sample_DataItemLink.png "NAV\_Query\_Designer\_Sample\_DataItemLink")  
  
### Linking More Than Two Data Items
  
A query links data items in the order that they appear in Query Designer, starting from the top and then working downward. When you have more than two data items, subsequent data items are linked to the resulting dataset of the linked data items above it. For example, when you link the first two data items, the query generates a dataset. When you add another data item, the data item is linked to the dataset of the first linked pair of data items, where it applies the conditions that are specified by its DataItemLink property and DataItemLinkType property. The following illustration shows an example with three data items.  
  
 ![Query Designer showing 3 data item links.](media/NAV_Query_Designer_Sample_3_DataItemLink.png "NAV\_Query\_Designer\_Sample\_3\_DataItemLink")  
  
 This pattern continues for each additional data item.  


## Setting the DataItemLink Property

 The DataItemLink property sets up a reference between one or more columns of the data item tables for combining records. In a query, two data item tables typically will have columns that have values that are common to both tables. For example, the Salesperson table and Sales Header table have the Code column and Salesperson\_Code column in common. To create a link between these two tables, you could add the following value in the DataItemLink property of the **Sales Header** data item.  
  
|Field|Reference DataItem|Reference Field|  
|-----------|------------------------|---------------------|  
|Salesperson code|Salesperson\_Purchaser|Code|  
  
 The DataItemLink property sets up "equal to" \(=\) comparison condition between two columns of the data items. When the query is run, the query compares each row of the two data items to find records that having matching values for the columns. Records that have matching column values are combined into a row in the resulting dataset. In some cases, there will be records that don't have matching values. You use the DataItemLinkType property to include records that don't have matching column values.  
  
## Setting Up the DataItemLinkType Property

 You use the data item link type to limit the records that are included in the resulting dataset based on the conditions of the DataItemLink property. You have the following options from which to choose:  
  
-   Exclude Row If No Match  
  
-   Use Default Values If No Match  
  
-   SQL Advanced Options  
  
     The SQL Advanced Options provide alternatives to **Always Include** and **Include Matches Only** that correspond to joins in SQL SELECT statements. For more information, see [SQL Advanced Options for Data Item Link Types](SQL-Advanced-Options-for-Data-Item-Link-Types.md).  
 
### Exclude Row If No Match  
 The resulting dataset of the **Exclude Row If No Match** link type contains only records from both data item tables that have matching values for the columns that are linked by the DataItemLink property. The query finds the records from each data item that have matching column values, and then, for each pair of records, a row is added to the dataset that includes the columns from the two data items.  
  
 For example, the following table shows the resulting dataset of the sample query when the DataItemLinkType property is set to **Exclude Row If No Match**.  
  
|Name|No|Sell\_to\_Customer\_Name|  
|----------|--------|------------------------------|  
|Annette|1000|Autohaus|  
|Debra|2000|Blanemark|  
|John|3000|Candoxy|  
  
 The records for **Bart** in the Salesperson table and **New Concepts** in the Sales Header table don't have matching records in the opposing table, so they are excluded from the resulting dataset.  
  
### Use Default Values If No Match  
 The resulting dataset of the **Use Default Values If No Match** link type contains all the records from the upper data item or data items; even if a record does not have a matching value in the linked column of lower data item as specified by the DataItemLink property. For each record in the upper data item, the query adds a row in the dataset that combines columns from the upper and lower data item. When a record does not have a matching record in the lower data item, the columns from the lower data item include the default value for the data type of the table field that specifies the column. For example, if the field has an integer data type, then the default value is 0.  
  
 For example, the following table shows the resulting dataset of the sample query when the DataItemLinkType property is set to **Use Default Values If No Match**.  
  
|Name|No|Sell\_to\_Customer\_Name|  
|----------|--------|------------------------------|  
|Annette|1000|Autohaus|  
|Bart|null|null|  
|Debra|2000|Blanemark|  
|John|3000|Candoxy|  
  
 The record for **Bart** in the Salesperson table does not have a matching record in the Sales Header table, so a row is included but the columns from the Sale Header table are given a null value. The record in the Sale Header table for **New Concepts** is not included in the resulting dataset because it does not have a matching column in the Salesperson table.  
 -->

## <a name="InnerJoin"></a>Match records with an inner join

`InnerJoin` combines records whose linked fields match. It uses equality comparisons defined by [DataItemLink](properties/devenv-dataitemlink-query-property.md) on the lower data item.

-   Each pair of matching records is combined into a row in the dataset.

- Records from either table without a matching record in the other table are excluded.

 The following illustration shows an `InnerJoin` type between tables A and B. The shaded area indicates the records that are included in the resulting dataset.

:::image type="content" source="media/NAV_Query_SQL_Inner_Join.png" alt-text="Diagram of two overlapping sets with only their intersection shaded to represent rows matched by an inner join.":::

### Dataset example

The following table shows the resulting dataset for an `InnerJoin` between the `Sales Header` and `Salesperson/Purchaser` tables in the sample query.

|Salesperson|Order_Number|Sell\_to\_Customer|
|----------|----------------------------|------------------------------|
|Annette|1000|Autohaus|
|Debra|2000|Blanemark|
|John|3000|Candoxy|

`Bart` in `Salesperson/Purchaser` and `New Concepts` in `Sales Header` have no matching records in the other table, so they're excluded.

### SQL SELECT statement for inner join

To specify an inner join with an SQL statement, use either of the following approaches:

- Use a `WHERE` clause.
- Use the `INNER JOIN` condition with an `ON` clause.

The following two examples show how to create an inner join on the `Salesperson/Purchaser` and `Sales Header` tables with SQL statements. These two statements result in the same dataset.

```sql
SELECT "Salesperson/Purchaser".Name, "Sales Header"."No.", "Sales Header"."Sell-to Customer Name"
FROM "Salesperson/Purchaser" INNER JOIN "Sales Header"
  ON "Salesperson/Purchaser".Code = "Sales Header"."Salesperson Code"
```

```sql
SELECT "Salesperson/Purchaser".Name, "Sales Header"."No.", "Sales Header"."Sell-to Customer Name"
FROM "Salesperson/Purchaser", "Sales Header"
WHERE "Salesperson/Purchaser".Code = "Sales Header"."Salesperson Code"
```

## <a name="LeftOuterJoin"></a>Preserve the left side with a left outer join

A `LeftOuterJoin` includes every record from the upper data item's table, even if it has no matching record in the lower table for the fields specified by [DataItemLink](properties/devenv-dataitemlink-query-property.md).

- For each record in the upper data item, a row is added in the dataset that combines columns from the upper and lower data item.

- When a record in the upper data item has no match, the SQL columns from the lower data item are `NULL`. AL returns the corresponding data-type defaults.

> [!NOTE]
> A [DataItemTableFilter](properties/devenv-dataitemtablefilter-property.md) on a normal field of the lower data item is applied to the joined result. An upper record isn't returned if it has no matching record that passes the filter. That includes an upper record that has no matching record at all.

 The following illustration shows a `LeftOuterJoin` type between tables A and B. The shaded area indicates the records that are included in the resulting dataset. In the sample query, the `Salesperson/Purchaser` table is considered the left table.

:::image type="content" source="media/NAV_Query_SQL_Left_Outer_Join.png" alt-text="Diagram of two overlapping sets with the entire left set shaded to represent rows preserved by a left outer join.":::

### Dataset example

The following table shows the resulting dataset for a `LeftOuterJoin` between the `Sales Header` and `Salesperson/Purchaser` tables in the sample query.

|Salesperson|Order_Number|Sell\_to\_Customer|
|----------|--------|------------------------------|
|Annette|1000|Autohaus|
|Bart|null|null|
|Debra|2000|Blanemark|
|John|3000|Candoxy|

`Bart` has no matching record in `Sales Header`, so the SQL result includes a row with `null` for the header columns. `New Concepts` isn't included because its salesperson code doesn't match a record in `Salesperson/Purchaser`.

### SQL SELECT statement for left outer join

 To specify a left outer join with an SQL statement, use the `LEFT OUTER JOIN` condition.

 The following example shows how to create a left outer join on the `Salesperson/Purchaser` and `Sales Header` tables by using a SQL statement.

```sql
SELECT "Salesperson/Purchaser".Name, "Sales Header"."No.", "Sales Header"."Sell-to Customer Name"
FROM "Salesperson/Purchaser" LEFT OUTER JOIN "Sales Header"
  ON "Salesperson/Purchaser".Code = "Sales Header"."Salesperson Code"
```

## <a name="RightOuterJoin"></a>Preserve the right side with a right outer join

A `RightOuterJoin` includes every record from the lower data item's table, even if it has no matching record in the upper table for the fields specified by [DataItemLink](properties/devenv-dataitemlink-query-property.md).

-   For each record in the lower data item, a row is added in the dataset that combines columns from the lower and upper data item tables.

- When a record in the lower data item has no match, the SQL columns from the upper data item are `NULL`. AL returns the corresponding data-type defaults.

 The following illustration shows a `RightOuterJoin` type between tables A and B. The shaded area indicates the records that are included in the resulting dataset.

:::image type="content" source="media/NAV_Query_SQL_Right_Outer_Join.png" alt-text="Diagram of two overlapping sets with the entire right set shaded to represent rows preserved by a right outer join.":::

### Dataset example

The following table shows the resulting dataset for a `RightOuterJoin` between the `Salesperson/Purchaser` table and `Sales Header` table in the sample query. The `Sales Header` table is considered the right table.

|Salesperson|Order_Number|Sell\_to\_Customer|
|----------|--------|------------------------------|
|Annette|1000|Autohaus|
|Debra|2000|Blanemark|
|John|3000|Candoxy|
|null|4000|New Concepts|

`New Concepts` has no matching salesperson, so the SQL result includes its document with `null` for the salesperson column. `Bart` isn't included because no `Sales Header` record has salesperson code `BB`.

### SQL SELECT statement for right outer join

To specify a right outer join with an SQL statement, use the `RIGHT OUTER JOIN` condition.

The following example shows how to create a right outer join on the `Salesperson/Purchaser` and `Sales Header` tables by using a SQL statement.

```sql
SELECT "Salesperson/Purchaser".Name, "Sales Header"."No.", "Sales Header"."Sell-to Customer Name"
FROM "Salesperson/Purchaser" RIGHT OUTER JOIN "Sales Header"
  ON "Salesperson/Purchaser".Code = "Sales Header"."Salesperson Code"
```

## <a name="FullOuterJoin"></a>Preserve both sides with a full outer join

 A `FullOuterJoin` contains all the records from the upper data item table, and all records from the lower data item, including records that don't have a matching value for columns that are linked by the [DataItemLink Property](properties/devenv-dataitemlink-query-property.md).

- Each pair of records with matching linked values forms one row in the dataset.

- An unmatched record from the upper data item is included with `NULL` for columns from the lower data item in the SQL result. AL returns the corresponding data-type defaults.

- An unmatched record from the lower data item is included with `NULL` for columns from the upper data item in the SQL result. AL returns the corresponding data-type defaults.

 The following illustration shows a `FullOuterJoin` type between tables A and B. The shaded area indicates the records that are included in the resulting dataset.

:::image type="content" source="media/NAV_Query_SQL_Full_Outer_Join.png" alt-text="Diagram of two overlapping sets with both complete sets shaded to represent rows preserved by a full outer join.":::

### Dataset example

The following table shows the resulting dataset for a full outer join between the `Sales Header` and `Salesperson/Purchaser` tables in the sample query.

|Salesperson|Order_Number|Sell\_to\_Customer|
|----------|--------|------------------------------|
|Annette|1000|Autohaus|
|Bart|null|null|
|Debra|2000|Blanemark|
|John|3000|Candoxy|
|null|4000|New Concepts|

`Bart` and `New Concepts` each have a separate row because they have no match on the other side. The SQL result uses `null` for each missing side.

### SQL SELECT statement for full outer join
 To specify a full outer join with an SQL statement, use the `FULL OUTER JOIN` condition.

 The following example shows how to create a full outer join on the `Salesperson/Purchaser` and `Sales Header` tables by using a SQL statement.

```sql
SELECT "Salesperson/Purchaser".Name, "Sales Header"."No.", "Sales Header"."Sell-to Customer Name"
FROM "Salesperson/Purchaser" FULL OUTER JOIN "Sales Header"
  ON "Salesperson/Purchaser".Code = "Sales Header"."Salesperson Code"
```

## <a name="CrossJoin"></a>Combine every pair with a cross join

A `CrossJoin` combines every row from the upper data item's table with every row from the lower table. This combination is also called a Cartesian product. A cross join doesn't compare fields, so omit [DataItemLink](properties/devenv-dataitemlink-query-property.md).

### Dataset example

The following table shows the resulting dataset for a `CrossJoin` between the `Sales Header` and `Salesperson/Purchaser` tables in the sample query.

|Salesperson|Order_Number|Sell\_to\_Customer|
|----------|--------|------------------------------|
|Annette|1000|Autohaus|
|Annette|2000|Blanemark|
|Annette|3000|Candoxy|
|Annette|4000|New Concepts|
|Bart|1000|Autohaus|
|Bart|2000|Blanemark|
|Bart|3000|Candoxy|
|Bart|4000|New Concepts|
|Debra|1000|Autohaus|
|Debra|2000|Blanemark|
|Debra|3000|Candoxy|
|Debra|4000|New Concepts|
|John|1000|Autohaus|
|John|2000|Blanemark|
|John|3000|Candoxy|
|John|4000|New Concepts|

### SQL SELECT statement for cross join
 To specify a cross join with a SQL statement, you can do either of the following:

-   Use the `CROSS JOIN` condition

-   Create an implicit join, which has no join condition, without using a WHERE clause

 The following examples show how to create a cross join of the `Salesperson/Purchaser` and `Sales Header` tables by using SQL statements.

```sql
SELECT "Salesperson/Purchaser".Name, "Sales Header"."No.", "Sales Header"."Sell-to Customer Name"
FROM "Salesperson/Purchaser" CROSS JOIN "Sales Header"
```

```sql
SELECT "Salesperson/Purchaser".Name, "Sales Header"."No.", "Sales Header"."Sell-to Customer Name"
FROM "Salesperson/Purchaser", "Sales Header"
```

## Related information

[Query object](devenv-query-object.md)  
[Filtering queries](devenv-query-filters.md)  
[Aggregating data](devenv-query-totals-grouping.md)  
