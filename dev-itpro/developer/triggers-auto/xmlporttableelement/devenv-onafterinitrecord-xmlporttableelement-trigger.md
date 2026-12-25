---
title: "OnAfterInitRecord (Xml Port Table Element) trigger"
description: "Runs after a record is loaded."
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

# OnAfterInitRecord (Xml Port Table Element) trigger
> **Version**: _Available or changed with runtime version 1.0._

Runs after a record is loaded.


## Syntax
```AL
trigger OnAfterInitRecord()
begin
    ...
end;
```



[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks  
 This trigger is only used to import data. It is typically used to set up the preconditions for the record before it is inserted into the database table.  

If the table element has no nested table element, the triggers run in this order for each imported record:

1. The **OnAfterInitRecord** trigger runs. The record doesn't contain the imported values yet.
2. The imported values are assigned to the fields of the record. The **OnAfterAssignField** triggers run in this step.
3. The [OnBeforeInsertRecord](devenv-onbeforeinsertrecord-xmlporttableelement-trigger.md) trigger runs. If the import changes an existing record, the [OnBeforeModifyRecord](devenv-onbeforemodifyrecord-xmlporttableelement-trigger.md) trigger runs instead.

To evaluate the imported values, use the **OnBeforeInsertRecord** and **OnBeforeModifyRecord** triggers. If you assign a value to a field in the **OnAfterInitRecord** trigger, an imported value for the same field replaces it, even if the XML element is empty.

If the [AutoUpdate Property](../../properties/devenv-autoupdate-property.md) is **true** and the record already exists, the record in the **OnAfterInitRecord** trigger doesn't contain the stored values either. A value that you assign there to a field that the XMLport doesn't import isn't stored.

## Related information  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)  
