---
title: "XmlNamespaceManager.AddNamespace(Text, Text) Method"
description: "Adds the given namespace to the collection."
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
# XmlNamespaceManager.AddNamespace(Text, Text) Method
> **Version**: _Available or changed with runtime version 1.0._

Adds the given namespace to the collection.


## Syntax
```AL
 XmlNamespaceManager.AddNamespace(Prefix: Text, Uri: Text)
```
## Parameters
*XmlNamespaceManager*  
&emsp;Type: [XmlNamespaceManager](xmlnamespacemanager-data-type.md)  
An instance of the [XmlNamespaceManager](xmlnamespacemanager-data-type.md) data type.  

*Prefix*  
&emsp;Type: [Text](../text/text-data-type.md)  
The prefix to associate with the namespace being added. Use an empty string to add a default namespace.  

*Uri*  
&emsp;Type: [Text](../text/text-data-type.md)  
The namespace to add.  



[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

A namespace that is added with an empty prefix isn't used for names without a prefix in an XPath expression. To select elements in a default namespace, add the namespace with a prefix that isn't empty, and use that prefix in the expression.

## Related information
[XmlNamespaceManager Data Type](xmlnamespacemanager-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)