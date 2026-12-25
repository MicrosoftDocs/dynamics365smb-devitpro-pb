---
title: "OnAfterAssignField (Xml Port Field Attribute) trigger"
description: "Runs after a field has been assigned a value and before it is validated and imported."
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

# OnAfterAssignField (Xml Port Field Attribute) trigger
> **Version**: _Available or changed with runtime version 1.0._

Runs after a field has been assigned a value and before it is validated and imported.


## Syntax
```AL
trigger OnAfterAssignField()
begin
    ...
end;
```



[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks  
This trigger is only used to import data. It gives you access to the values in the imported record and is typically used to manipulate data that is being imported.  

If the attribute is empty in the imported XML, this trigger doesn't run, and the **OnValidate** trigger of the table field doesn't run either. For an empty field element, the [OnAfterAssignField (Xml Port Field Element) trigger](../xmlportfieldelement/devenv-onafterassignfield-xmlportfieldelement-trigger.md) does run.

## Related information  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)  
[OnAfterAssignField (Xml Port Field Element) Trigger](../xmlportfieldelement/devenv-onafterassignfield-xmlportfieldelement-trigger.md)
