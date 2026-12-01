---
title: Extending Error Messages with Recommendations
description: Extend Business Central error messages with recommended actions by using the error-management framework, fix interfaces, enums, and action handlers.
author: SusanneWindfeldPedersen
ms.date: 11/30/2026
ms.topic: concept-article
ms.author: solsen
ms.reviewer: solsen
ai-usage: ai-assisted
---

<a name="extending-error-messages-with-recommendations"></a>

# Extend error messages with recommended actions

Improving error handling and error messages reduces friction for users and highly impacts the user experience. Being able to resolve an error message by following a clear, informative error message helps users understand what went wrong and how to correct it, which reduces frustration, and improves user satisfaction.

In [!INCLUDE [prod_short](includes/prod_short.md)], the user can use the actionable error messages displayed on the **Error Messages** page to resolve issues and continue working. The **Error Messages** page displays error-message records supplied by the error-management framework. When a record has a recommended action, users can apply that action from the page.

This article explains the technical framework for extending error messages with recommendations using the **Error Messages with Recommendations** app. It describes the key components, interfaces, and events that enable you to create actionable error messages from the `ErrorMessageManagement` codeunit.

## Technical implementation details

In the following sections, you find more details on how the **Error messages with recommendations** extension can be used to raise actionable errors.

### Base Application

<a name="codeunit-errormessagemanagement"></a>

#### Error Message Management codeunit

In the Base Application you can find the [ErrorMessageManagement codeunit](/dynamics365/business-central/application/base-application/codeunit/system.utilities.error-message-management). When an error handler is active and a last-logged error message is available, `AddSubContextToLastErrorMessage` raises the `OnAddSubContextToLastErrorMessage` event. Subscribers can use the supplied subcontext to update the error message and select an action implementation.

In the Base Application on the `ErrorMessageManagement` codeunit, you find the `AddSubContextToLastErrorMessage` procedure.

```al
procedure AddSubContextToLastErrorMessage(Tag: Text; VariantRec: Variant)
```

The `DimensionManagement` codeunit calls this procedure from `LogSameCodeWrongDimErrWithSubContext` and `LogNoCodeFilledDimErrWithSubContext`. These procedures pass a `Dimension Set Entry` record with the tags `DimensionCodeSameError` and `DimensionCodeMustBeBlank`, respectively.

Use `Tag` to identify the error message in the subscriber. `VariantRec` can be used to pass the sub-contextual information. `TempErrorMessage` is the error message record under consideration.

### Error messages with recommendations

<a name="codeunit-id-7900-errormessagesactionhandler"></a>

#### ErrorMessagesActionHandler codeunit, ID 7900

This codeunit handles the drill-down operation and the **Accept recommended action** on the **Error Messages** page.

It handles drill-down to the recommended action of an error message to run it with a confirmation dialog box. When the user confirms the action, the error message fix implementation is run for the selected error message:

```al
procedure OnActionDrillDown(var ErrorMessage: Record "Error Message")
```

The bulk action processes selected messages that have a fix implementation and aren't already fixed. If a fix fails through the handled execution path, it marks that message as failed and continues with the remaining eligible messages:

```al
procedure ExecuteActions(var ErrorMessages: Record "Error Message" temporary)
```

<a name="codeunit-id-7901-execute-error-action"></a>

#### Execute Error Action codeunit, ID 7901

Codeunit 7901 "Execute Error Action" calls the `ErrorMessageFix` implementation. Codeunit 7905 `ErrorMessagesActionHandlerImpl` wraps that call in `ExecuteActionWithCollectErr`, which uses `ErrorBehavior::Collect` and `CommitBehavior::Ignore`. This wrapper allows handled fix errors to be collected so processing can continue.

> [!NOTE]
> Commits are ignored inside the implementation of the `ErrorMessageFix` interface.

### ErrorMessageFix interface

Implement the `ErrorMessageFix` interface and extend the `"Error Msg. Fix Implementation"` enum.

- Implement the `ErrorMessageFix` interface
  Begin by creating a codeunit that implements the `ErrorMessageFix` interface. This interface defines the methods required to provide a fix for specific errors. By implementing this interface, you can define the logic needed to resolve the errors programmatically.

- Extend the enum (ID 7901) `"Error Msg. Fix Implementation"`
  Extend the enum (ID 7901) named `"Error Msg. Fix Implementation"` to include the implemented codeunit. This enum is used to map specific error messages to their corresponding fix implementations.


## Example usage to fix an error raised from the Base Application

The `ErrorMessagesWithRecommendations` extension is available in the [BCApps open-source repo](https://github.com/microsoft/BCApps/tree/main/src/Apps/W1/ErrorMessagesWithRecommendations/App/src/Implementation). Here you can see an example of how the error messages with recommendations framework is implemented and how error messages raised from the Base Application are fixed. The next sections explain the details of the implementation.

<a name="codeunit-id-7903-dimension-code-same-error-and-codeunit-id-7904-dimension-code-must-be-blank"></a>

### Dimension fix codeunits, IDs 7903 and 7904

Codeunit 7903 "Dimension Code Same Error" and codeunit 7904 "Dimension Code Must Be Blank" subscribe to the event `OnAddSubContextToLastErrorMessage` and update the error message record based on the `Tag`.
These codeunits set `TempErrorMessage."Error Msg. Fix Implementation"` to a value from the `"Error Msg. Fix Implementation"` enum, ID 7901, that identifies the error-message action implementation.

## Related information

[ErrorMessageManagement codeunit](/dynamics365/business-central/application/base-application/codeunit/system.utilities.error-message-management)  
