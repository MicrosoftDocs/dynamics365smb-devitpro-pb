---
title: "OnQueryClosePage (Page) trigger"
description: "Runs when a page closes and before the OnClosePage trigger executes."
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

# OnQueryClosePage (Page) trigger
> **Version**: _Available or changed with runtime version 1.0._

Runs when a page closes and before the OnClosePage trigger executes.


## Syntax
```AL
trigger OnQueryClosePage(CloseAction: Action): Ok
begin
    ...
end;
```

### Parameters

*CloseAction*  
&emsp;Type: [Action](../../methods-auto/action/action-option.md)  
The CloseAction chosen by the user; usually OK or Cancel.  


## Return value

*Ok*  
&emsp;Type: [Boolean](../../methods-auto/boolean/boolean-data-type.md)  
**true** if page was closed, otherwise **false**. This value is checked after each call. The default value is **true**.  

[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

> [!IMPORTANT]  
> The trigger is also invoked when the page isn't modal, for example a page opened with `Page.Run`.  

If the page that is closing and all its child pages return **true** in the OnQueryClosePage trigger, then the [OnClosePage Trigger](devenv-onclosepage-page-trigger.md) is called for all child pages and then for the parent page.  

If an error occurs in the OnQueryClosePage trigger or it returns **false**, then the page is not closed.  

When the OnQueryClosePage trigger is called on a subpage, the *CloseAction* parameter is set to the same value as the parent page.  

You can use this trigger to write to the database.

## Related information  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)  
[OnQueryClosePage (Request Page) Trigger](../requestpage/devenv-onqueryclosepage-requestpage-trigger.md)   
[OnQueryClosePage (Request Page Extension) Trigger](../requestpageextension/devenv-onqueryclosepage-requestpageextension-trigger.md)   
[OnQueryClosePage (Page Extension) Trigger](../pageextension/devenv-onqueryclosepage-pageextension-trigger.md)
