---
title: "Record.RecordId Method in AL | Business Central"
description: "Get a record's RecordId in AL and format it with a localized table caption or a fully qualified table name that includes the AL namespace."
ms.author: solsen
ms.date: 12/16/2026
ms.topic: reference
author: SusanneWindfeldPedersen
ms.reviewer: solsen
ai-usage: ai-assisted
---
[//]: # (START>DO_NOT_EDIT)
[//]: # (IMPORTANT:Do not edit any of the content between here and the END>DO_NOT_EDIT.)
[//]: # (Any modifications should be made in the .xml files in the ModernDev repo.)
# Record.RecordId() Method
> **Version**: _Available or changed with runtime version 1.0._

Gets the RecordId of the record that is currently selected in the table. If no table is selected, an error is generated.


## Syntax
```AL
RecordID :=   Record.RecordId()
```
> [!NOTE]
> This method can be invoked using property access syntax.
## Parameters
*Record*  
&emsp;Type: [Record](record-data-type.md)  
An instance of the [Record](record-data-type.md) data type.  

## Return Value
*RecordID*  
&emsp;Type: [RecordId](../recordid/recordid-data-type.md)  



[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

You can show strings that include a `RecordId` in the user interface by using the [Format method](../system/system-format-joker-integer-integer-method.md). In most cases, use standard format `1` so that table captions appear in the current language.

The following table compares standard formats for a customer with the number `1212121` in a Danish locale. The `Customer` table belongs to the `Microsoft.Sales.Customer` namespace.

|Standard format|Renders as|
|---------------------|----------------|
|`Format(Customer.RecordId, 0, 0)`|`Customer: 1212121`|
|`Format(Customer.RecordId, 0, 1)`|`Kunde: 1212121`|
|`Format(Customer.RecordId, 0, 9)`|`[Microsoft.Sales.Customer.Customer]: 1212121`|

Standard format `1` uses the table caption in the current language. Standard format `0` uses the table name, which is usually in US English. Standard format `9` uses the fully qualified table name, enclosed in square brackets, when the table has an AL namespace. The fully qualified name combines the namespace and the table name. Learn more in [Format property](../../properties/devenv-format-property.md).

## Example

The following example declares a `Record` variable named `MyRecord` for the `Customer` table. The [FindLast method](record-findlast-method.md) finds the last record in the table. If a record exists, the example retrieves its record ID, stores it in the `RecID` variable, and displays it in a message box.

```AL
using Microsoft.Sales.Customer;

codeunit 50112 GetRecordId
{
    trigger OnRun()
    var
        MyRecord: Record Customer;
        RecID: RecordId;
        RecordIdMsg: Label 'The record ID for the last record is: %1', Comment = '%1 = record ID.';
    begin
        if MyRecord.FindLast() then begin
            RecID := MyRecord.RecordId();
            Message(RecordIdMsg, RecID);
        end;
    end;
}
```

## Related information

[Record data type](record-data-type.md)  
[Get started with AL](../../devenv-get-started.md)  
[Developing extensions](../../devenv-dev-overview.md)  