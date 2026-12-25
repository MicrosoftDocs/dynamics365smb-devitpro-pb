---
title: "XmlDocument.GetChildNodes() Method"
description: "Gets a list containing the child nodes for this document, in document order."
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
# XmlDocument.GetChildNodes() Method
> **Version**: _Available or changed with runtime version 1.0._

Gets a list containing the child nodes for this document, in document order.


## Syntax
```AL
ChildNodes :=   XmlDocument.GetChildNodes()
```
## Parameters
*XmlDocument*  
&emsp;Type: [XmlDocument](xmldocument-data-type.md)  
An instance of the [XmlDocument](xmldocument-data-type.md) data type.  

## Return Value
*ChildNodes*  
&emsp;Type: [XmlNodeList](../xmlnodelist/xmlnodelist-data-type.md)  
A list containing the child nodes for this document, in document order.


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

The list isn't limited to elements. It also contains comments and processing instructions that are outside the root element. To get only the elements, use [GetChildElements](xmldocument-getchildelements--method.md).

## Related information
[XmlDocument Data Type](xmldocument-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)