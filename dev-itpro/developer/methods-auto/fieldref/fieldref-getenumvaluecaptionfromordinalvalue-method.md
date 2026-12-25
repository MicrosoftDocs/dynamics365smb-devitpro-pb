---
title: "FieldRef.GetEnumValueCaptionFromOrdinalValue(Integer) Method"
description: "Gets an Enum value (or Option member) caption for the from the Enum metadata for the field that is currently selected."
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
# FieldRef.GetEnumValueCaptionFromOrdinalValue(Integer) Method
> **Version**: _Available or changed with runtime version 7.0._

Gets an Enum value (or Option member) caption for the from the Enum metadata for the field that is currently selected.


## Syntax
```AL
The Enum value caption :=   FieldRef.GetEnumValueCaptionFromOrdinalValue(Ordinal: Integer)
```
## Parameters
*FieldRef*  
&emsp;Type: [FieldRef](fieldref-data-type.md)  
An instance of the [FieldRef](fieldref-data-type.md) data type.  

*Ordinal*  
&emsp;Type: [Integer](../integer/integer-data-type.md)  
The Enum value's ordinal value to get the Enum value (or Option member) caption for.  


## Return Value
*The Enum value caption*  
&emsp;Type: [Text](../text/text-data-type.md)  
The Enum value caption.


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

If the Enum field or Option field has no value with the ordinal *Ordinal*, no error occurs. The method returns the ordinal as text, not an empty text.

## Related information
[FieldRef Data Type](fieldref-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)