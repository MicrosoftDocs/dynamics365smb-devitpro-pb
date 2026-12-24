---
title: "OnOpenPage (Page) trigger"
description: "Runs after a page is initialized and run."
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

# OnOpenPage (Page) trigger
> **Version**: _Available or changed with runtime version 1.0._

Runs after a page is initialized and run.


## Syntax
```AL
trigger OnOpenPage()
begin
    ...
end;
```



[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

This trigger is executed after the [OnInit Trigger](devenv-oninit-page-trigger.md).  

You use the **OnOpenPage** trigger to change dynamic properties, including those which can only be changed when the page is opened, such as the [Visible Property](../../properties/devenv-visible-property.md). You can also write to the database from the trigger.  

A variable that the [Visible Property](../../properties/devenv-visible-property.md) uses can also be set in the **OnInit** trigger. The property isn't limited to columns. For example, it also works on cue groups. 

If an error occurs in the trigger execution, then the page closes.  

> [!NOTE]  
> If you use the [LockTable Record](../../methods-auto/record/record-locktable-method.md) in the OnOpenPage trigger, then the table lock will be released when the trigger completes execution and not when the user closes the page.  

> [!NOTE]  
> The **OnOpenPage** trigger does not support calls to control add-in methods and properties because the trigger is invoked before the page is instantiated. <!-- For more information see, [Exposing Methods and Properties in a Windows Client Control Add-in](exposing-methods-and-properties-in-a-windows-client-pagefield-add-in.md).-->

## Related information  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)  
[OnOpenPage (Request Page) Trigger](../requestpage/devenv-onopenpage-requestpage-trigger.md)  
[OnOpenPage (Request Page Extension) Trigger](../requestpageextension/devenv-onopenpage-requestpageextension-trigger.md)  
[OnOpenPage (Page Extension) Trigger](../pageextension/devenv-onopenpage-pageextension-trigger.md)
