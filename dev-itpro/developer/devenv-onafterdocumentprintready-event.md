---
title: "OnAfterDocumentPrintReady Event Reference"
description: Handle the OnAfterDocumentPrintReady event in Business Central to send a PDF report to a printer and work with the report payload.
ms.date: 12/07/2026
ms.topic: reference
author: jswymer
ai-usage: ai-assisted
---
# OnAfterDocumentPrintReady event

Use the `OnAfterDocumentPrintReady` event to handle a PDF report that is ready to print. This reference describes the event's parameters and the report payload supplied to your printer extension.

## How to use the event

Subscribe to `OnAfterDocumentPrintReady` to send a report to a target extension printer. Learn more about subscribing to printing events in [Developing printer extensions overview](devenv-reports-printing.md).

## Codeunit that publishes the event

Codeunit `44 ReportManagement`.

## When the event is raised

The report printing pipeline raises the event when a PDF document is ready for a named printer. Selecting **Print** on a report's request page is one way to enter this pipeline. **Preview** alone doesn't raise this event.

## Syntax of the event

```AL
[IntegrationEvent(false, false)]
local procedure OnAfterDocumentPrintReady(ObjectType: Option "Report","Page"; ObjectId: Integer; ObjectPayload: JsonObject; DocumentStream: InStream; var Success: Boolean)
```

## Parameters of the event

`ObjectType`

Type: [Option](methods-auto/option/option-data-type.md)

Specifies the object type. The parameter declares `Report` and `Page`, but this event currently supports only `Report`.

`ObjectId`

Type: [Integer](methods-auto/integer/integer-data-type.md)

The ID of the report object to be run.

`ObjectPayload`

Type: [JsonObject](methods-auto/jsonobject/jsonobject-data-type.md)

Contains the report payload. Learn more about its attributes in [Report payload](#reportpayload).

`DocumentStream`

Type: [InStream](methods-auto/instream/instream-data-type.md)

A stream that contains the PDF report to print.

`Success`

Type: [Boolean](methods-auto/boolean/boolean-data-type.md)

Specifies whether an extension successfully handled the print job. This parameter is passed by reference and is initially `false`. Set it to `true` only after your extension handles the job successfully. If it is already `true`, don't print the document again.

If `Success` remains `false`, the pipeline can use fallback handling. Depending on the environment and printer, this can include eligible on-premises Windows printing or returning the PDF to the client.

[!INCLUDE[report_payload_md](includes/report_payload.md)]

## Related information

[Working with and troubleshooting payloads](devenv-reports-troubleshoot-printing.md)  
[Developing printer extensions overview](devenv-reports-printing.md)  
[Creating a printer extension](devenv-reports-create-printer-extension.md)  
[Events in AL](devenv-events-in-al.md)  
[Publishing events](devenv-publishing-events.md)  
[Raising events](devenv-raising-events.md)  
[Subscribing to events](devenv-subscribing-to-events.md)  
