---
title: Create Handler Methods for Automated Tests
description: Create test codeunits, test methods, and test pages to test your application. To automate tests, create special handler methods for UI interactions.
ms.date: 12/25/2026
ms.reviewer: solsen
ms.topic: how-to
author: SusanneWindfeldPedersen
ms.author: solsen
ai-usage: ai-assisted
---

# Create handler methods

You can create test codeunits, test methods, and test pages to test your application. We recommend that you create tests that can be automated. To create automated tests, you must write code to handle all UI interactions so that the tests don't require user interaction when they're running. To do this, you create special handler methods. 
  
You can use the following handler methods:

|Method type|Purpose|Signature|  
|-----------|-------|---------|
|[MessageHandler](attributes/devenv-messagehandler-attribute.md)|Handles **Message** statements.|\<*Function name*>\(\<*Message*>: Text\[1024\]\)<img width=210/>|  
|[ConfirmHandler](attributes/devenv-confirmhandler-attribute.md)| Handles **Confirm** statements.|\<*Function name*>\(\<*Question*>: Text\[1024\]; var \<*Reply*>: Boolean\)|
|[StrMenuHandler](attributes/devenv-strmenuhandler-attribute.md)| Handles **StrMenu** statements.|\<*Function name*>\(\<*Options*: Text\[1024\]; var \<*Choice*>: Integer; \<Instruction>: Text\[1024\]\)|
|[PageHandler](attributes/devenv-pagehandler-attribute.md)| Handles specific pages that aren't run modally.|\<*Function name*>\(var \<Page>: Page \<*page id*>\)<br /><br /> \<*Function name*>\(var \<Page>: TestPage \<*testpage id*>\)|
|[ModalPageHandler](attributes/devenv-modalpagehandler-attribute.md)|Handles specific pages that are run modally.|\<*Function name*>\(var \<Page>: Page \<*page id*>; var \<Response>: Action\)<br /><br /> \<*Function name*>\(var \<Page>: Page \<*testpage id*>\)|  
|[ReportHandler](attributes/devenv-reporthandler-attribute.md)| Handles specific reports. If you create a **ReportHandler** method, the report's `OnInitReport` trigger and the request page's `OnInit` trigger run first. The method then replaces the rest of the report run, including the request page, and a **RequestPageHandler** isn't called. Only create a **RequestPageHandler** if you aren't using a ReportHandler.|\<*Function name*>\(var \<Report>: Report \<*report id*>\)|  
|[FilterPageHandler](attributes/devenv-filterpagehandler-attribute.md) |Handles a specific filter page. The FilterPageHandler tests the UI that the [FilterPageBuilder Data Type](methods-auto/filterpagebuilder/filterpagebuilder-data-type.md) generates.|\<*Function name*>\(var \<Record1>: RecordRef\)\[, var \<Record2>: RecordRef\] \[, ...\]): Boolean|
|[RequestPageHandler](attributes/devenv-requestpagehandler-attribute.md)| Handles the request page of a specific report.|\<*Function name*>\(var \<RequestPage>: TestRequestPage\)|  
|[HyperlinkHandler](attributes/devenv-hyperlinkhandler-attribute.md)| Handles specific hyperlinks.|\<*Function name*>\(\<Hyperlink>: Text\[1024\]\)|  
|[SendNotificationHandler](attributes/devenv-sendnotificationhandler-attribute.md)| Handles **Send** statements.|\<*Function name*>\(\<*TheNotification*>: Notification\): Boolean|  
|[RecallNotificationHandler](attributes/devenv-recallnotificationhandler-attribute.md)|Handles **Recall** statements.|\<*Function name*>\(\<*TheNotification*>: Notification\): Boolean|  
|[SessionSettingsHandler](attributes/devenv-sessionsettingshandler-attribute.md)| Handles **RequestSessionUpdate** statements.|\<*Function name*>\(var \<*SessionSettings*>: SessionSettings\): Boolean|

## How to create a handler method  

To create a handler method, you set one of the handler attributes on a method. You must use the method signature specified for the handler attribute that you're using, as illustrated in this code example.

```al
[MessageHandler]
procedure MessageHandler(Message: Text[1024])
begin
    Assert.IsTrue(StrPos(Message, MSG_HAS_BEEN_CREATED) > 0, Message);
end;
```

The parameters of the methods that are being handled are passed as parameters to the handler methods. For example, when **Message** is called in a test method, the parameter of the **Message** method is passed as the parameter of the **MessageHandler** method. For page and report handlers, the page, report, or request page is passed as the parameter of the **PageHandler**, **ModalPageHandler**, **ReportHandler**, or **RequestPageHandler**.

You can call handler methods from methods that have the [Test attribute](attributes/devenv-test-attribute.md) and then specify the handler methods that it uses in the [HandlerFunctions attribute](attributes/devenv-handlerfunctions-attribute.md). The code inside the test method should simulate that the UI was raised and someone entered values or took actions. You can specify more than one handler method by separating the handler method names with a comma.

> [!NOTE]
> Every handler method that you enter in the [HandlerFunctions attribute](attributes/devenv-handlerfunctions-attribute.md) of a test method must be called at least one time in the test method. If you run a test method that has a handler method listed but isn't called, the test fails.

The following example shows a test method that uses the [HandlerFunctions attribute](attributes/devenv-handlerfunctions-attribute.md) to call the **MessageHandler** method.

```al
[Test]
[HandlerFunctions('MessageHandler')]
procedure ApproveRequestForPurchCreditMemo()
var
    PurchHeader: Record "Purchase Header";
begin
    ApproveRequestForPurchDocument(PurchHeader."Document Type"::"Credit Memo");
end;
```
 
## Related information  

[Testing the application](devenv-testing-application.md)  
[AL methods](methods-auto/library.md)
