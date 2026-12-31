---
title: "ModalPageHandler attribute"
description: "Specifies that the method is a ModalPageHandler method, which handles specific pages that are run modally."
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

# ModalPageHandler attribute
> **Version**: _Available or changed with runtime version 1.0._

Specifies that the method is a ModalPageHandler method, which handles specific pages that are run modally.


## Applies to

- Method

> [!NOTE]
> The **ModalPageHandler** attribute can only be set inside codeunits with the **SubType property** set to **Test**.

## Syntax


> **Version**: _Available or changed with runtime version 1.0._
```AL
[ModalPageHandler]
procedure ModalPageHandler(var Page: TestPage)
```
> [!IMPORTANT]
> The above signature requires the ModalPageHandler method to be *global*. Learn more in [Local and global scope in AL methods](../devenv-al-methods.md%23local-and-global-scope).

> **Version**: _Available or changed with runtime version 2.1._
```AL
[ModalPageHandler]
procedure ModalPageHandler(var Page: Page; var Response: Action)
```
> [!IMPORTANT]
> The above signature requires the ModalPageHandler method to be *global*. Learn more in [Local and global scope in AL methods](../devenv-al-methods.md%23local-and-global-scope).

### Arguments
*Page*  
&emsp;Type: [TestPage](../methods-auto/testpage/testpage-data-type.md)  
A specific page.  

*Page*  
&emsp;Type: [Page](../methods-auto/page/page-data-type.md)  
A specific page.  

*Response*  
&emsp;Type: [Action](../methods-auto/action/action-option.md)  
The action that the user took on the page.  

[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

The **ModalPageHandler** method is called when a modal page is invoked in the code.

If the handler method, or a page action that it invokes, raises an error while the modal page is open, the platform tries to close the page. The following applies to a Card, List, Document, or Worksheet page that the code runs modally from a Page variable without lookup mode. The [OnQueryClosePage trigger](../triggers-auto/page/devenv-onqueryclosepage-page-trigger.md) of a part on the page runs first, with *CloseAction* set to `Action::None`. Then the trigger of the page runs with `Action::OK`. If the triggers allow the page to close, `RunModal` raises the error of the handler method or the page action.

If one of these triggers returns `false`, the page can't be closed. If the trigger of a part returns `false`, the trigger of the page doesn't run. When the `RunModal` call directly follows `asserterror`, the error is then "The page cannot be closed at this time." instead of the original error.

You use handler methods to automate tests by handling instances when user interaction is required by the code that is being tested by the test method. In these instances, the handler method is run instead of the requested user interface. The handler method should simulate the user interaction for the test case, such as validating messages, making selections, or entering values. You declare a handler type attribute on the method. Learn more about handler methods in [Create Handler Methods](../devenv-creating-handler-methods.md).

## Related information  
[Get Started with AL](../devenv-get-started.md)  
[Developing Extensions](../devenv-dev-overview.md)  