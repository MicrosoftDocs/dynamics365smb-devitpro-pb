---
title: "OnAfterSetupPrinters Event Reference"
description: Register printers with the OnAfterSetupPrinters event in Business Central and define valid payloads for paper trays, sizes, copies, and orientation.
ms.date: 12/07/2026
ms.topic: reference
author: jswymer
ai-usage: ai-assisted
---
# OnAfterSetupPrinters event

Use the `OnAfterSetupPrinters` event to register printers and their settings. This reference describes the event and the printer payload.

## How to use the event

Subscribe to `OnAfterSetupPrinters` to add printer names and JSON payloads to the printer dictionary. Each payload describes settings such as paper sizes and paper trays. Users select a printer for a report on the **Printer Selections** page. Learn more about subscribing to printing events in [Developing printer extensions overview](devenv-reports-printing.md).

## Codeunit that publishes the event

Codeunit `44 ReportManagement`.

## When the event is raised

The system requests printer setups when it enumerates the virtual `Printer` table. This includes the following actions:

- Open a page that uses the virtual `Printer` table as its source.
- Open the lookup for **Printer Name** on page `64 Printer Selections`.
- Run **Print** or **Preview** for a report that needs settings from an extension printer, such as the paper size.

Printer setups can be requested more than once in a session. A report instance caches its printer setups, so don't rely on a new event call for every action.

### Relationship to the platform event

`SetupPrinters` is the platform business event in codeunit `2000000005 "Reporting Triggers"`. `ReportManagement` subscribes to that event and raises `OnAfterSetupPrinters` with the same dictionary. The platform then validates the accumulated printer setups.

In an extension that depends on the base application, subscribe to `OnAfterSetupPrinters` as described here. A platform-level extension can subscribe directly to `SetupPrinters`. Don't register the same printer through both events. These events aren't separate registration stores or phases, and this sequence doesn't establish an order among independent subscribers.

## Syntax of the event

<!--
```
[EventSubscriber(ObjectType::Codeunit, Codeunit::"ReportManagement", 'OnAfterSetupPrinters', '', true, true)]
procedure SetupPrinters(var Printers: Dictionary of [Text[250], JsonObject])
```
-->
```AL
[IntegrationEvent(false, false)]
local procedure OnAfterSetupPrinters(var Printers: Dictionary of [Text[250], JsonObject])
```

## Parameters of the event

`Printers`

The `Printers` parameter is a [Dictionary](methods-auto/dictionary/dictionary-data-type.md) of type `Dictionary of [Text[250], JsonObject]`. Each key is a printer name, and its value is the printer's JSON *payload*. The payload describes paper sizes, paper trays, default copies, and other settings.

Use a nonblank printer name of up to 250 characters that is unique ignoring case.

## <a name="printpayload"></a>Printer payload

The following complete example shows all the payload attributes, including a custom paper size of 210 by 297 millimeters.

```json
{
    "version": 1,
    "description": "My Custom Printer",
    "duplex": false,
    "color": false,
    "defaultcopies": 1,
    "papertrays":
    [
        {
            "papersourcekind": "Custom",
            "paperkind": "Custom",
            "units": "MM",
            "height": 297,
            "width": 210,
            "landscape": false
        }
    ]
}
```

- The `version` and `papertrays` attributes are mandatory.
- The `papertrays` attribute must contain at least one paper tray setup.
- Each individual paper tray setup is defined within brackets `{ }` and must include the attributes `papersourcekind` and `paperkind`.

Omitted optional attributes use the defaults described below. Unknown attributes are rejected. The compact serialized payload must not exceed 2,048 characters.

Given this information, the minimum payload looks like this:

```json
{
    "version":1,
    "papertrays":
    [
        {
            "papersourcekind":"Upper",
            "paperkind":"A4"
        }
    ]
}
```

If the required attributes aren't provided, a general error similar to the following error occurs at runtime:

"The provided payload for printer 'My Printer' is not formatted correctly. Please update the payload and try again."

### Attributes of the printer payload

`version`

The only supported payload version is `1`. If the value is less than or greater than 1, an invalid payload version error like the following error is shown:

"The payload version '2' is not valid for the printer 'My Printer'. The version must be a positive number not greater than 1. Please change the version and try again."

`description`

Specifies an alternative or friendly description for the printer. It doesn't replace the dictionary key that identifies the printer. The default is an empty string. If the description exceeds 250 characters, a description-length error like the following error is shown:

"The description of the printer 'My Printer' exceeds the limit of 250 characters (current length: 300 characters). Please change the description and try again."

`duplex`

Specifies whether the printer supports duplex (double-sided) printing. `true` specifies that the printer supports duplex printing; `false` specifies that it doesn't.

