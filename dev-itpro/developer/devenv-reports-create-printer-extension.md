---
title: "Create a Printer Extension in Business Central"
description: Create a Business Central printer extension that registers paper trays and sends PDF reports to an email printer by using supported email codeunits.
ms.date: 04/01/2021
ms.topic: how-to
author: jswymer
ai-usage: ai-assisted
---
# Creating a printer extension

Use the [OnAfterSetupPrinters](devenv-onaftersetupprinters-event.md) and [OnAfterDocumentPrintReady](devenv-onafterdocumentprintready-event.md) events to register a printer and send reports to it. This example creates a printer extension that sends PDF reports to an email printer.

## How the example works

The example registers a single email printer. Users can assign the printer to reports on the **Printer Selections** page. In this article, you:

- Create two codeunits: one subscribes to `OnAfterSetupPrinters`, and the other subscribes to `OnAfterDocumentPrintReady`.
- Use the `Email Message` and `Email` codeunits to attach the generated report and send it through a configured email account.

<!--
> [!TIP]
> For a detailed email printer extension implementation, refer to the source code for the **Send To Email Printer** extension that included with Business Central.
-->
## Set up printers using the OnAfterSetupPrinters event

Use `OnAfterSetupPrinters` to register a printer that users can select on the **Printer Selections** page.

### Register the example printer

1. Create an AL project for the printer extension.

    Learn more about creating a project in [Get started with AL](devenv-get-started.md).

2. Create a codeunit to subscribe to `OnAfterSetupPrinters`.

3. Create a method that subscribes to `OnAfterSetupPrinters`.

    At this point, your code looks like this:

    ```al
    codeunit 50100 SetupPrinter
    {
        [EventSubscriber(ObjectType::Codeunit, Codeunit::"ReportManagement", 'OnAfterSetupPrinters', '', true, true)]
        procedure OnSetupPrinters(var Printers: Dictionary of [Text[250], JsonObject])
        begin
        end;
    }

    ```

    Learn more about event subscribers in [Subscribing to events](devenv-subscribing-to-events.md).
