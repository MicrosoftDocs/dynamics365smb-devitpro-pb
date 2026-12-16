---
title: How Dynamics GP Cloud Migration Works
description: Understand how Dynamics GP data moves to Business Central online, including the migration components, table replication, transformation, and timing.
author: jswymer
ms.author: jswymer
ms.reviewer: jswymer
ms.topic: concept-article
ms.date: 12/15/2026
ms.custom: bap-template
ai-usage: ai-assisted
---

# How cloud migration moves Dynamics GP data

Data migration is the process of securely migrating data from an on-premises SQL Server instance to [!INCLUDE[prod_short](../developer/includes/prod_short.md)] online. You manage cloud migration from [!INCLUDE [prod_short](../includes/prod_short.md)] online through a connection to the on-premises database and various components that establish a pipeline for replicating data.

## Cloud migration components

The following figure illustrates the main components involved in the data migration process.

:::image type="content" source="../developer/media/cloud-migration-overview-gp.svg" alt-text="Diagram of the database, Azure Data Factory, pipelines, and integration runtime used for Dynamics GP cloud migration.":::

|Component|Description|
|-|-|
|On-premises database|This database is the on-premises SQL Server database that stores business data for the companies to migrate to the cloud. |
|Azure Data Factory|A key component of the data migration is [Azure Data Factory](/azure/data-factory/introduction). Azure Data Factory is a managed cloud service that's built for migrating large amounts of raw data across data sources and controlling data integration projects. Azure Data Factory migrates the data between on-premises and online directly. In other words, it doesn't look at any permissions within the applications you're transferring data between&mdash;only SQL permissions.|
|Pipelines|Pipelines are the main elements of Azure Data Factory. Pipelines are groupings of activities that copy, move, and transform data, and also orchestrate its flow.|
|Integration Runtime|The Integration Runtime component is the compute infrastructure of Azure Data Factory. There are two Integration Runtime instances in the end-to-end process. The first instance securely copies data from on-premises to the cloud, where the pipelines are created. If the on-premises database is an SQL Server database, you use a self-hosted integration runtime. This runtime is installed locally on the on-premises network and registered in Azure Data Factory.|
|Online database|This database is the Azure SQL database of the Business Central environment that you're migrating data to.|

## Data replication and transformation

Data is replicated table by table, and successes and failures are tracked for each table. If a table fails to replicate, the error is captured, and replication moves on to the next table. Tables fail to replicate if they can't be found, or if the schema doesn't match between the cloud and the on-premises tables.

Data upgrade then transforms replicated GP data into Business Central data. The data migration time can vary depending on factors such as the amount of data to migrate, your SQL Server configuration, and your connection speeds.

## Next steps

Start with [Prepare and plan for cloud migration from Dynamics GP](cloud-migration-plan-prepare-gp.md).

## Related information

[Dynamics GP migration to Business Central online](migrate-gp-overview.md)\
[Run and manage data replication](migrate-data-replication-run.md)
