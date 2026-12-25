---
title: "Xmlport.Import() Method"
description: "Reads and parses an incoming XML data stream (XML document)."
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
# Xmlport.Import() Method
> **Version**: _Available or changed with runtime version 1.0._

Reads and parses an incoming XML data stream (XML document).


## Syntax
```AL
[Ok := ]  Xmlport.Import()
```
## Parameters
*Xmlport*  
&emsp;Type: [Xmlport](xmlport-data-type.md)  
An instance of the [Xmlport](xmlport-data-type.md) data type.  

## Return Value
*[Optional] Ok*  
&emsp;Type: [Boolean](../boolean/boolean-data-type.md)  
**true** if the import of the XML document was successful, otherwise **false**. If you omit this optional return value and the operation does not execute successfully, a runtime error will occur.  


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

If you use the return value while the current transaction has uncommitted changes, `Import` raises an error and nothing is imported. To avoid this, call `Commit` before `Import`, or call `Import` without using the return value.

## Related information
[Xmlport Data Type](xmlport-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)