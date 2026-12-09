---
title: "Query Objects in Business Central"
description: Choose normal or API query objects in Business Central. Learn how to filter results, read rows in AL, publish endpoints, and export data.
ms.date: 12/07/2026
ms.topic: overview
author: jswymer
ai-usage: ai-assisted
---

# Queries in Business Central

Queries retrieve data from one or more tables in [!INCLUDE[d365fin_long_md](includes/d365fin_long_md.md)] and combine it into rows and columns in a single dataset. The tables must use the same supported data source. Queries can also calculate sums and averages, optionally grouped by other columns.

## Choose a query type

There are two types of query objects: normal and API.

- A normal query retrieves business data and can display it in the client. Learn more about defining normal queries in [Query object](devenv-query-object.md).
- An API query generates read-only web service endpoints. API queries aren't supported for displaying data in the Business Central user interface. They can join tables that use the same supported data source. Learn more about defining API queries in [API query type](devenv-api-querytype.md).

### Query usage scenarios

The following examples show how you can use queries in your [!INCLUDE[prod_short](includes/prod_short.md)] application.

- Let users analyze a normal query's data in *data analysis* mode. Learn more about analysis mode in [Analyze query data using analysis mode](/dynamics365/business-central/analysis-mode?toc=/dynamics365/business-central/dev-itpro/toc.json).

- Expose a normal query as a read-only OData V4 web service on the **Web Services** page. You can also register pages and codeunits there, but supported protocols and operations differ. Queries don't support SOAP. Codeunits expose operations rather than query-like OData entity sets. Other applications can consume the query data through its endpoint.

- Use query results as the data source for a custom page. Copy the results into a temporary table and use that table as the page's source.

- Retrieve data for a report. Declare a query variable and read its rows in report code. The variable can be global, but it doesn't have to be. Expose the values through report columns, for example by populating a temporary table used by a report data item. Learn more about report datasets in [Defining a report dataset](devenv-report-dataset.md).

- Calculate sums and averages. Learn more about calculations and grouping in [Query totals and grouping](devenv-query-totals-grouping.md).

- Replace nested record loops to retrieve data or detect duplicate records through grouping. Learn more about replacing loops in [Using queries instead of record variables](devenv-query-using-instead-record-variables.md).

- Read query results to populate a chart's data.

- Export query data as XML or CSV to integrate with external applications. Use an `OutStream` overload for stream-based export, including Business Central online. Learn more about stream exports in [Query.SaveAsXml](methods-auto/query/queryinstance-saveasxml-outstream-method.md) and [Query.SaveAsCsv](methods-auto/query/queryinstance-saveascsv-outstream-integer-string-method.md). Filename overloads, such as the [Query.SaveAsXml filename overload](methods-auto/query/query-saveasxml-integer-string-method.md), write files on the server and are available only on-premises.

## Read query results in AL

For a custom page or report, read query rows through a [Query data type](methods-auto/query/query-data-type.md) variable. A query isn't a page's `SourceTable` or a report's data item table. You can also open normal queries directly in the client.

Set filters with `SetFilter` or `SetRange` before calling [Query.Open](methods-auto/query/queryinstance-open-method.md). Then call `Read` to process the rows. If you change filters after opening the query, call `Open` again before reading. Call [Query.Close](methods-auto/query/queryinstance-close-method.md) when you finish reading to explicitly close the dataset.

First, create this normal query in your extension. It joins customers with matching sales lines and provides the `Name` and `Quantity` columns used by the following fragment.

```al
query 50101 "Customer SalesQuantity"
{
    QueryType = Normal;

    elements
    {
        dataitem(Customer; Customer)
        {
            column(Name; Name)
            {
            }
            dataitem(SalesLine; "Sales Line")
            {
                DataItemLink = "Sell-to Customer No." = Customer."No.";
                SqlJoinType = InnerJoin;

                column(Quantity; Quantity)
                {
                }
            }
        }
    }
}
```

Place the following fragment in a codeunit procedure or trigger. It filters quantities before opening the query, displays each returned row, and closes the dataset.

```al
var
    MyQuery: Query "Customer SalesQuantity";
    Text000: Label 'Customer name = %1, Quantity = %2';
begin
    // Sets a filter to display only sales quantities greater than 20.
    MyQuery.SETFILTER(Quantity, '>20');
    // Runs the query.
    MyQuery.Open;
    // Reads each row in the dataset and displays a message with column values.
    // Stops reading when there are no more rows remaining in the dataset (READ is FALSE).
    while MyQuery.Read do
    begin
      Message(Text000, MyQuery.Name, MyQuery.Quantity);
    end;
    MyQuery.Close;
end;
```

## Related information

[Query object](devenv-query-object.md)  
[Linking and joining data items](devenv-query-links-joins.md)  
[Aggregating data in query objects](devenv-query-totals-grouping.md)  
[Query properties](properties/devenv-query-properties.md)  
[Analyze query data using analysis mode](/dynamics365/business-central/analysis-mode?toc=/dynamics365/business-central/dev-itpro/toc.json)  
[Using queries instead of record variables](devenv-query-using-instead-record-variables.md)  
[Developing extensions](devenv-dev-overview.md)  
[AL development environment](devenv-reference-overview.md)  
[Utilizing read scale-out for better performance](../administration/database-read-scale-out-overview.md)  
