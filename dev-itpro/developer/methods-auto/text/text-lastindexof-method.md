---
title: "Text.LastIndexOf(Text [, Integer]) Method"
description: "Reports the one-based index position of the last occurrence of a specified string in this instance."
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
# Text.LastIndexOf(Text [, Integer]) Method
> **Version**: _Available or changed with runtime version 1.0._

Reports the one-based index position of the last occurrence of a specified string in this instance.


## Syntax
```AL
Index :=   Text.LastIndexOf(Value: Text [, StartIndex: Integer])
```
> [!NOTE]
> This method can be invoked without specifying the data type name.
## Parameters
*Text*  
&emsp;Type: [Text](text-data-type.md)  
An instance of the [Text](text-data-type.md) data type.  

*Value*  
&emsp;Type: [Text](text-data-type.md)  
The string to seek.  

*[Optional] StartIndex*  
&emsp;Type: [Integer](../integer/integer-data-type.md)  
The search starting position. The search proceeds from startIndex toward the beginning of this instance.  


## Return Value
*Index*  
&emsp;Type: [Integer](../integer/integer-data-type.md)  
The one-based index of the last occurrence of the specified string in this instance. If the index returned is 0, the value is not present in the string.


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

The search goes backward from *StartIndex*. A match is found only if all of its characters are at or before *StartIndex*. For example, for the text 'abcabcabc', `LastIndexOf('abc', 9)` returns 7 and `LastIndexOf('abc', 8)` returns 4.

A *StartIndex* of up to the length of the string plus 1 is accepted, and a much greater value causes an error. A *StartIndex* less than 1 also causes an error if the string isn't empty. For an empty string, a *StartIndex* of 0 doesn't cause an error. If *Value* is empty and *StartIndex* is omitted, the method returns the length of the string plus 1.

## Related information
[Text Data Type](text-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)