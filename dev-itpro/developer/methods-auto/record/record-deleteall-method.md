---
title: "Record.DeleteAll([Boolean]) Method"
description: "Deletes all records in a table that fall within a specified range."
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
# Record.DeleteAll([Boolean]) Method
> **Version**: _Available or changed with runtime version 1.0._

Deletes all records in a table that fall within a specified range.


## Syntax
```AL
 Record.DeleteAll([RunTrigger: Boolean])
```
## Parameters
*Record*  
&emsp;Type: [Record](record-data-type.md)  
An instance of the [Record](record-data-type.md) data type.  

*[Optional] RunTrigger*  
&emsp;Type: [Boolean](../boolean/boolean-data-type.md)  
Specifies whether to run the AL code in the OnDelete Trigger. If this parameter is true, then the code in the OnDelete trigger will be executed. If this parameter is false, then the code in the OnDelete trigger will not be executed. The default value is false.  



[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

> [!IMPORTANT]  
> `OnDelete` doesn't run on your record variable. It runs on a new instance that has default values in its global variables, and that one instance is used for all records.

> [!NOTE]  
> Setting `RunTrigger` to **false** skips the `OnDelete` trigger of the table and the `OnBeforeDelete`, `OnDelete`, and `OnAfterDelete` triggers of table extensions. Subscribers to `OnBeforeDeleteEvent` and `OnAfterDeleteEvent` still run for each record.

## Related information
[Record Data Type](record-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)  
[AL Database Methods and Performance on SQL Server](../../../administration/optimize-sql-al-Database-methods-and-performance-on-server.md)  
