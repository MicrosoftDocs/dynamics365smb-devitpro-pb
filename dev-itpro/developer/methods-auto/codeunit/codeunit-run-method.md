---
title: "Codeunit.Run(Integer [, var Record]) Method"
description: "Loads and runs the unit of AL code you specify."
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
# Codeunit.Run(Integer [, var Record]) Method
> **Version**: _Available or changed with runtime version 1.0._

Loads and runs the unit of AL code you specify. To use this method, you can specify a table associated with the codeunit when you defined the codeunit properties. This allows you to pass a variable with the method. The transaction that the codeunit contains is always committed due to the Boolean return value.


## Syntax
```AL
[Ok := ]  Codeunit.Run(Number: Integer [, var Record: Record])
```
## Parameters
*Number*  
&emsp;Type: [Integer](../integer/integer-data-type.md)  
An integer data type that identifies the unit of AL code. If the codeunit you specify does not exist, a run-time error occurs. If you run the codeunit with a record from a table other than the one it is associated with, a run-time error occurs.  

*[Optional] Record*  
&emsp;Type: [Record](../record/record-data-type.md)  
This optional parameter identifies a record. This parameter is a record data type.  


## Return Value
*[Optional] Ok*  
&emsp;Type: [Boolean](../boolean/boolean-data-type.md)  
**true** if the operation was successful; otherwise **false**.   If you omit this optional return value and the operation does not execute successfully, a runtime error will occur.  


[//]: # (IMPORTANT: END>DO_NOT_EDIT)


## Transaction semantics

When the return value of the Codeunit.Run method is used, for example using the `if Codeunit.Run() then` pattern, any changes done to the database will be committed at the end of the codeunit, unless an error occurs. If you're already in a transaction you must commit first before calling `Codeunit.Run`.

When `Codeunit.Run` returns false, the database changes that the codeunit made after its last `Commit` are rolled back. Changes that it committed itself stay. Changes that it made to the rows of a temporary record variable that you passed aren't rolled back.

Using the `CommitBehavior` attribute together with `Codeunit.Run`, the implicit commit by `Codeunit.Run` isn't affected by `CommitBehavior`. For more information, see [CommitBehavior Attribute](../../attributes/devenv-commitbehavior-attribute.md).

## Example

This example runs two codeunits. The first uses a record parameter. The second is defined without a source table.

```al
var
    FiscalYearCloseInstance: Codeunit "Fiscal Year-Close";
    AppMgmtInstance: Codeunit ApplicationManagement;
    AccountRecord: Record "Accounting Period";
begin  
    AccountRecord.Init;  
    if not FiscalYearCloseInstance.Run(AccountRecord) then  
      Error('Codeunit run failed (with record).');  
    if not AppMgmtInstance.Run then  
      Error('Codeunit run failed.');  
end;
```  

## Related information
[Codeunit Data Type](codeunit-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)