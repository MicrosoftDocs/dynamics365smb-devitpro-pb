---
title: "BlankZero property"
description: "Indicates whether the system displays zeros (0) and No."
ms.author: solsen
ms.date: 12/25/2026
ms.topic: reference
author: SusanneWindfeldPedersen
ms.reviewer: solsen
ai-usage: ai-assisted
---
[//]: # (START>DO_NOT_EDIT)
[//]: # (IMPORTANT:Do not edit any of the content between here and the END>DO_NOT_EDIT.)
[//]: # (Any modifications should be made in the .xml files in the ModernDev repo.)
# BlankZero Property
> **Version**: _Available or changed with runtime version 1.0._

Indicates whether the system displays zeros (0) and No.

## Applies to
-   Table field
-   Page Field

[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Property Value  
 **True** if zeros and No are not displayed; otherwise, **false**. The default is **false**.  
  
## Syntax
```AL
BlankZero = true;
```

## Remarks

If a page field shows a Decimal or Integer field of a global record variable for a different table than the page's source table, the **BlankZero** property of the table field isn't used. The page field shows zeros even if the table field sets `BlankZero = true`.

## Related information  
 [BlankNumbers Property](devenv-blanknumbers-property.md)