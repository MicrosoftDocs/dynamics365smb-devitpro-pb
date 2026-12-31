---
title: "RecordRef.SetTable(Record) Method"
description: "Sets the table to which a Record variable refers as the same table as a RecordRef variable."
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
# RecordRef.SetTable(Record) Method
> **Version**: _Available or changed with runtime version 1.0._

Sets the table to which a Record variable refers as the same table as a RecordRef variable.


## Syntax
```AL
 RecordRef.SetTable(Rec: Record)
```
## Parameters
*RecordRef*  
&emsp;Type: [RecordRef](recordref-data-type.md)  
An instance of the [RecordRef](recordref-data-type.md) data type.  

*Rec*  
&emsp;Type: [Record](../record/record-data-type.md)  
Specifies the Record that you want to refer to the table.  



[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

`SetTable` copies the filters, the current key and sort order, the field values of the current record, and the `ReadIsolation` setting of the RecordRef to the record. The filters replace the filters that the record had.

`SetTable` doesn't change whether the record is temporary, and it doesn't share a temporary table:

- If the RecordRef is temporary and the record isn't, the record works on the table in the database. For example, `Insert` on the record inserts the record into the database table, not into the temporary table of the RecordRef.
- If the record is temporary, it keeps its own temporary table, also when the RecordRef is temporary. To use the temporary table of the RecordRef, use [SetTable(Record, Boolean)](recordref-settable-table-boolean-method.md) with *ShareTable* set to `true`.

## Related information
[RecordRef Data Type](recordref-data-type.md)  
[Getting Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)