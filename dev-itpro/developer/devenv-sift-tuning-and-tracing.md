---
title: "SIFT Tuning and Tracing in Business Central"
description: Assess SIFT read performance and maintenance costs in Business Central. Compare combined keys and use tracing tools suited to your deployment.
ms.date: 12/09/2026
ms.topic: concept-article
author: jswymer
ai-usage: ai-assisted
---
# SIFT tuning and tracing

SIFT uses SQL indexed views. For [!INCLUDE[prod_short](includes/prod_short.md)] on-premises deployments where you have the required SQL Server access, use [Extended Events](/sql/relational-databases/extended-events/extended-events) together with execution plans to investigate representative read and write operations. Compare aggregation performance with the cost of maintaining the views. SQL Trace and SQL Server Profiler are deprecated.

For [!INCLUDE[prod_short](includes/prod_short.md)] online, use [SQL query trace telemetry](../administration/telemetry-sql-query-trace.md) or [long-running SQL query telemetry](../administration/telemetry-long-running-sql-query-trace.md) to investigate application queries. SQL query trace telemetry requires verbose logging. The direct SQL tracing guidance in the previous section applies to on-premises deployments with database access.

## Balance SIFT maintenance and read performance

When you insert, update, or delete data in a table, SQL maintains the indexed views for the table's maintained SIFT keys as needed. This process adds write overhead. The cost depends on factors such as the number of SIFT keys and SumIndexFields, the key fields and their distinct value combinations, and the pattern of data changes. Maintain the SIFT keys that provide useful benefits for your application's workload.

If you use a total only periodically, consider whether calculating it on demand provides acceptable performance. Setting `MaintainSIFTIndex` to `false` can reduce the overhead of maintaining totals during writes, but it can take longer to calculate the total. If no other suitable maintained SIFT index is available, [!INCLUDE[prod_short](includes/prod_short.md)] calculates the total from the base table. Measure both write operations and the reports or other operations that use the total before disabling maintenance.

Consider combining SIFT keys when a combined key covers the required calculations and measurements show an acceptable balance of read performance, write overhead, and storage.

## Example of combining SIFT keys

Consider two SIFT keys that both total `OnStock`:

- Key: `WareHouseId, ItemId, Color`. SumIndexField: `OnStock`.
- Key: `WareHouseId, ItemId, Size`. SumIndexField: `OnStock`.

A candidate combined key is `WareHouseId, ItemId, Color, Size`, with `OnStock` as its SumIndexField.

If there are few distinct combinations of `Color` and `Size` for each warehouse and item, such as fewer than 200, the combined key might be worth testing. This number is illustrative, not a platform limit or a guarantee that one key is sufficient.

The combined view stores totals for each warehouse, item, color, and size combination. A total by color combines the size groups, and a total by size combines the color groups. The combined view can therefore contain more groups than either original view. Its key is also wider.

Key order matters. In this combined key, `Size` follows `Color`, so a request that filters by warehouse, item, and size without filtering by color might be less efficient than with the original `WareHouseId, ItemId, Size` key. Maintaining one view instead of two can reduce some write work, but the wider key and finer grouping can offset that benefit. Test the actual filters, data distribution, and read and write operations before replacing the original keys.

The [MaintainSIFTIndex property](properties/devenv-maintainsiftindex-property.md) defaults to `true`. For an active key with `SumIndexFields`, it enables maintenance of the SIFT indexed view. Changes to the property in the table definition take effect when the schema change is applied. Setting it to `false` removes that key's SIFT view as part of the schema change. Calculations can still use another suitable maintained SIFT index. If none is available, [!INCLUDE[prod_short](includes/prod_short.md)] calculates totals on demand from the base table instead of using that key's preaggregated totals.

## Related information

[SumIndexField technology (SIFT)](devenv-sift-technology.md)  
[SIFT and SQL Server](devenv-sift-and-sql-server.md)  
[SIFT performance](devenv-sift-performance.md)  
[Migrating from SIFT to NCCI](devenv-migrating-from-sift-to-ncci.md)  
[FlowFields](devenv-flowfields.md)  
