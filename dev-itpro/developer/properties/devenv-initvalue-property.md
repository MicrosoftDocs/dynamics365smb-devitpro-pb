---
title: "InitValue property"
description: "Sets the initial value of this field when a user creates a new record."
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
# InitValue Property
> **Version**: _Available or changed with runtime version 1.0._

Sets the initial value of this field when a user creates a new record.

## Applies to
-   Table field

[//]: # (IMPORTANT: END>DO_NOT_EDIT)


## Syntax

```AL
InitValue = 1;
```
 
## Remarks

This attribute is used if you create the record in a window or by using the AL methods [Init Method](../methods-auto/record/record-init-method.md), which doesn't initialize primary key fields, [Clear Method](../methods-auto/system/system-clear-joker-method.md), or [ClearAll Method](../methods-auto/system/system-clearall-method.md). For example, this attribute is commonly used in Boolean fields when you want either **true** or **false** to be the default. 

> [!NOTE]  
> For a new field added in the table, values are initialized by default according to the data type or they are initialized by the value given in the `InitValue` property for all new records. If you want to change the `InitValue` for existing records, you have to specify it in the code and run an upgrade because the value you've set in the `InitValue` property for the new record doesn't set the values for already existing records.
  
## Related information

[Clear Method](../methods-auto/system/system-clear-joker-method.md)  
[ClearAll Method](../methods-auto/system/system-clearall-method.md)