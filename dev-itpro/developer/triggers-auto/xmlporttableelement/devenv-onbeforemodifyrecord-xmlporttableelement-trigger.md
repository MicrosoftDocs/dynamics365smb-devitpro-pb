---
title: "OnBeforeModifyRecord (Xml Port Table Element) trigger"
description: "Runs after a record is read from the input stream and before the existing record in the database is modified."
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

# OnBeforeModifyRecord (Xml Port Table Element) trigger
> **Version**: _Available or changed with runtime version 1.0._

Runs after a record is read from the input stream and before the existing record in the database is modified.


## Syntax
```AL
trigger OnBeforeModifyRecord()
begin
    ...
end;
```



[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks  
 This trigger is used when you import data from an XMLport and then update an existing record in a table with the data from the XMLport.  
  
 If the [AutoSave Property](../../properties/devenv-autosave-property.md) is **false**, then although the record is not modified automatically, the **OnBeforeModifyRecord** trigger is still called before the modification would have occurred.  

The trigger also runs for a record that the same import inserted, if the import then inserts child records for it from a nested table element that is linked to it with the LinkTable and LinkFields properties. After the child records, the parent record is modified. This also happens if the AutoReplace and AutoUpdate properties aren't set. In that case, the **OnModify** trigger of the table also runs.

## Related information  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)  
