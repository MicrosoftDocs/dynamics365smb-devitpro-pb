---
title: "Compiler Warning (future error) AL0593"
description: "The type of the parameter '{0}' on the event subscriber '{1}' has a smaller capacity than the parameter type '{2}' on the publisher."
ms.author: solsen
ms.date: 12/26/2026
ms.topic: reference
author: SusanneWindfeldPedersen
ms.reviewer: solsen
ai-usage: ai-assisted
---
[//]: # (START>DO_NOT_EDIT)
[//]: # (IMPORTANT:Do not edit any of the content between here and the END>DO_NOT_EDIT.)
[//]: # (Any modifications should be made in the .xml files in the ModernDev repo.)
# Compiler Warning (future error) AL0593

[!INCLUDE[banner_preview](../includes/banner_preview.md)]

The type of the parameter '{0}' on the event subscriber '{1}' has a smaller capacity than the parameter type '{2}' on the publisher.


## Description
The capacity of the type of a parameter on an event subscriber is smaller than the capacity of type of the same parameter on the publisher, which will lead to a lossy conversion.  

[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

If the publisher passes a text that is longer than a `Text` parameter that the event subscriber receives by value, the text isn't truncated. A runtime error occurs instead.

## Related information  
[Get Started with AL](../devenv-get-started.md)  
[Developing Extensions](../devenv-dev-overview.md)  