4. Replace the codeunit scaffold with the following implementation to create the printer payload.

    The example registers **My Printer** with an `Upper` tray for A4 paper and a `Custom` tray for a custom paper size. You can construct a `JsonObject` by adding properties with `Add`, as shown in the following code. Alternatively, you can read JSON text with `ReadFrom`, as shown in [Using the ReadFrom method to create the payload](#readfrom).

    ```al
    codeunit 50100 SetupPrinter
    {
        [EventSubscriber(ObjectType::Codeunit, Codeunit::"ReportManagement", 'OnAfterSetupPrinters', '', true, true)]
        procedure OnSetupPrinters(var Printers: Dictionary of [Text[250], JsonObject])
        var
            Payload: JsonObject;
            PaperTrays: JsonArray;
            PaperTrayA4: JsonObject;
            PaperTrayCustom: JsonObject;
        begin
            // Step 1: Create the paper trays
            PaperTrayA4.Add('papersourcekind', 'Upper');
            PaperTrayA4.Add('paperkind', 'A4');
    
            PaperTrayCustom.Add('papersourcekind', 'Custom');
            PaperTrayCustom.Add('paperkind', 'Custom');
            PaperTrayCustom.Add('width', 236);
            PaperTrayCustom.Add('height', 322);
            PaperTrayCustom.Add('units', 'mm');
    
            // Step 2: Add the paper trays to the list of paper trays
            PaperTrays.Add(PaperTrayA4);
            PaperTrays.Add(PaperTrayCustom);
    
            // Step 3: Add the required parameters for the payload
            Payload.Add('version', 1);
            Payload.Add('papertrays', PaperTrays);
    
            // Step 4: Add the printer to the dictionary
            Printers.Add('My Printer', Payload);
        end;
    }

    ```
5. Compile the project, and then publish and install the extension on the tenant to test the payload.

    Open the **Printer Selections** page. **My Printer** is an option in the **Printer Name** field. If the payload is invalid, opening the lookup can cause an error. Learn more about diagnosing these errors in [Working with and troubleshooting payloads](devenv-reports-troubleshoot-printing.md).


### About the printer payload

The event subscriber receives a dictionary of printers. Each key is a printer name, and its value is a JSON object called the *printer payload*. The following valid payload describes the two trays used in this example:

```json
{
    "version": 1,
    "description": "",
    "duplex": false,
    "color": false,
    "defaultcopies": 1,
    "papertrays":
    [
        {
            "papersourcekind": "Upper",
            "paperkind": "A4"
        },
        {
            "papersourcekind": "Custom",
            "paperkind": "Custom",
            "units": "mm",
            "height": 322,
            "width": 236,
            "landscape": false
        }
    ]
}
```

The `version` and `papertrays` attributes are required. The `papertrays` array must contain at least one tray, and each tray requires `papersourcekind` and `paperkind`. Use names or numeric values for these two attributes. For example, `"Upper"` is equivalent to `1`, and `"A4"` is equivalent to `9`.

The optional attributes default to an empty `description`, `false` for `duplex` and `color`, and `1` for `defaultcopies`. For each tray, `units` defaults to `HI`, `height` and `width` to `0`, and `landscape` to `false`. A custom paper size requires positive dimensions, so don't omit `height` and `width` when `paperkind` is `Custom`. Learn more about the attributes in [Printer payload](devenv-onaftersetupprinters-event.md#printpayload).

### <a name="readfrom"></a>Using the ReadFrom method to create the payload

As an alternative to `SetupPrinter`, use the following codeunit to create the same payload with `ReadFrom`. Include only one of these setup codeunits in your extension. Both implementations register **My Printer**, so using both causes a duplicate registration.

```al
codeunit 50101 SetupPrinter2
{
    [EventSubscriber(ObjectType::Codeunit, Codeunit::"ReportManagement", 'OnAfterSetupPrinters', '', true, true)]
    procedure SetupPrinters(var Printers: Dictionary of [Text[250], JsonObject])
    var
        Payload: JsonObject;
    begin
        // Step 1: Read the payload from the text
        Payload.ReadFrom('{"version":1,"papertrays":[{"papersourcekind":"Upper","paperkind":"A4"},{"papersourcekind":"Custom","paperkind":"Custom","width":236,"height":322,"units":"mm"}]}');
 
        // Step 2: Add the printer to the dictionary
        Printers.Add('My Printer', Payload);
    end;
}
```

### Select the paper tray

A printer can have several paper trays. If a report doesn't specify which paper tray to use or the specified paper tray isn't present in the printer's setup, a default paper tray is used. The default paper tray is the first one defined in the `papertrays` list.

You can change the default paper tray for an existing report by subscribing to `OnAfterGetPaperTrayForReport` and setting its `DefaultPage` parameter. The event also provides `FirstPage` and `LastPage` parameters.

```al
[EventSubscriber(ObjectType::Codeunit, Codeunit::"ReportManagement", 'OnAfterGetPaperTrayForReport', '', true, true)]
procedure GetPaperTrayForReport(ReportID: Integer; var FirstPage: Integer; var DefaultPage: Integer; var LastPage: Integer)
```

If you're creating a new report, you can set the default paper tray with the `PaperSourceDefaultPage` property.

```al
report 50103 MyReport
{
    PaperSourceDefaultPage = Upper;
            ...
}
```
<!--
### Printer Selection page

The following example creates a page that lists printer setups. The page uses the virtual table **Printers** as its source.

```
page 50103 AllPrinters
{
    PageType = List;
    SourceTable = Printer;

    layout
    {
        area(content)
        {
            repeater(Control)
            {
                field(Name; Name)
                {
                }
            }
        }
    }
}
```
-->

<!--
### Troubleshooting and testing printer payloads

If a printer setup is not formatted correctly, a runtime error is shown in the client when the OnAfterSetupPrinters event is raised. The details in the error message will depend on what user action raised the OnAfterSetupPrinters event.

- Opening a page that uses the virtual table **Printer** as its source.

    In this case, you will get an error message that specifically identifies the cause.

- Accessing the **Printer Name** field for selecting a printer for a report on the page **64 Printer Selections** in the base application.
- Selecting **Print** from the request page of a report that is set up to use a specific printer from the **Printer Selections** page.

    For these last two scenarios, the following general error message is shown in the client:
    
    "The data provided by the extension for a printer's setup is invalid. Please contact the developer of the extension for further assistance."

For errors that are related to serializing the payload JsonObject (for example, a required attribute is not provided or a given value exceeds the limits), an error about an incorrectly formatted payload is shown:

"The provided payload for printer 'My Printer' is not formatted correctly. Please update the payload and try again."

More details about the actual error are logged in the telemetry and the event log. So, for example, by using Event Viewer, you can see more information about the cause of the error. For example:

```
Message The provided payload for printer 'My Printer' is not formatted correctly. Details: Required property 'version' not found in JSON.
```

The provided payload for printer 'My Printer' is not formatted correctly.

#### Creating a printer selection page for testing

The payloads are verified when the OnAfterSetupPrinters event gets raised from a page that accesses the **Printers** system table. <!--providing detailed messages about errors with the payloads. Therefore, during development, it can be useful to create a page the uses the **Printers** table as its source.

For example, the following creates a page that lists printer setups.

```
page 50101 MyPrinterList
{
    PageType = List;
    ApplicationArea = All;
    UsageCategory = Lists;
    SourceTable = Printer;

    layout
    {
        area(Content)
        {
            repeater(GroupName)
            {
                field(ID; ID)
                {
                    ApplicationArea = All;

                }

                field(Payload; Payload)
                {
                    ApplicationArea = All;

                }
            }
        }
    }
}
```
-->
## Handle printing with the OnAfterDocumentPrintReady event

Subscribe to `OnAfterDocumentPrintReady` to handle a generated PDF report that's ready to send to the selected printer. Your subscriber determines how and where to send the document.

Exit if `Success` is already `true` or the selected printer isn't yours. Set `Success` to `true` only after your extension successfully handles the print request.

### Send the report to an email printer

1. Create a codeunit to subscribe to `OnAfterDocumentPrintReady`.
2. Create a method that subscribes to `OnAfterDocumentPrintReady`.

    At this point, your code looks like this:

    ```al
    codeunit 50102 HandlePrintAction
    {
        [EventSubscriber(ObjectType::Codeunit, Codeunit::ReportManagement, 'OnAfterDocumentPrintReady', '', true, true)]
        procedure OnDocumentPrintReady(ObjectType: Option "Report","Page"; ObjectId: Integer; ObjectPayload: JsonObject; DocumentStream: InStream; var Success: Boolean)
        begin
        end;
    }
    ```

    Learn more about event subscribers in [Subscribing to events](devenv-subscribing-to-events.md).
3. Replace the `HandlePrintAction` scaffold with the completed codeunit in the following example. Don't keep both codeunits with ID `50102`.

    The code sends a report by email when the selected printer is **My Printer**. Replace `myprinter@contoso.com` with your printer's email address before testing. The example uses the default email scenario.

    ```al
    codeunit 50102 SendReportByEmail
    {
        [EventSubscriber(ObjectType::Codeunit, Codeunit::ReportManagement, 'OnAfterDocumentPrintReady', '', true, true)]
        procedure OnDocumentPrintReady(ObjectType: Option "Report","Page"; ObjectId: Integer; ObjectPayload: JsonObject; DocumentStream: InStream; var Success: Boolean)
        var
            Email: Codeunit Email;
            EmailMessage: Codeunit "Email Message";
            PrinterNameToken: JsonToken;
            ObjectNameToken: JsonToken;
            AttachmentName: Text[250];
        begin
            if Success then
                exit;

            if ObjectType <> ObjectType::Report then
                exit;

            if not ObjectPayload.Get('printername', PrinterNameToken) then
                exit;
            if PrinterNameToken.AsValue().AsText() <> 'My Printer' then
                exit;

            ObjectPayload.Get('objectname', ObjectNameToken);
            AttachmentName :=
                CopyStr(ObjectNameToken.AsValue().AsText(), 1, MaxStrLen(AttachmentName) - 4) + '.pdf';

            EmailMessage.Create(
                'myprinter@contoso.com', 'Report for printing',
                'Please print the attached report.', false);
            EmailMessage.AddAttachment(AttachmentName, 'application/pdf', DocumentStream);
            Success := Email.Send(EmailMessage, Enum::"Email Scenario"::Default);
        end;
    }
    ```

4. Compile the extension, then publish and install it on a tenant to test.

    Configure an email account and the default account used by the default email scenario. Learn more about configuring the account in [Set up email](/dynamics365/business-central/admin-how-setup-email).

    On the **Printer Selections** page, set a report to use **My Printer**, then run and print the report.

The sample sets `Success` to the result of `Email.Send`. A successful send means the email was sent, not that the physical printer completed the job.

### About the report payload

The platform combines report metadata with information about the selected printer and passes the resulting *report payload* to the subscriber. The generated report document is supplied separately as `DocumentStream`. Your subscriber uses these inputs to send the document to the printer. In this example, the document is an email attachment.

The following example shows some of the properties in the report payload:
```json
{
    "filterviews":
    [
        {"name":"Header","tableid":112,"view":"VERSION(1) SORTING(Field3) WHERE(Field3=1(103027))"},
        {"name":"Line","tableid":113,"view":"VERSION(1) SORTING(Field3,Field4) WHERE(Field4=1(0..10000))"},
        {"name":"ShipmentLine","tableid":7190,"view":"VERSION(1) SORTING(Field1,Field2,Field3) WHERE(Field2=1(10000))"}
    ],
    "version":1,
    "objectname":"Standard Sales - Invoice",
    "objectid":1306,
    "documenttype":"application/pdf",
    "invokedby":"aaaaaaaa-0000-1111-2222-bbbbbbbbbbbb",
    "invokeddatetime":"2020-01-17T15:33:52.48+01:00",
    "companyname":"CRONUS International Ltd.",
    "printername":"My Printer",
    "duplex":false,
    "color":false,
    "defaultcopies":1,
    "papertray":
    {
        "papersourcekind":257,
        "paperkind":0,
        "landscape":false,
        "units":0,
        "height":1268,
        "width":929
    }
}
```

Treat the report payload as input describing the report and selected printer. Changing the JSON doesn't reconfigure the generated document or the platform's print settings. Your subscriber decides how to submit the document and reports the result through `Success`. Learn more about the properties in [Report payload](devenv-onafterdocumentprintready-event.md#reportpayload).

## Related information  

[Working with and troubleshooting payloads](devenv-reports-troubleshoot-printing.md)  
[Developing printer extensions overview](devenv-reports-printing.md)  
[Events in AL](devenv-events-in-al.md)  
[Publishing events](devenv-publishing-events.md)  
[Raising events](devenv-raising-events.md)  
[Subscribing to events](devenv-subscribing-to-events.md)  
