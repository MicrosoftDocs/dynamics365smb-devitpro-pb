---
title: Report Parameters Using Virtual Tables in AL
description: Inspect fields on report request pages and definitions of data items with AL virtual tables. Build an XML skeleton without opening the request page.
ms.date: 12/04/2026
ms.topic: concept-article
ms.assetid: ddb133b9-e940-4db8-bf3a-e5f906600188
caps.latest.revision: 24
author: SusanneWindfeldPedersen
ai-usage: ai-assisted
---

# Inspect report parameters using virtual tables

Use virtual tables to inspect the fields on a report's request page and the definitions of its data items without opening the request page. The example in this article builds an XML skeleton from this metadata. It doesn't retrieve evaluated option values, report-specific defaults, saved user settings, or filters selected at runtime.

To open the request page and collect the settings that a user selects, use `Report.RunRequestPage`. This method returns parameter XML without running the report dataset. The request page's initialization logic can still run. Learn more about this alternative in [Report.RunRequestPage method](methods-auto/report/report-runrequestpage-method.md).

The following virtual tables expose metadata about request pages and reports:

- `All Control Fields`, ID `2000000202`
- `Report Data Items`, ID `2000000203`

## All Control Fields virtual table

This table contains control metadata for regular pages and for report and XMLport request pages. Its primary key consists of `Object Type`, `Object ID`, and `Control ID`. The supported object types are `Report`, `XMLport`, and `Page`.

For a report, filter `Object Type` to `Report` and `Object ID` to the report's ID. The example uses each control's `Source Expression` as the name of an XML option field.

## Report Data Items virtual table

This table contains metadata about individual report data items, including `Indentation Level`, `Related Table ID`, and `Request Filter Fields`. The example uses `Name` and `Data Item Table View`. The table view comes from the report definition, not the current filters on a running report.

## Build an XML skeleton from report metadata

Add the following codeunit to an AL extension. Call `GetReportPageStructureAsXml` with the ID of an installed report. The code raises an error if it can't find the report's metadata. If no controls or data items match, their XML containers are empty.

The code preserves the report's caption and ID, the source expressions for options, the names of data items, and the declared table views. Supply and validate the intended option values and filters before using the XML to run a report. Empty option elements can resolve to the default values for their data types; they aren't a snapshot of the report's evaluated defaults or the user's choices.

```al
using System.Reflection;

codeunit 50103 ReportXmlParametersBuilder
{
    procedure GetReportPageStructureAsXml(ReportId: Integer): XmlDocument
    var
        ReportMetadata: Record "Report Metadata";
        XmlParameters: XmlElement;
        Result: XmlDocument;
        ReportNotFoundErr: Label 'Report %1 was not found.', Comment = '%1 = report ID';
    begin
        if not ReportMetadata.Get(ReportId) then
            Error(ReportNotFoundErr, ReportId);

        XmlParameters := XmlElement.Create('ReportParameters');
        XmlParameters.SetAttribute('name', ReportMetadata.Caption);
        XmlParameters.SetAttribute('id', Format(ReportId));

        XmlParameters.Add(CreateXmlOptions(ReportId));
        XmlParameters.Add(CreateXmlDataItems(ReportId));

        Result := XmlDocument.Create();
        Result.Add(XmlParameters);

        exit(Result);
    end;

    local procedure CreateXmlOptions(ReportId: Integer): XmlElement
    var
        AllControlFields: Record "All Control Fields";
        XmlOptions: XmlElement;
        XmlField: XmlElement;
    begin
        AllControlFields.SetRange("Object Type", AllControlFields."Object Type"::Report);
        AllControlFields.SetRange("Object ID", ReportId);
        XmlOptions := XmlElement.Create('Options');

        if AllControlFields.FindSet() then
            repeat
                XmlField := XmlElement.Create('Field');
                XmlField.SetAttribute('name', AllControlFields."Source Expression");

                XmlOptions.Add(XmlField);
            until AllControlFields.Next() = 0;

        exit(XmlOptions);
    end;

    local procedure CreateXmlDataItems(ReportId: Integer): XmlElement
    var
        ReportDataItems: Record "Report Data Items";
        XmlDataItems: XmlElement;
        XmlDataItem: XmlElement;
    begin
        ReportDataItems.SetRange("Report ID", ReportId);
        XmlDataItems := XmlElement.Create('DataItems');

        if ReportDataItems.FindSet() then
            repeat
                XmlDataItem := XmlElement.Create('DataItem');
                XmlDataItem.SetAttribute('name', ReportDataItems.Name);
                XmlDataItem.Add(XmlText.Create(ReportDataItems."Data Item Table View"));

                XmlDataItems.Add(XmlDataItem);
            until ReportDataItems.Next() = 0;

        exit(XmlDataItems);
    end;
}
```

## Related information

[Report.SaveAs method](methods-auto/report/report-saveas-method.md)  
[Debugging in AL](devenv-debugging.md)  
[Developing extensions](devenv-dev-overview.md)  
[Microsoft .NET interoperability from AL](devenv-get-started-call-dotnet-from-al.md)  
