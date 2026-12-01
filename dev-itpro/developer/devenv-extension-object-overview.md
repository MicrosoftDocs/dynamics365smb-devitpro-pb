---
title: Extension Objects Overview in AL
description: Explore AL extension objects for Business Central, choose how to extend existing objects, and understand extensibility defaults and requirements.
author: SusanneWindfeldPedersen
ms.author: solsen
ms.topic: overview
ms.collection: get-started
ms.date: 11/30/2026
ms.reviewer: solsen
ai-usage: ai-assisted
---

# Extension objects overview

This article provides an overview of the different extension objects that you can write to extend base application functionality in [!INCLUDE [prod_short](includes/prod_short.md)]. You can use extension objects to extend tables, pages, reports, and enums. For example, by using an extension object, you can add new fields, actions, and layout to an existing page, or add data items, columns, request-page controls, and layouts to an existing report. By using an enum extension, you can add new values to an existing enumeration.

Tables, pages, and reports are extensible by default. Enums aren't extensible by default; set `Extensible = true;` on an enum that other extensions can extend. Permission sets are inherently extensible.

The following table lists the different extension objects that you can create in AL.

| Object type | Description |
|-------------|-------------|
|[Table extension](devenv-table-ext-object.md) | Add fields to an existing table. |
|[Page extension](devenv-page-ext-object.md) | Add fields, actions, and layout to an existing page. |
|[Report extension](devenv-report-ext-object.md) | Add data items, columns, request-page controls, and layouts to an existing report. |
|[Enum extension](devenv-extensible-enums.md) | Add new values to an existing enumeration. |
|[Permission set extension](devenv-permissionset-ext-object.md) | Add new permissions to an existing permission set. |
|[Profile extension](devenv-profile-ext-object.md) | Extend an existing profile, available from runtime 14.0. |

## Extension objects in the same app

[!INCLUDE [extension-obj-same-app](includes/extension-obj-same-app.md)]

## Related information

[Extensibility overview](devenv-extensibility-overview.md)  
[Table extension](devenv-table-ext-object.md)  
[Page extension](devenv-page-ext-object.md)  
[Report extension](devenv-report-ext-object.md)  
[Enum extension](devenv-extensible-enums.md)  
[Permission set extension](devenv-permissionset-ext-object.md)  