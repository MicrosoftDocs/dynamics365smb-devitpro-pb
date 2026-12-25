---
title: "MaxIteration property"
description: "Sets a limit on the number of times that a data item will be iterated when the report is run."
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
# MaxIteration Property
> **Version**: _Available or changed with runtime version 1.0._

Sets a limit on the number of times that a data item will be iterated when the report is run.

## Applies to
-   Report Data Item

[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Syntax

```AL
MaxIteration = 1;
```
  
## Remarks

Valid settings of this property are integers between 0 and the maximum value of an integer (2,147,483,647). If the value is 0, the property doesn't limit the number of iterations.  
  
## Related information  

[Properties](devenv-properties.md)