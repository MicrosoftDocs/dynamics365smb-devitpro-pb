---
title: "Publishing Events in AL for Business Central"
description: Create business and integration event publishers in AL for Business Central, choose attribute values, and make events available to subscribers.
ms.date: 12/07/2026
ms.topic: how-to
author: SusanneWindfeldPedersen
ai-usage: ai-assisted
---

# Publishing events

Publish an event to make it available for subscribers in your application or other extensions. To publish an event, add an AL procedure with an event publisher attribute. Declaring the publisher doesn't raise the event; your application must call it where subscribers need to react.

- For business and integration events, manually create an event publisher method for each event that you want to publish. An event publisher method declares the event in the application and makes it available for subscription. However, it doesn't raise the event. After you publish an event, raise it in your application so event subscribers can react and handle the event.

- Trigger events don't require publisher methods. Trigger events are predefined event publisher methods that run automatically at runtime. So trigger events are readily available to subscribers by default.

## Creating a publisher for business and integration events
Create an event publisher method the same way you create any method in AL. Set specific attributes to make it an event publisher. An event publisher method must meet the following requirements for your code to compile:

- An event publisher method can't include any code except comments.

- An event publisher method can't have a return value, variables, or text constants.

The following procedure provides an outline of the tasks involved in creating an event publisher method for declaring an event.<!--NAV The tasks are performed from the [!INCLUDE[nav_dev_long](includes/nav_dev_long_md.md)]. For detailed step-by-step instructions, see [Walkthrough: Publishing, Raising, and Subscribing to an Event in Microsoft Dynamics NAV](Walkthrough-Publishing-Raising-and-Subcribing-to-an-Event-in-Microsoft-Dynamics-NAV.md).-->

### Create an event publisher method

1.  Decide where to include the event publisher method.

    Choose an object that supports event publisher procedures, such as a codeunit, page, or table. You can create a new object or use an existing one.

2.  Add an AL method to the object.

    If only the object that defines the publisher should raise the event, make the procedure `local`. A local business or integration event remains available to subscribers in other objects.

    Use a name that follows the `On<Event>` convention, such as `OnAddressLineChanged`. This naming pattern isn't a compiler requirement.

3.  Add an [IntegrationEvent attribute](attributes/devenv-integrationevent-attribute.md) or [BusinessEvent attribute](attributes/devenv-businessevent-attribute.md). The following templates show their required parameters:

    ```AL
    [IntegrationEvent(IncludeSender : Boolean, GlobalVarAccess : Boolean)]
    ```

    or

    ```AL
    [BusinessEvent(IncludeSender : Boolean)]
    ```

4.  Add parameters to the method as needed.

    Use supported parameter types that subscribers can access. Event subscriptions don't support `SecretText` parameters. Use `var` on a publisher parameter when subscribers should be able to change its value.

    Expose the information subscribers need, but avoid unnecessary parameters that constrain future changes to the event contract.

> [!TIP]
> Use the `teventint` snippet for an integration event or the `teventbus` snippet for a business event to get started.

Learn more about choosing an event kind in [Event types](devenv-event-types.md).

You can now add code that raises the event by calling the publisher procedure, and subscriber methods that handle the event.

> [!NOTE]
> A page doesn't need a `SourceTable` merely to publish a custom business or integration event. Define the information subscribers need as event parameters. Page trigger events with implicit record parameters have separate requirements.

Subscribers must also be able to access the publishing object. If its `Access` is `Internal`, subscriptions are limited to the same app and apps granted access through `internalsVisibleTo`. Making the publisher procedure `local` doesn't bypass the access check for the object.

### Choose event attribute values

The attribute arguments control what subscribers can access:

| Parameter | Guidance |
|-----------|----------|
| `IncludeSender` | When `true`, subscribers can add a `sender` parameter for the publishing object instance and call its accessible procedures. This setting doesn't expose local procedures or global variables directly. Use `false` when the event parameters supply the information subscribers need. |
| `GlobalVarAccess` | For integration events, enables subscribers to access publisher global variables through parameters with matching names and types. A `var` subscriber parameter can write back to the variable. Use explicit event parameters instead. This legacy mechanism is still supported, but can produce a compiler warning. |
| `Isolated` | An optional Boolean argument supported by both attributes in runtime 9.0 and later. It defaults to `false`. Learn more about its transaction behavior in [Isolated events](devenv-events-isolated.md). |

The preceding templates omit the optional `Isolated` argument. The following example keeps `IncludeSender` and `GlobalVarAccess` set to `false` because its text parameter provides the information the subscriber needs.

## Example of an integration event publisher

This example creates codeunit `50100 MyPublishers` with the non-local event publisher procedure `OnAddressLineChanged`. The event has one `Text[100]` parameter. A procedure in another object can call this publisher to raise the event.

> [!NOTE]
> This publisher is part of a larger scenario. When a user changes **Address** on the **Customer Card** page, a subscriber checks whether the address contains a plus sign and displays a message if it does. Page `21 "Customer Card"` raises the event through a page extension; the following publisher doesn't perform the validation itself. Learn more about the scenario and its complete code in [Event example](devenv-events-example.md).

```AL
codeunit 50100 MyPublishers
{
    [IntegrationEvent(false, false)]
    procedure OnAddressLineChanged(line : Text[100])
    begin
    end;
}
```
The next step is to call the publisher from your application. Learn more about raising this event in [Raising event example](devenv-raising-events.md#example-raise-an-event-from-a-page).

## Related information
[Raising events](devenv-raising-events.md)  
[Subscribing to events](devenv-subscribing-to-events.md)  
[Events in AL](devenv-events-in-al.md)  
