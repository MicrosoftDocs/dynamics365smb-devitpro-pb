---
title: "Troubleshooting Printing Payloads in Business Central"
description: Diagnose printer and report payload errors in Business Central. Inspect printer definitions, use server diagnostics, and display report filter views.
ms.date: 12/09/2026
ms.topic: troubleshooting-general
author: jswymer
ai-usage: ai-assisted
---
# Working with and troubleshooting payloads

Use this article to diagnose printer and report payload errors in [!INCLUDE[prod_short](includes/prod_short.md)]. You can inspect printer definitions with a test page, check server diagnostics, and display the filter views in a report payload.

## Troubleshooting printer payload errors

Business Central validates the printer setup dictionary after subscribers to the `SetupPrinters` business event in the `Reporting Triggers` codeunit return. The base application's `ReportManagement` codeunit handles this event and raises `OnAfterSetupPrinters`. An invalid printer payload causes a runtime error. The message shown in the client depends on how printer setup was requested.

- When printer setup is requested through **Printer Selections** or a report's request page, the web client can show the following general error:

    'The data provided by the extension for a printer's setup is invalid. Please contact the developer of the extension for further assistance.'

- To help diagnose the problem, use a test page based on the `Printer` virtual table. Reading this table invokes printer setup and can expose a more specific validation error.

Learn more about payload requirements and validation errors in [Printer payload](devenv-onaftersetupprinters-event.md#printpayload).

### Get more information from the Windows Event Log

For on-premises deployments, check the Windows Event Log on the computer running [!INCLUDE[server](includes/server.md)]. When deserializing a printer payload raises a JSON error, the server emits a warning with the tag `0000AVU`. The warning includes details from the JSON serializer that aren't included in the client error. Logging settings can affect whether the warning is recorded. Other printer validation failures don't necessarily emit this warning.

For example, a payload that omits the required `version` property can cause this client error:

'The provided payload for printer '{0}' is not formatted correctly. Please update the payload and try again.'

In Event Viewer, the warning can include:

```text
Message The provided payload for printer '{0}' isn't formatted correctly. Details: Required property 'version' not found in JSON.
```

### Create a printer selection page for testing

Reading records from the `Printer` virtual table invokes printer setup. During development, create a page that uses this table as its source to help verify printer payloads.

The following example lists available printers, including printers registered by extensions. On-premises deployments can also include printers installed on the server. The page is read-only because the virtual table doesn't support editing records.

```al
using System.Device;

page 50101 MyPrinterList
{
    Caption = 'Printer Payloads';
    PageType = List;
    ApplicationArea = All;
    UsageCategory = Lists;
    SourceTable = Printer;
    Editable = false;
    InsertAllowed = false;
    ModifyAllowed = false;
    DeleteAllowed = false;

    layout
    {
        area(Content)
        {
            repeater(GroupName)
            {
                field(ID; Rec.ID)
                {
                    ApplicationArea = All;
                    Caption = 'Printer ID';
                    ToolTip = 'Specifies the ID of the printer.';
                }

                field(Payload; Rec.Payload)
                {
                    ApplicationArea = All;
                    Caption = 'Payload';
                    ToolTip = 'Specifies the payload supplied for the printer.';
                }
            }
        }
    }
}
```

## Unpacking detailed views of the report payload

The following procedure displays the `name`, `tableid`, and `view` values from each entry in a report payload's `filterviews` array. Use it with a valid report payload that contains this array. The procedure expects the documented payload structure; it doesn't validate arbitrary JSON.

```al
procedure DisplayFilterView(ObjectPayload: JsonObject)
var
    ViewSize: Integer;
    i: Integer;
    DataItemViews: JsonToken;
    ViewToken: JsonToken;
    ViewTableId: JsonToken;
    ViewName: JsonToken;
    ViewValue: JsonToken;
begin
    ObjectPayload.Get('filterviews', DataItemViews);
    ViewSize := DataItemViews.AsArray().Count;

    for i := 0 to (ViewSize - 1) do begin
        DataItemViews.AsArray().Get(i, ViewToken);
        ViewToken.AsObject().Get('name', ViewName);
        ViewToken.AsObject().Get('tableid', ViewTableId);
        ViewToken.AsObject().Get('view', ViewValue);
        Message('Name = %1, tableid = %2, Value = %3', ViewName.AsValue().AsText(), ViewTableId.AsValue().AsText(), ViewValue.AsValue().AsText());
    end;
end;
```

## Related information

[Developing printer extensions](devenv-reports-printing.md)  
[Create a printer extension](devenv-reports-create-printer-extension.md)  
[OnAfterDocumentPrintReady](devenv-onafterdocumentprintready-event.md)  
[OnAfterSetupPrinters](devenv-onaftersetupprinters-event.md)  
