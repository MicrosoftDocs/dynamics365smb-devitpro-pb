---
title: "Nonclustered Columnstore Indexes (NCCI) and Performance"
description: Evaluate nonclustered columnstore index performance in Business Central, choose indexed fields, and test the tradeoffs before replacing SIFT indexes.
ms.date: 11/30/2026
ms.topic: article
author: jswymer
ai-usage: ai-assisted
---
# Nonclustered columnstore indexes and performance

Evaluate nonclustered columnstore indexes (NCCIs) against your application's workload before changing the index configuration. Consider both query performance and the effects of maintaining the indexes.

## Performance factors to consider

When investigating performance problems, consider these questions:

- Do you need an NCCI at all (is it being used)?
- Which fields do you need to index?
- Can you disable some or all SIFT indexes while maintaining acceptable performance?

Without a selected SIFT index, aggregation can run against the base table. Defining an NCCI doesn't guarantee that a particular query uses it.

> [!IMPORTANT]
> After each NCCI change, test representative read and write workloads, including calculations that previously used SIFT. Compare performance and verify application results before retaining the change. Check for regressions in other areas of the application.

## Related information

[NCCI overview](devenv-ncci-overview.md)  
[NCCI and SQL Server](devenv-ncci-and-sql-server.md)  
[NCCI tuning and tracing](devenv-ncci-tuning-and-tracing.md)  
[Migrating from SIFT to NCCI](devenv-migrating-from-sift-to-ncci.md)  
[FlowFields](devenv-flowfields.md)  
