---
title: "RecordRef.GetPosition([Boolean]) Method"
description: "Gets a string that contains the primary key of the current record."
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
# RecordRef.GetPosition([Boolean]) Method
> **Version**: _Available or changed with runtime version 1.0._

Gets a string that contains the primary key of the current record.


## Syntax
```AL
String :=   RecordRef.GetPosition([UseNames: Boolean])
```
## Parameters
*RecordRef*  
&emsp;Type: [RecordRef](recordref-data-type.md)  
An instance of the [RecordRef](recordref-data-type.md) data type.  

*[Optional] UseNames*  
&emsp;Type: [Boolean](../boolean/boolean-data-type.md)  
Indicates whether a reference to the field caption or the field number should be returned. If set to true (default value) or empty, then the returned string contains references to field captions in the table with which the record is associated. If a field doesn't have a caption, then the name is returned. If the parameter is set to false, then field numbers are used instead.  


## Return Value
*String*  
&emsp;Type: [Text](../text/text-data-type.md)  
A string with the primary key fields and their values in the current record. For example, for the key value A2 in a field with the caption Code Cap, the string is `Code Cap=CONST(A2)`, or `Field1=0(A2)` if *UseNames* is **false**.


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

This method works just like the [GetPosition Method \(Record\)](../library.md).  
  
## Example

The following example opens the **Customer** table as a RecordRef that is named RecRef. The RecordRef variable uses the GetPosition method to retrieve the position of the primary key. The *UseNames* parameter is set to **true** so the caption of the field that contains the primary key is returned. If you set *UseNames* to **false**, the number of the field is returned.
   
```al
var
    RecRef: RecordRef;
    varPrimaryKey: Text;
    Text000: Label 'The primary key is: %1.';
begin    
    RecRef.Open(Database::Customer);  
    varPrimaryKey := RecRef.GetPosition(True);  
    Message(Text000, varPrimaryKey);  
end;
```  
  

## Related information
[RecordRef Data Type](recordref-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)