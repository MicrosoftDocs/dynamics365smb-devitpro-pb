---
title: "SumIndexField Technology (SIFT) in Business Central"
description: Learn how SumIndexField Technology speeds up eligible FlowField calculations and query aggregate results in Business Central by maintaining totals.
ms.date: 12/09/2026
ms.topic: overview
author: jswymer
ai-usage: ai-assisted
---
# SumIndexField technology (SIFT)

SumIndexField Technology (SIFT) can speed up sums of normal table fields of the `Decimal`, `Integer`, `BigInteger`, and `Duration` data types, including in tables with thousands of records. SIFT can optimize eligible FlowField calculations and query aggregate results when a suitable SIFT key is available.

[!INCLUDE[prod_short](includes/prod_short.md)] normally maintains these preaggregated totals in SQL indexed views and uses them to calculate requested totals. If no suitable maintained SIFT index is available, the calculation uses the base table. The articles in this section explain how SIFT is implemented in [!INCLUDE[prod_short](includes/prod_short.md)].

## Related information

[SIFT and SQL Server](devenv-sift-and-sql-server.md)  
[SIFT tuning and tracing](devenv-sift-tuning-and-tracing.md)  
[SIFT performance](devenv-sift-performance.md)  
[Migrating from SIFT to NCCI](devenv-migrating-from-sift-to-ncci.md)  
[FlowFields](devenv-flowfields.md)  
