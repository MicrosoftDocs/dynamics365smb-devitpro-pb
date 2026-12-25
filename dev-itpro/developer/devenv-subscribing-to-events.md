---
title: Subscribing to events
description: Designing event subscribers in AL for Business Central. 
ms.custom: bap-template
ms.date: 12/26/2026
ms.topic: how-to
author: SusanneWindfeldPedersen
ai-usage: ai-assisted
---
 
# Subscribing to events

To handle events, you design event subscribers. Event subscribers determine what actions to take in response to an event that is raised. An event subscriber is a method that listens for a specific event that is raised by an event publisher. The event subscriber includes code that defines the business logic to handle the event. When the published event is raised, the event subscriber is called and its code is run.  

Subscribing to an event tells the runtime that the subscriber method must be called whenever the publisher method is run, either by code (as with business and integration events) or by the system (as with trigger events). The runtime establishes the link between an event raised by the publisher and its subscribers, by looking for event subscriber methods.  

There can be multiple subscribers to the same event from various locations in the application code. When an event is raised, the subscriber methods are run one at a time in no particular order. You can't specify the order in which the subscriber methods are called.  

> [!NOTE]  
> With [!INCLUDE [prod_short](includes/prod_short.md)] 2023 release wave 1, the event publisher parameter in event subscribers now supports being an identifier, allowing full navigability and increased developer productivity. Prior to this release the event publisher parameter was string literals only. With this release, a code action is introduced to help convert event subscriber syntax. For more information, see [Code actions](devenv-code-actions.md).

## Creating an event subscriber method  

You create an event subscriber method just like other methods except that you specify properties that set up the subscription to an event publisher. The procedure is slightly different for database and page trigger events than for business and integration events. Business and integration events are raised by event publisher methods in application code. Trigger events are predefined system events that are raised automatically on tables and pages.  

For an explanation about the different types, see [Event Types](devenv-event-types.md).  

### To create an event subscriber method

1. Decide which codeunit to use for the event subscriber method.  

     You can create a new codeunit or use an existing one.  

2. Add an AL method to the codeunit.  

     We recommend that you give the method a name that indicates what the subscriber does, and has the format *[Action][Event]*. *[Action]* is text that describes what the method does. *[Event]* is the name of the event publisher method to which it subscribes.

3. Add code to the method for handling the event. 

4. Decorate the event subscriber method with the [EventSubscriber attribute](attributes/devenv-eventsubscriber-attribute.md). See the following example code for the syntax.  

    ```AL
    [EventSubscriber(ObjectType::<Event Publisher Object Type>, <Event Publisher Object>, '<Published Event Name>', '<Published Event Element Name>', <SkipOnMissingLicense>, <SkipOnMissingPermission>)]
    ```

    Set the arguments according to the following table. For optional arguments, if you don't want to set a value, use an empty value (`''`). In this case, the default value, if any, is used. 

    |Argument|Description|Optional|
    |--------|------------|-------|
    |`<Event Publisher Object Type>`|Specify the type of object that publishes the event. This argument can be `Codeunit`, `Page`, `Report`, `Table`, or `XMLPort`. |no|
    |`<Event Publisher Object>`|Specify the object that publishes the event. You can set this argument to the ID, such as `50100`, or the recommended way is to use the object name by using the syntax `<Object Type>::"<Object Name>"`, such as `Codeunit::"MyPublishers"`, or for database triggers `Database::"Customer"`.|no|
    |`<Published Event Name>`|Specify the name of method that publishes the event in the object that is specified by the `<Event Publisher Object>` parameter. |no|
    |`<Published Event Element Name>`|Specifies the table field, page control, or page action that the trigger event pertains to. This argument only requires a value for the trigger events `OnBeforeValidateEvent` and `OnAfterValidateEvent` of a table or page, and `OnBeforeActionEvent` and `OnAfterActionEvent` of a page. For a page, specify the name of the control or action on the page.|no|
    |`<SkipOnMissingLicense>`|Set to `true` to skip the event subscriber method call if the user's license doesn't cover the event subscriber codeunit. If `false`, an error is thrown and the code execution stops. `false` is the default.|yes|
    |`<SkipOnMissingPermission>`|Set to `true` to skip the event subscriber method call if the user doesn't have the correct permissions the event subscriber codeunit. If `false`, an error is thrown and the code execution stops. `false` is the default.  |yes|
   
    > [!TIP]  
    > There are a couple of things that can make defining an event subscriber method easier. You can use the `teventsub` snippet to get started. Then, typing the keyboard shortcut <kbd>Ctrl</kbd>+<kbd>Space</kbd> displays IntelliSense to help you fill the attribute arguments and discover, which events are available. Or, use the <kbd>Shift</kbd>+<kbd>Alt</kbd>+<kbd>E</kbd> keyboard shortcut to look up the event you want to subscribe to and insert the code.

