---
title: "XmlElement.GetChildNodes() Method"
description: "Gets a list containing the child nodes for this element, in document order."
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
# XmlElement.GetChildNodes() Method
> **Version**: _Available or changed with runtime version 1.0._

Gets a list containing the child nodes for this element, in document order.


## Syntax
```AL
ChildNodes :=   XmlElement.GetChildNodes()
```
## Parameters
*XmlElement*  
&emsp;Type: [XmlElement](xmlelement-data-type.md)  
An instance of the [XmlElement](xmlelement-data-type.md) data type.  

## Return Value
*ChildNodes*  
&emsp;Type: [XmlNodeList](../xmlnodelist/xmlnodelist-data-type.md)  
A list containing the child nodes for this element, in document order.


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

The list isn't limited to elements. It also contains text, CDATA sections, comments, and processing instructions. To get only the elements, use [GetChildElements](xmlelement-getchildelements--method.md).

## Related information
[XmlElement Data Type](xmlelement-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)