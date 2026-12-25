---
title: "Record.Consistent(Boolean) Method"
description: "Marks a table as being consistent or inconsistent."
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
# Record.Consistent(Boolean) Method
> **Version**: _Available or changed with runtime version 1.0._

Marks a table as being consistent or inconsistent.


## Syntax
```AL
 Record.Consistent(Consistent: Boolean)
```
## Parameters
*Record*  
&emsp;Type: [Record](record-data-type.md)  
An instance of the [Record](record-data-type.md) data type.  

*Consistent*  
&emsp;Type: [Boolean](../boolean/boolean-data-type.md)  
The mark to be set on the table. If this parameter is true, the table is marked as consistent. If this parameter is false, the table is marked as inconsistent.  



[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

Usually this method is only used for accounting routines. If your accounts do not balance, then the accounts are inconsistent. This method makes sure that inconsistent changes are not made in your accounts.  
  
If an attempt is made to commit a write transaction when a table is marked as inconsistent, then a message is displayed and all updates that were made in the write transaction are ended.

If you use the return value of `Codeunit.Run`, the same error also occurs in the following cases. In these cases, `Codeunit.Run` doesn't return **false**, even if the codeunit doesn't write any data.

- A table is already marked as inconsistent when you call `Codeunit.Run`, and no data has been changed in the transaction yet. The error occurs before the codeunit runs.
- The codeunit marks a table as inconsistent, and ends without an error while the table is still marked. The error occurs when the codeunit ends.

If only one record variable has marked the table as inconsistent, call `Consistent(true)` on that variable to remove the mark. If you call it on another record variable for the same table instead, the table is still marked as inconsistent.

A typical example of an inconsistency occurs when the sum of all the entries in a table that contains general ledger entries does not balance - is not equal to zero.  
  
In this example, your application includes a method object that is named **ChangeAmount**. This method is used to withdraw amounts that were put into the **General Ledger Entry** table in your application. When an amount is withdrawn from an account, the system is inconsistent until a corresponding amount is put in. The following code example illustrates the **ChangeAmount** method. The **ChangeAmount** method has one parameter, `Amount`, which is a Decimal data type.

## Example

```al
var
        GLEntry: Record "G/L Entry";
        Balance: Decimal;
        Amount: Decimal;
        Consistent: Boolean;

    begin
        GLEntry."G/L Account No." := '1000';  
        GLEntry.Amount := Amount;  
        GLEntry.Insert;  
        Balance := Balance + Amount;  
        if Balance = 0 then
            Consistent := true
        else  
            Consistent := false;
            GLEntry.Consistent(Consistent);  
    end;  
```

The method uses the variable `Balance` to express the change in balance. For example, when the method is used to withdraw $100, the `Balance` variable will reflect this as -$100.  
  
When you use the method to put in one or more amounts whose total equals +$100, the `Balance` variable then equals zero and the table is marked as consistent. This means that if an attempt is made to put in an amount and end the write transaction - commit the change - without withdrawing a corresponding amount, an error occurs and the write transaction is canceled.   

## Related information
[Record Data Type](record-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)