5. Optionally, set the codeunit's **EventSubscriberInstance** property to specify how the event subscriber method will be bound to the instance of this codeunit.

    For more information, see the [EventSubscriberInstance property](properties/devenv-eventsubscriberinstance-property.md).

## Example 1

This example creates the codeunit **50101 MySubscribers** to subscribe to an event that has been published by the event publisher method called `OnAddressLineChanged` in the codeunit **50100 MyPublishers**. The event is raised by a change to the **Address** field on page **21 Customer Card**. This example assumes:

- The codeunit **50100 MyPublishers** with the event publisher method `OnAddressLineChanged` already exists. For an example, see [Publishing event example](devenv-publishing-events.md#example-of-an-integration-event-publisher).
- The code for raising the `OnAddressLineChanged` event is added to the **Customer Card** page. For an example, see [Raising event example](devenv-raising-events.md#example-raise-an-event-from-a-page).

The following code creates a codeunit called **50101 MySubscribers** that includes an event subscriber method, called `CheckAddressLineOnAddressLineChanged`. The method includes code for handling the published event.

```AL
codeunit 50101 MySubscribers
{
    EventSubscriberInstance = StaticAutomatic;

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"MyPublishers", 'OnAddressLineChanged', '', true, true)]
    procedure CheckAddressLineOnAddressLineChanged(line : Text[100])
    begin
        if (StrPos(line, '+') > 0) then begin
            Message('Can''t use a plus sign (+) in the address [' + line + ']');
        end;
    end;
}
```

> [!NOTE]  
> This example is part of a larger, simple scenario where when users change the address of a customer on the page **21 Customer Card**, you want to check that the address doesn't include a plus sign (+). If it does, you want to return a message to the user. For a description of this scenario and all the code involved, see [Event example](devenv-events-example.md).

## Example 2

This example achieves the same as example 1, except it subscribes to the page trigger event `OnBeforeValidateEvent` on the `Address` field instead. By using the page trigger, you avoid creating an event publisher and adding code to raise the event. The event is raised automatically by the system.

```AL
codeunit 50101 MySubscribers
{
    EventSubscriberInstance = StaticAutomatic;

    [EventSubscriber(ObjectType::Page, Page::"Customer Card", 'OnBeforeValidateEvent', 'Address', true, true)]
    local procedure CheckAddressLineOnBeforeValidateEvent(var Rec : Record Customer)
    begin
        if (StrPos(Rec.Address, '+') > 0) then begin
            Message('Can''t use a plus sign (+) in the address [%1]', Rec.Address);
        end;
    end;
}
```

## Related information

[Publishing events](devenv-publishing-events.md)   
[Raising events](devenv-raising-events.md)   
[Event types](devenv-event-types.md)   
[Events in AL](devenv-events-in-al.md)  
[EventSubscriberInstance property](properties/devenv-eventsubscriberinstance-property.md)  
[EventSubscriber attribute](attributes/devenv-eventsubscriber-attribute.md)  
