---
title: "Report.Break() Method"
description: "Exits from a loop or a trigger in a data item trigger of a report or XmlPort."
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
# Report.Break() Method
> **Version**: _Available or changed with runtime version 1.0._

Exits from a loop or a trigger in a data item trigger of a report or XmlPort.


## Syntax
```AL
 Report.Break()
```
## Parameters
*Report*  
&emsp;Type: [Report](report-data-type.md)  
An instance of the [Report](report-data-type.md) data type.  


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks  
 BREAK causes the current trigger to end. When used inside a loop, such as a WHILE-DO or REPEAT-UNTIL construction, BREAK interrupts the loop and causes the current trigger to end.  

 Compare this with the [QUIT Method \(Report, XMLport\)](../report/reportinstance-quit-method.md).  

> [!NOTE]
> BREAK still calls remaining triggers for the current record, but the record is omitted from the dataset. For example, if you call Break in the **OnBeforeAfterGetRecord** trigger of a report extension, the **OnAfterGetRecord** trigger of the report and the **OnAfterAfterGetRecord** trigger of the report extension still run for the current record. The child data items don't run for that record. The remaining records of the data item are skipped, and its **OnPostDataItem** trigger runs.

> [!TIP]  
> You can also use the [AL BREAK Statement](../../devenv-al-control-statements.md) to exit an iteration or loop. The difference is that the BREAK statement does not terminate the trigger. It just exits the loop.  

## Example  

```al
var
    MyVar: Integer;
    Text000: Label "The variable is now %1.";
begin
    MyVar := 0;  
    repeat  
      MyVar := MyVar + 1;  
      if MyVar = 5 then  
        CurrReport.BREAK;  
      Message(Text000,MyVar);  
    until Myvar = 10;  
    Message('After REPEAT-UNTIL loop'); //This statement is never called.  
end;
```  

 When you run the previous code, the loop will end when MyVar is 5 and the execution of the current trigger ends. Statements after the loop are not executed. 

## Related information
[Report Data Type](report-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)