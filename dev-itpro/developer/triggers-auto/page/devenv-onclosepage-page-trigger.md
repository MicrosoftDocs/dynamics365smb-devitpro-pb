---
title: "OnClosePage (Page) trigger"
description: "Runs when a page closes after the OnQueryClosePage trigger is run."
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

# OnClosePage (Page) trigger
> **Version**: _Available or changed with runtime version 1.0._

Runs when a page closes after the OnQueryClosePage trigger is run.


## Syntax
```AL
trigger OnClosePage()
begin
    ...
end;
```



[//]: # (IMPORTANT: END>DO_NOT_EDIT)


## Remarks

> [!IMPORTANT]  
> The trigger is also invoked when the page isn't modal, for example a page opened with `Page.Run`.

This trigger is initiated by a user action, such as when the user chooses the **Close** button, or by the CurrPage.CLOSE  being called.  

You can write to the database from this trigger.

## Related information  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)  
[OnClosePage (Request Page) Trigger](../requestpage/devenv-onclosepage-requestpage-trigger.md)  
[OnClosePage (Request Page Extension) Trigger](../requestpageextension/devenv-onclosepage-requestpageextension-trigger.md)  
[OnClosePage (Page Extension) Trigger](../pageextension/devenv-onclosepage-pageextension-trigger.md)
