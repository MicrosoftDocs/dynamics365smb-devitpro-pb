---
title: "ClosingDates property"
description: "Sets a value that determines whether users can enter a closing date in this field."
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
# ClosingDates Property
> **Version**: _Available or changed with runtime version 1.0._

Sets a value that determines whether users can enter a closing date in this field. The default value is False.

## Applies to
-   Table field
-   Page Field

[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Property value

**True** if users can enter a closing date in the field, otherwise **false**. The default is **false**.

## Syntax

```AL
ClosingDates = true;
```

## Remarks  

All dates have a corresponding closing date. A closing date is a period following the given date, but before the next date. Closing dates are sorted immediately after the corresponding date but before the next date.  

If a page field shows a Date field of a global record variable for a different table than the page's source table, the setting `ClosingDates = true` on the table field isn't used to display the value. The page field shows a closing date as the corresponding normal date, without the letter C in front of it.

## Related information  

[Date and Time Methods](../methods-auto/library.md)