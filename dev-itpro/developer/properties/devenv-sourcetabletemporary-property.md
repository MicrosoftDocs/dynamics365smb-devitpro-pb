---
title: "SourceTableTemporary property"
description: "Sets whether the source table is a temporary table."
ms.author: solsen
ms.date: 12/23/2026
ms.topic: reference
author: SusanneWindfeldPedersen
ms.reviewer: solsen
ai-usage: ai-assisted
---
[//]: # (START>DO_NOT_EDIT)
[//]: # (IMPORTANT:Do not edit any of the content between here and the END>DO_NOT_EDIT.)
[//]: # (Any modifications should be made in the .xml files in the ModernDev repo.)
# SourceTableTemporary Property
> **Version**: _Available or changed with runtime version 1.0._

Sets whether the source table is a temporary table.

## Applies to
-   Request Page
-   Page

[//]: # (IMPORTANT: END>DO_NOT_EDIT)


## Property Value  

**True** if you want the source table to be a temporary table; otherwise, **false**. The default value is **false**.

## Syntax

```AL
SourceTableTemporary = true;
```

## Remarks

If you open the page with `Page.Run` or `Page.RunModal` and pass a record variable that isn't temporary, the source table of the page isn't temporary. The page then shows rows of the table in the database.

## Related information

[Properties](devenv-properties.md)   