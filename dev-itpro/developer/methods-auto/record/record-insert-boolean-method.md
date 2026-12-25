---
title: "Record.Insert(Boolean) Method"
description: "Inserts a record into a table."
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
# Record.Insert(Boolean) Method
> **Version**: _Available or changed with runtime version 1.0._

Inserts a record into a table.


## Syntax
```AL
[Ok := ]  Record.Insert(RunTrigger: Boolean)
```
## Parameters
*Record*  
&emsp;Type: [Record](record-data-type.md)  
An instance of the [Record](record-data-type.md) data type.  

*RunTrigger*  
&emsp;Type: [Boolean](../boolean/boolean-data-type.md)  
If this parameter is true, the code in the OnInsert Trigger is executed. If this parameter is false, the code in the OnInsert trigger is not executed. The default value is false.  


## Return Value
*[Optional] Ok*  
&emsp;Type: [Boolean](../boolean/boolean-data-type.md)  
**true** if the operation was successful; otherwise **false**.   If you omit this optional return value and the operation does not execute successfully, a runtime error will occur.  


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

When you insert a record into a database table, the platform assigns the SystemId. A SystemId that you assign to the record variable before you call this method isn't kept. To insert a record with a specific SystemId, use [Insert(Boolean, Boolean)](record-insert-boolean-boolean-method.md) with the *InsertWithSystemId* parameter set to **true**.

## Related information
[Record Data Type](record-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)  