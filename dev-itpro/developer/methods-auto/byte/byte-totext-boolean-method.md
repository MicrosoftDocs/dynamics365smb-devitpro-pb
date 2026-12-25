---
title: "Byte.ToText([Boolean]) Method"
description: "Converts the value to a text."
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
# Byte.ToText([Boolean]) Method
> **Version**: _Available or changed with runtime version 15.1._

Converts the value to a text. Equivalent to calling Format(value, 0, 0).


## Syntax
```AL
Text :=   Byte.ToText([Invariant: Boolean])
```
## Parameters
*Byte*  
&emsp;Type: [Byte](byte-data-type.md)  
An instance of the [Byte](byte-data-type.md) data type.  

*[Optional] Invariant*  
&emsp;Type: [Boolean](../boolean/boolean-data-type.md)  
If true, invariant formatting will be performed. Equivalent to calling Format(value, 0, 9).  


## Return Value
*Text*  
&emsp;Type: [Text](../text/text-data-type.md)  
The text representation of the value.


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

For a `Byte`, the result is a character, not the number. For example, a value of 65 returns `A`.

## See Also
[Byte data type](byte-data-type.md)  
[Getting started with AL](../../devenv-get-started.md)  
[Developing extensions](../../devenv-dev-overview.md)