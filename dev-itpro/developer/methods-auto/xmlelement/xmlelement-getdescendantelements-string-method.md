---
title: "XmlElement.GetDescendantElements(Text) Method"
description: "Gets a list containing the descendant elements for this element, in document order."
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
# XmlElement.GetDescendantElements(Text) Method
> **Version**: _Available or changed with runtime version 1.0._

Gets a list containing the descendant elements for this element, in document order.


## Syntax
```AL
DescendantElements :=   XmlElement.GetDescendantElements(Name: Text)
```
## Parameters
*XmlElement*  
&emsp;Type: [XmlElement](xmlelement-data-type.md)  
An instance of the [XmlElement](xmlelement-data-type.md) data type.  

*Name*  
&emsp;Type: [Text](../text/text-data-type.md)  
The fully qualified name of the elements to retrieve.  


## Return Value
*DescendantElements*  
&emsp;Type: [XmlNodeList](../xmlnodelist/xmlnodelist-data-type.md)  
A list containing the descendant elements for this element, in document order.


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

A name without a namespace only matches elements that aren't in a namespace. For elements in a namespace, including a default namespace (`xmlns="..."`), use [GetDescendantElements(Text, Text)](xmlelement-getdescendantelements-string-string-method.md).

## Related information
[XmlElement Data Type](xmlelement-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)