> [!NOTE]
> The default is `false`. The platform passes this value in the report payload. Your extension determines how to apply duplex printing to the physical printer.

`color`

Specifies whether the printer supports color printing. `true` specifies that the printer supports color printing; `false` specifies that it doesn't.

> [!NOTE]
> The default is `false`. The platform passes this value in the report payload. Your extension determines how to apply color printing to the physical printer.

`defaultcopies`

Specifies the default number of copies. The default is `1`. Valid values are integers from 1 through 32,767.

> [!NOTE]
> The platform passes this value in the report payload. Your extension determines how many copies to print; the attribute doesn't automatically configure the physical printer.

If the value exceeds 32767, an error like the following error is shown:

"The provided payload for printer 'My Printer' is not formatted correctly. Please update the payload and try again."

If the value is 0 or a negative integer within the underlying 16-bit range, an error like the following error is shown:

"The value for the default copies parameter for the printer 'My Printer' must be a positive number. Please update the parameter and try again."

`papertrays`

Specifies a setup for one or more paper trays that the printer has. Each paper tray setup is defined within a set of brackets `{ }` and separated by a comma. A paper tray setup must contain a `papersourcekind` and `paperkind` attribute. Other attributes are optional.

There can be a maximum of 14 paper trays. The first defined paper tray in the list will be considered as the default paper tray.

If `papertrays` is an empty array, the following error occurs:

"The printer 'My Printer' is missing a setup for paper trays in the payload. Please provide the required information and try again."

`papersourcekind`

Specifies the paper source for the tray. Use one of the 14 supported source kinds. You can use its name, such as `AutomaticFeed`, or its number, such as `7`. Learn more about the source kinds in [PaperSourceKind enum](/dotnet/api/system.drawing.printing.papersourcekind).

The `papersourcekind` must be unique within the paper trays. A name and number that identify the same source kind also count as duplicates. If the values aren't unique, an error like the following error occurs:

"The printer 'My Printer' already has the paper source kind 'Upper'. Please change the paper source kind and try again."

`paperkind`

Specifies the paper size for the tray. Use a supported paper kind, either its name, such as `A4`, or its number, such as `9`. Learn more about the size definitions in [PaperKind enum](/dotnet/api/system.drawing.printing.paperkind).

If you use any value other than `Custom` or `0`, the system will automatically take care of the `height`, `width`, and `units` attributes. For example, if you specified that `paperkind` is `A4`, then the paper dimensions are 210 mm by 297 mm. In this case, if you provide values for the `height`, `width`, and `units` attributes, the values will be ignored.

If `paperkind` is `Custom` or `0`, your extension defines the paper size through positive `height` and `width` values. Omitted dimensions default to `0`, which is invalid for a custom size. You can also specify `units`; the default is `HI`.

`units`

Specifies the units of measurement for values in `height` and `width` attributes. Valid values include:

- `HI` for hundredths of an inch. This value is the default value.
- `TI` for thousandths of an inch.
- `IN` for inches.
- `CM` for centimeters.
- `MM` for millimeters.
- `PC` for picas.
- `PT` for points.

If you provide an unrecognized unit name, the following error is shown:

"The provided payload for printer 'My Printer' is not formatted correctly. Please update the payload and try again."

For a custom paper size, an undefined numeric unit value causes an error like the following:

"The specified paper size units '7' are not valid (paper source kind = 'Custom', printer = 'My Printer'). Please change the units and try again."

`height` and `width`

Specifies the dimensions of the paper. Set these attributes only when the `paperkind` is set to `Custom`.

Valid values include positive integers up to 2147483647. If the provided value exceeds the limit, an error like the following error occurs:

"The provided payload for printer 'My Printer' is not formatted correctly. Please update the payload and try again."

These JSON fields use 32-bit integers. Use realistic positive dimensions in the selected units. The platform converts dimensions to integer hundredths of an inch, so the raw integer maximum isn't a usable physical size in every unit. Very small values can also round to zero during conversion.

If the value is less than 1, an error like the following error occurs:

"The paper 'height' must be a positive number (paper kind = 'Custom', paper source kind = 'Custom', printer = 'My Printer'). Please update the 'height' parameter and try again."

`landscape`

Specifies the paper orientation for this tray. Set `landscape` to `true` for landscape orientation or `false` for portrait orientation. The default is `false`.

## Related information

[Working with and troubleshooting payloads](devenv-reports-troubleshoot-printing.md)  
[Developing printer extensions overview](devenv-reports-printing.md)  
[Creating a printer extension](devenv-reports-create-printer-extension.md)  
[Events in AL](devenv-events-in-al.md)  
[Publishing events](devenv-publishing-events.md)  
[Raising events](devenv-raising-events.md)  
[Subscribing to events](devenv-subscribing-to-events.md)  
