---
title: "Record.CopyFilter(Any, Any) Method"
description: "Copies the filter that has been set for one field and applies it to another field."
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
# Record.CopyFilter(Any, Any) Method
> **Version**: _Available or changed with runtime version 1.0._

Copies the filter that has been set for one field and applies it to another field.


## Syntax
```AL
 Record.CopyFilter(FromField: Any, Record.ToField: Any)
```
## Parameters
*Record*  
&emsp;Type: [Record](record-data-type.md)  
An instance of the [Record](record-data-type.md) data type.  

*FromField*  
&emsp;Type: [Any](../any/any-data-type.md)  
The field from which the filter will be copied.  

*Record.ToField*  
&emsp;Type: [Any](../any/any-data-type.md)  
  



[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks
`CopyFilter` copies the filter that *FromField* has in the current filter group of *Record*. It puts the filter into the current filter group of the record of *ToField*. It doesn't copy filters of other filter groups.

## Related information
[Record Data Type](record-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)