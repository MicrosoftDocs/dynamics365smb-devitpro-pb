---
title: "Xmlport.Import(Integer, var InStream [, var Record]) Method"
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
# Xmlport.Import(Integer, var InStream [, var Record]) Method
> **Version**: _Available or changed with runtime version 1.0._

Reads and parses an incoming XML data stream (XML document).


## Syntax
```AL
[Ok := ]  Xmlport.Import(Number: Integer, var InStream: InStream [, var Record: Record])
```
## Parameters
*Number*  
&emsp;Type: [Integer](../integer/integer-data-type.md)  
The ID of the XmlPort that you want to run. If the XmlPort that you specify does not exist, a run-time error occurs.  

*InStream*  
&emsp;Type: [InStream](../instream/instream-data-type.md)  
The source from which the import XmlPort object will read the XML data stream.  

*[Optional] Record*  
&emsp;Type: [Record](../record/record-data-type.md)  
The record to use in the XmlPort. Any filters that are attached to the record will be used. This parameter is optional. If this parameter is omitted, all records in the table are imported. For example, you can use this parameter to change the values of properties such as FieldSeparator or TextEncoding, depending on each record that is imported.  


## Return Value
*[Optional] Ok*  
&emsp;Type: [Boolean](../boolean/boolean-data-type.md)  
**true** if the operation was successful; otherwise **false**.   If you omit this optional return value and the operation does not execute successfully, a runtime error will occur.  


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

If you use the return value while the current transaction has uncommitted changes, `Import` returns **false** and nothing is imported. To avoid this, call `Commit` before `Import`, or call `Import` without using the return value.

## Related information
[Xmlport Data Type](xmlport-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)