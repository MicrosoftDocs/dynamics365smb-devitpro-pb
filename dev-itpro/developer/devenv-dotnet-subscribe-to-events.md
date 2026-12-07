---
title: "Subscribe to .NET Events from AL On-Premises"
description: "Learn how to subscribe to .NET events from AL in Business Central on-premises by using global DotNet variables, WithEvents, and an asynchronous timer."
author: SusanneWindfeldPedersen
ms.date: 11/30/2026
ms.topic: concept-article
ms.author: solsen
ms.reviewer: solsen
ai-usage: ai-assisted
---

# Subscribing to events in a .NET type

With .NET interoperability in Business Central on-premises, you can configure a global `DotNet` variable to subscribe to events published by a .NET type. Set `"target": "OnPrem"` in `app.json` and reference assemblies that are compatible with your Business Central server's .NET runtime. AL triggers handle the events.

Start by declaring two .NET types from the `System` assembly in AL. The `System.Timers.Timer` type generates .NET events. The `System.Timers.ElapsedEventArgs` type supplies event information to a subscriber for the timer's `Elapsed` event.

```AL
dotnet
{
    assembly(System)
    {
        type(System.Timers.Timer; MyTimer) {}
        type(System.Timers.ElapsedEventArgs; MyElapsedEventArgs) {}
    }
}
```

You can only subscribe to events that are emitted by global variables of the .NET type marked with the `WithEvents` attribute.
For all the global variables that are marked with this attribute, the compiler will expose the events available on the type as triggers on the variable.
The syntax for declaring these triggers is `{VariableName}::{EventName}(...ParameterList)`, but IntelliSense will offer suggestions for the event name and autocomplete the parameter list.

```AL
pageextension 50101 CustomerListExt extends "Customer List"
{
    var
        [WithEvents]
        timer: DotNet MyTimer;

    trigger OnOpenPage()
    begin
        SetupTimer();
    end;

    procedure SetupTimer()
    begin
        timer := timer.Timer(2000);
        timer.AutoReset := true;
        timer.Enabled := true;
        timer.Start();
    end;

    trigger timer::Elapsed(sender: Variant; e: DotNet MyElapsedEventArgs)
    begin
     // Print a message when this event is published
        Message('%1', e.SignalTime());
        timer.Stop();
    end;
}
```

> [!NOTE]
> The timer interval is 2,000 milliseconds. The `Elapsed` event runs asynchronously, and the handler stops the timer after handling it. Don't use this pattern to guarantee exact timing or an immediate client dialog. Business Central serializes the handler's execution within the session. `Message` is queued for the client. Interactive callbacks such as `Confirm` aren't supported in this asynchronous handler.

## Related information

[Getting started with Microsoft .NET interoperability from AL](devenv-get-started-call-dotnet-from-al.md)  
[Migrating from .NET Framework to .NET Standard](devenv-migrate-from-dotnet-framework-to-dotnet-standard.md)  
[.NET control add-ins](devenv-dotnet-controladdins.md)  
[Serializing .NET Framework types](devenv-dotnet-serializing-dotnetframework-types.md)  
[Method attributes](attributes/devenv-method-attributes.md)  
[AL Language extension configuration](devenv-al-extension-configuration.md)  
