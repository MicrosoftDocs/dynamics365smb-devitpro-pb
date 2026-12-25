---
title: "MinOccurs property"
description: "Sets the minimum number of times that an element can occur."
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
# MinOccurs Property
> **Version**: _Available or changed with runtime version 1.0._

Sets the minimum number of times that an element can occur.

## Applies to
-   Xml Port Text Element
-   Xml Port Field Element
-   Xml Port Table Element

## Property value

|Value|Available or changed with|Description|
|-----------|-----------|---------------------------------------|
|**Zero**|runtime version 1.0|There is no minimum number of occurences.|
|**Once**|runtime version 1.0|The element must occur at least once.|

[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Syntax

```AL
MinOccurs = Zero;
```
 
## Remarks

The maximum number of times an element can appear is determined by the value of the [MaxOccurs Property](devenv-maxoccurs-property.md). The **MinOccurs** and **MaxOccurs** properties conform to the standard occurrence constraints that are used when defining XML schemas.  
  
If you use Lazy API for XML (LAX), then the minimum number is 1. If you do not use LAX, the default for a text element or a table element is `Once`. With this default, the import of an XML document fails if the element is missing, and an XML export writes a table element once even if there are no records.  
  
The maximum number can be either 1 or infinite.  
  
## Related information  

[MaxOccurs Property](devenv-maxoccurs-Property.md)