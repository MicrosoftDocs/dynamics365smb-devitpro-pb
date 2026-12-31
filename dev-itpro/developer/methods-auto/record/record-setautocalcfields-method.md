---
title: "Record.SetAutoCalcFields([Any,...]) Method"
description: "Sets the FlowFields that you specify to be automatically calculated when the record is retrieved from the database."
ms.author: solsen
ms.date: 12/31/2026
ms.topic: reference
author: SusanneWindfeldPedersen
ms.reviewer: solsen
ai-usage: ai-assisted
---
[//]: # (START>DO_NOT_EDIT)
[//]: # (IMPORTANT:Do not edit any of the content between here and the END>DO_NOT_EDIT.)
[//]: # (Any modifications should be made in the .xml files in the ModernDev repo.)
# Record.SetAutoCalcFields([Any,...]) Method
> **Version**: _Available or changed with runtime version 1.0._

Sets the FlowFields that you specify to be automatically calculated when the record is retrieved from the database.


## Syntax
```AL
[Ok := ]  Record.SetAutoCalcFields([Field1: Any,...])
```
## Parameters
*Record*  
&emsp;Type: [Record](record-data-type.md)  
An instance of the [Record](record-data-type.md) data type.  

*[Optional] Field1*  
&emsp;Type: [Any](../any/any-data-type.md)  
  


## Return Value
*[Optional] Ok*  
&emsp;Type: [Boolean](../boolean/boolean-data-type.md)  
**true** if the operation was successful; otherwise **false**.   If you omit this optional return value and the operation does not execute successfully, a runtime error will occur.  


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

The FlowFields that you specify with `SetAutoCalcFields` are a setting of the record variable:

- [Copy](record-copy-method.md) gives the target record variable the same setting, and [RecordRef.GetTable](../recordref/recordref-gettable-method.md) gives it to the RecordRef.
- If you pass the record by value to a method, the parameter doesn't get the setting. The FlowField values of the current record are kept, but when the method reads other records through the parameter, their FlowFields aren't calculated. To calculate them, call `SetAutoCalcFields` or `CalcFields` on the parameter, or declare the parameter with `var`.

## Example

See [AL Database Methods and Performance on SQL Server - SetAutoCalcFields](../../../administration/optimize-sql-al-database-methods-and-performance-on-server.md#setautocalcfields).

## Related information
[Record Data Type](record-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)  
[AL Database Methods and Performance on SQL Server](../../../administration/optimize-sql-al-Database-methods-and-performance-on-server.md)