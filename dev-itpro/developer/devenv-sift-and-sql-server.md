---
title: "SIFT and SQL Server in Business Central"
description: Learn how Business Central uses indexed views to maintain SIFT totals in SQL Server, how key settings affect maintenance, and how to query aggregates.
ms.date: 12/09/2026
ms.topic: concept-article
author: jswymer
ai-usage: ai-assisted
---
# SIFT and SQL Server

A SumIndexField is associated with a key. The documented supported maximum is [20 SumIndexFields per key](devenv-object-specifications-limitations.md#specifications-for-tables). In this article, a key that has at least one SumIndexField is called a *SIFT key*.

> [!IMPORTANT]
> You can use normal fields of type `Decimal`, `Integer`, `BigInteger`, or `Duration` as SumIndexFields. You can't use FlowFields and FlowFilters as SumIndexFields. You can't use the system row-version field as a SumIndexField.

## How SIFT uses indexed views

[!INCLUDE[prod_short](includes/prod_short.md)] uses *indexed views* to maintain SIFT totals. An indexed view stores a computed result when you create a unique clustered index on the view. This materialized result can speed up data retrieval. SQL Server and Azure SQL Database support indexed views. To learn more, see [Create indexed views](/sql/relational-databases/views/create-indexed-views) and the [SQL Server documentation](/sql/sql-server/).

Business Central creates a schema-bound view for each maintained SIFT key and normally materializes the totals by creating a unique clustered index on the view. The [MaintainSIFTIndex property](properties/devenv-maintainsiftindex-property.md) defaults to `true`. If you change the property to `false` in the table definition, Business Central removes the corresponding SIFT view when you apply the schema change. This property is part of the table definition, not an AL setting that you toggle for an individual calculation.

SQL Server maintains a materialized view as the underlying table changes.

The generated view groups totals by the full SIFT key. For a key on `AccountNo` and `PostingDate`, it stores one aggregate for each distinct combination of account and date. A full calendar year can therefore contain up to 365 daily aggregates for an account, or 366 in a leap year. A yearly total combines the aggregates for the dates in the requested range.

The following simplified SQL example illustrates a SIFT key on `AccountNo` and `PostingDate` with `Amount` as a SumIndexField. The table and column names are illustrative. Business Central generates physical names for the relevant application, company, and database layout. Don't run this DDL against Business Central-managed tables.

For this illustration, assume that `dbo.GLEntry` already exists in the current database with these columns:

- `AccountNo` of type `nvarchar(20) NOT NULL`.
- `PostingDate` of type `date NOT NULL`.
- `Amount` of type `decimal(38,20) NOT NULL`.

The table and view must have the same owner. The view and index names must not already exist. Run the example with the permissions required to create the view and index.

The required `SET` options must also be correct when you create the base table, when you modify participating data, and when queries use the indexed view. `GO` separates batches in tools such as SQL Server Management Studio. When using an API, submit these batches separately.

```sql
SET ANSI_NULLS ON;
SET ANSI_PADDING ON;
SET ANSI_WARNINGS ON;
SET ARITHABORT ON;
SET CONCAT_NULL_YIELDS_NULL ON;
SET QUOTED_IDENTIFIER ON;
SET NUMERIC_ROUNDABORT OFF;
GO

CREATE VIEW dbo.[GLEntry$VSIFT$1]
WITH SCHEMABINDING
AS
SELECT
    [AccountNo],
    [PostingDate],
    COUNT_BIG(*) AS [RowCount],
    SUM([Amount]) AS [SUM$Amount]
FROM dbo.[GLEntry]
GROUP BY [AccountNo], [PostingDate];
GO

CREATE UNIQUE CLUSTERED INDEX [VSIFTIDX]
ON dbo.[GLEntry$VSIFT$1] ([AccountNo], [PostingDate]);
GO
```

The following AL code retrieves a total. This fragment assumes that `GLEntry` is declared as `Record "G/L Entry"`.

```al
GLEntry.SetCurrentKey("G/L Account No.", "Posting Date");
GLEntry.SetRange("G/L Account No.", '1110');
GLEntry.SetRange("Posting Date", DMY2Date(1, 1, 2007), DMY2Date(15, 12, 2007));
GLEntry.CalcSums(Amount);
```

The following illustrative query retrieves the total for the same account and date range from the materialized view. It assumes the same `SET` options and schema as the preceding SQL example. The outer `ISNULL` returns zero if no groups match.

```sql
DECLARE @AccountNo nvarchar(20) = N'1110';
DECLARE @FromDate date = DATEFROMPARTS(2007, 1, 1);
DECLARE @ToDate date = DATEFROMPARTS(2007, 12, 15);

SELECT ISNULL(SUM([SUM$Amount]), 0) AS [Amount]
FROM dbo.[GLEntry$VSIFT$1] WITH (NOEXPAND)
WHERE [AccountNo] = @AccountNo
  AND [PostingDate] >= @FromDate
  AND [PostingDate] <= @ToDate;
```

## Related information
[SumIndexField technology (SIFT)](devenv-sift-technology.md)  
[Tuning and tracing](devenv-sift-tuning-and-tracing.md)  
[SIFT and performance](devenv-sift-performance.md)  
[Migrating from SIFT to NCCI](devenv-migrating-from-sift-to-ncci.md)  
