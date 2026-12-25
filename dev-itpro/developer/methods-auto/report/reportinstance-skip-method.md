---
title: "Report.Skip() Method"
description: "Skips the current iteration of the current report or XmlPort."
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
# Report.Skip() Method
> **Version**: _Available or changed with runtime version 1.0._

Skips the current iteration of the current report or XmlPort.


## Syntax
```AL
 Report.Skip()
```
## Parameters
*Report*  
&emsp;Type: [Report](report-data-type.md)  
An instance of the [Report](report-data-type.md) data type.  


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks 
 
The Skip method allows you to conditionally skip processing of the current report or XMLport. If the processing occurs inside a loop, the processing continues with the next record after the Skip method is called.  

A typical situation in which you will use SKIP is when you want to retrieve records from a related table by using values in the current record for forming a filter. If the values in the current record already indicate that no records from the related table will be retrieved, there is no need to perform this processing and you can use SKIP to avoid the processing.

> [!NOTE]
> The Skip method still calls remaining triggers for the current record, but the record is omitted from the dataset. For example, if you call Skip in the **OnBeforeAfterGetRecord** trigger of a report extension, the **OnAfterGetRecord** trigger of the report and the **OnAfterAfterGetRecord** trigger of the report extension still run for the current record. The child data items don't run for that record. If you call Skip in the **OnAfterGetRecord** trigger of the report, the rest of that trigger doesn't run.

## Example  
The following example shows how to use the Skip method to skip processing the current record if the balance field of the record is zero. Processing of records will continue until a record that has a balance of 0 is encountered.

```al
var
    Balance: Decimal;
begin
    if Balance = 0 then  
      CurrReport.Skip  
    else  
      ... // Do some processing.  
end;
```  

## Related information
[Report Data Type](report-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)