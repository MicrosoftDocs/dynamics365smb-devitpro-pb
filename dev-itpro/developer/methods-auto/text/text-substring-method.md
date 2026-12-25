---
title: "Text.Substring(Integer [, Integer]) Method"
description: "Retrieves a substring from this instance."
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
# Text.Substring(Integer [, Integer]) Method
> **Version**: _Available or changed with runtime version 1.0._

Retrieves a substring from this instance.


## Syntax
```AL
Substring :=   Text.Substring(StartIndex: Integer [, Count: Integer])
```
> [!NOTE]
> This method can be invoked without specifying the data type name.
## Parameters
*Text*  
&emsp;Type: [Text](text-data-type.md)  
An instance of the [Text](text-data-type.md) data type.  

*StartIndex*  
&emsp;Type: [Integer](../integer/integer-data-type.md)  
The one-based starting character position of a substring in this instance.  

*[Optional] Count*  
&emsp;Type: [Integer](../integer/integer-data-type.md)  
The number of characters in the substring.  


## Return Value
*Substring*  
&emsp;Type: [Text](text-data-type.md)  
The substring extracted from this instance.


[//]: # (IMPORTANT: END>DO_NOT_EDIT)
## Remarks

Starting with [!INCLUDE [prod_short](../../includes/prod_short.md)] application version 27.1, the platform supports a `Count` parameter that exceeds the length of the input text. In application version 27.0 and earlier, the following code raises a runtime error **Index and length must refer to a location within the string. (Parameter 'length')**:

```al
NewString := '12345'.Substring(1, 10);
```

In this example, the input text `'12345'` has a length of 5, but the `Count` value is 10, which exceeds the string length. If you're targeting application version 27.0 or earlier, use [CopyStr](text-copystr-method.md) instead of `Substring`.

If you omit *Count*, the method returns all characters from *StartIndex* to the end of the string. An error occurs in these cases:

- *StartIndex* is less than 1.
- *StartIndex* is greater than the length of the string plus 1.
- *Count* is negative.

## Related information
[Text Data Type](text-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)
