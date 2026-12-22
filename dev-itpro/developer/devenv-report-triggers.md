---
title: "Report Triggers and Runtime Operations in AL"
description: "Understand Business Central report triggers, request page preview modes, child instances, and layout operations so your AL reports run as expected."
ms.author: jswymer
ms.date: 05/17/2021
ms.topic: reference
ms.search.keywords: reports, triggers, trigger flow, sequence
ms.reviewer: jswymer
ai-usage: ai-assisted
---

# Report triggers and runtime operations

Report triggers and runtime operations determine how an AL report collects data and produces output. The sequence depends on:

- Whether the report has a request page
- Which action the user selects, such as preview, print, or schedule
- What preview mode the report uses

Some triggers are invoked in the report, while others are invoked on the request page. Understanding the sequence of the triggers and operations will help you design reports that work as expected.

## Overall report trigger and operations

The following diagrams illustrate the overall flow when a report runs. They simplify conditional application callbacks and output handling. Learn more about request pages in [Request page and preview triggers and operations](#requestpage).

### [Current](#tab/current)

The following illustration includes `OnPreRendering`, available from runtime 15.0 in Business Central version 26. The notes and sequence table below correct its labeling and branch simplifications.

:::image type="content" source="media/report-triggers-complete-flow-v26.svg" alt-text="Report lifecycle diagram with request page branches, data item processing, rendering, and output." lightbox="media/report-triggers-complete-flow-v26.svg":::

> [!IMPORTANT]
> The diagram has two consecutive boxes labeled `OnInitReport`. The second represents the request page's `OnInit` trigger, not a second invocation of `OnInitReport` in the same instance. Paper-tray setup applies to eligible print and preview runs, including runs without a visible request page. Custom layout retrieval is conditional, not an unconditional `GetCustomRdlc` call.

`OnPreRendering` is available from runtime 15.0, which corresponds to Business Central version 26. It runs once after all data items finish and before output rendering. The diagram's data item loop must finish before this stage.

### [Legacy](#tab/legacy)

The following illustration was published for Business Central version 19 and earlier. The historical notes below identify the behavior verified in the version 19.0 release baseline.

:::image type="content" source="media/report-triggers-complete-flow.png" alt-text="Historical report lifecycle diagram with request pages, data item triggers, and printing branches." lightbox="media/report-triggers-complete-flow.png":::

In the version 19.0 baseline, `OnPreReport` precedes `GetPaperTrayForReport`. `ReportGetCustomRdlc` is conditional on a custom RDLC layout and can run when the result processor starts. The output section isn't a universal Word-rendering sequence: the legacy Word merge can follow `OnPostReport`.

---

### Historical sequence differences

The following comparison uses the 19.0, 20.0, and 25.1 release-to-manufacturing baselines and the current implementation. It doesn't assert that every intermediate or serviced release has an identical sequence. Versions 20 through 25 aren't represented by the version 19.0 diagram.

|Source-checked baseline|Successful execution after request page handling|Layout distinction|
|-----------------------|-----------------------------------------------|------------------|
|Business Central 19.0|`OnPreReport` > applicable paper-tray setup > start result processor > data items > finish result processor > `OnPostReport`|Custom RDLC lookup can occur when the processor starts. For the legacy Word path, the processor collects XML and final Word merging can follow `OnPostReport`.|
|Business Central 20.0|Applicable print or preview paper-tray setup > `OnPreReport` > data items > rendering and output > `OnPostReport`|Platform Word rendering depends on the Word-rendering feature and application merge strategy. Both platform rendering and the fallback to application rendering run when the result processor completes.|
|Business Central 25.1|Applicable paper-tray setup for a non-processing-only run > `OnPreReport` > data items > rendering and output > `OnPostReport`|Word intermediate-document callbacks are present. Application rendering can still be selected.|
|Current implementation, with runtime 15.0 rendering trigger|Applicable paper-tray setup > `OnPreReport` > data items > `OnPreRendering` > rendering and output > `OnPostReport`|`OnPreRendering` runs before output completion. Layout-specific callbacks and applicable PDF postprocessing follow the current output routes.|

When the report object is initialized, the [OnInitReport trigger](triggers-auto/report/devenv-oninitreport-report-trigger.md) runs. Unless initialization ends report processing, an enabled visual request page opens and its page triggers run. You can select report options or cancel the run.

When execution continues, applicable layout and printer setup occurs before the [OnPreReport trigger](triggers-auto/report/devenv-onprereport-report-trigger.md). No records have been iterated for the dataset at this point. Unless `OnPreReport` ends processing, the first data item is processed.

> [!TIP]
> Learn more about print triggers and operations in [Developing printer extensions in Business Central](devenv-reports-printing.md#overview).

### How data items are processed

Data items are processed one after another. In the current successful flow, `OnPreRendering` runs after all data items finish, followed by output rendering and the [OnPostReport trigger](triggers-auto/report/devenv-onpostreport-report-trigger.md). Use `OnPostReport` for postprocessing, such as removing temporary files. It doesn't run on every error or early termination path.

The following sequence describes the base report's data item triggers. Report extensions can add callbacks around them.

The process for each data item is as follows:

1. Before the first record is retrieved, the [OnPreDataItem trigger](triggers-auto/reportdataitem/devenv-onpredataitem-reportdataitem-trigger.md) runs.
2. Data item records are processed one at a time.

   Processing a record involves running its triggers and outputting data. After a record is retrieved, the [OnAfterGetRecord trigger](triggers-auto/reportdataitem/devenv-onaftergetrecord-reportdataitem-trigger.md) runs.

   If there's an indented data item, its records are also processed. After its last record, processing returns to the next record of the parent data item.

3. After the last record is processed, the [OnPostDataItem trigger](triggers-auto/reportdataitem/devenv-onpostdataitem-reportdataitem-trigger.md) runs.

## <a name=requestpage></a> Request page and preview triggers and operations

The following diagram illustrates the main request page and preview sequence. Current-record refresh calls depend on user interactions; the diagram isn't an exhaustive callback log.

:::image type="content" source="media/report-trigger-main-flow.png" alt-text="Request page flow showing preview, closing actions, option collection, and report execution." lightbox="media/report-trigger-main-flow.png":::

Read the diagram's multiple-preview decision as **Preview** selected in multiple-preview mode. Other actions follow their own closing or scheduling path. The final action can also be **Preview & Close**. Collecting options doesn't always store them in the database: persistence depends on saved-settings options. A multiple-preview child receives the settings collected for that preview without persisting them as saved settings.

### <a name="modes"></a>Request page preview modes

For reports that support preview, request pages use either *preview & close* or *multiple-preview* mode. The mode affects which report instance runs and whether the request page stays open.

|Preview mode|Description|
|------------|----------|
|preview & close| The preview & close mode is the only mode supported in Business Central 2020 release wave 1 (version 16) and earlier. This mode invokes the preview action within the current report instance, referred to as the *primary instance*. In this mode, the request page closes when the user previews the report. The user will then have to run the report again if the preview doesn't show the expected result.<br><br>In the client, a request page that uses this mode will include the **Preview & Close** button. |
|multiple-preview|Introduced in Business Central 2020 release wave 2, version 17.0, this mode lets users preview a report multiple times without closing the request page. Selecting preview captures serialized request page option values and filters. A new report instance, the *child instance*, generates the preview from those settings. The original request page remains available after the preview window closes.<br><br>The request page includes the **Preview** button.|

Learn more about designing for this mode in [Multiple-preview mode](#multiplepreview).

#### How the mode is set

A report supports multiple-preview when [SaveValues](properties/devenv-savevalues-property.md) on its request page and [AllowScheduling](properties/devenv-allowscheduling-property.md) on the report are both `true`. `SaveValues` defaults to `false`, and `AllowScheduling` defaults to `true`.

`AllowScheduling` is available from runtime 6.2, which corresponds to Business Central version 17.2. The following table describes normal behavior in versions that support this property, unless a compatibility override forces the request page to close.

|SaveValues|AllowScheduling = true|AllowScheduling = false|
|----------|---------------------|----------------------|
|SaveValues = true|Multiple-preview|Preview & close|
|SaveValues = false|Preview & close|Preview & close|

### <a name="headless"></a>Visible and headless request page flows

Reports can use a *visual request page* or run without showing a request page. The latter is a *headless* flow. The trigger sequence depends on whether request page XML is supplied.

The visual request page flow is used on the request page instance that appears for the user in the client. In this case, the triggers are executed on the primary instance.

A report can run without showing a request page in these cases:

- In the child instance, when a report uses the multiple-preview mode
- When a report is scheduled to run in the background
- When a report is invoked with the request page XML data in the parameter list
- When a report doesn't have an enabled request page

These cases don't all run the same request page triggers. With nonempty request page XML, the platform applies the settings and calls `OnOpenPage` and `OnClosePage` without showing the page. Disabling the request page without supplying XML doesn't, by itself, cause those two triggers to run.

The following diagram contrasts the visual and headless flows. Its headless column represents the XML-driven lifecycle, not every report run without a visible page.

:::image type="content" source="media/report-preview-triggers-full-flow.png" alt-text="Visual and headless request page lifecycles, with page initialization, opening, and closing triggers." lightbox="media/report-preview-triggers-full-flow.png":::

The visual flow includes [OnAfterGetCurrRecord](triggers-auto/requestpageextension/devenv-onaftergetcurrrecord-requestpageextension-trigger.md) and [OnQueryClosePage](triggers-auto/requestpageextension/devenv-onqueryclosepage-requestpageextension-trigger.md). The XML-driven headless path doesn't request that visible-page current-record cycle or query-close operation.

The child receives serialized request page option values and data item filters, not a copy of the report instance or all its global variables. Eligible writable request page source expressions are serialized. Don't rely on a control's `Visible` setting to determine whether its value is transferred. Applying XML doesn't replay the user's lookup or field `OnValidate` interactions. Lifecycle triggers that do run are separate from those interactions.

> [!NOTE]
> `GetPrinterName` is an event on the `Reporting Triggers` codeunit, not a report or request page trigger. The platform invokes it when it needs the application's printer selection. The base application's `ReportManagement` subscriber raises `OnAfterGetPrinterName`. Printer information can already be supplied, so this isn't a mandatory step for every headless instance.

### <a name="child"></a>Detailed child instance triggers and operations in multiple-preview mode

In multiple-preview mode, the primary request page passes serialized settings to a new child instance. The child uses the headless request page flow to process those settings, collect data, and build the preview. It reruns report initialization and dataset triggers, along with the applicable request page lifecycle triggers.

The following simplified, source-derived sequence starts when the report opens. The user selects **Preview** once, closes the preview, and then selects **Print** on the original request page. Printing from the PDF preview viewer isn't the same scenario. The sequence assumes one record in each of two nested data items and successful execution on the current runtime.

- Lines prefixed with `ROOT` indicate triggers that are run in the primary instance.
- `--PAGE` identifies a request page trigger. `--APP` identifies a `ReportManagement` integration event. Other named lifecycle triggers belong to the report or its data items.
- Lines prefixed with `CHILD` indicate triggers that are run in the child instance.
- For simplicity, only one record in each nested data item is shown.
- Application events depend on the execution path. Additional report extension callbacks, subscribers, and interaction-dependent page refreshes can occur. This isn't an exhaustive event log.

```
ROOT OnAfterSubstituteReport        --APP; when substitution entry path is used
ROOT OnInitReport
ROOT OnInit                        --PAGE
ROOT OnAfterHasCustomLayout         --APP; if application layout selection is queried
ROOT OnAfterGetPrinterName          --APP; if printer resolution is needed
ROOT OnOpenPage                    --PAGE
ROOT OnAfterGetCurrRecord          --PAGE
    [User selects Preview; serialize options, filters, and printer/layout settings]
    CHILD OnInitReport
    CHILD OnInit                   --PAGE
    CHILD OnAfterHasCustomLayout    --APP; only if child layout selection uses this fallback
    CHILD OnOpenPage               --PAGE; after applying nonempty XML
    CHILD OnClosePage              --PAGE
    CHILD OnAfterGetPaperTrayForReport --APP; applicable preview setup
    CHILD OnPreReport
    CHILD MasterRecord - OnPreDataItem
        CHILD MasterRecord - OnAfterGetRecord 1
            CHILD MasterRecordLines - OnPreDataItem
                CHILD MasterRecordLines - OnAfterGetRecord 101
            CHILD MasterRecordLines - OnPostDataItem
    CHILD MasterRecord - OnPostDataItem
    CHILD OnPreRendering
    [Render selected layout and process preview output]
    [Applicable APP document-ready/download callbacks]
    CHILD OnPostReport
    [User closes preview, then selects Print on the original request page]
ROOT OnQueryClosePage              --PAGE
ROOT OnClosePage                   --PAGE
ROOT OnAfterGetPaperTrayForReport   --APP; applicable print setup
ROOT OnPreReport
ROOT MasterRecord - OnPreDataItem
    ROOT MasterRecord - OnAfterGetRecord 1
        ROOT MasterRecordLines - OnPreDataItem
            ROOT MasterRecordLines - OnAfterGetRecord 101
        ROOT MasterRecordLines - OnPostDataItem
ROOT MasterRecord - OnPostDataItem
ROOT OnPreRendering
[Render selected layout; print or use applicable download/browser fallback]
[Applicable APP document-ready/print/download callbacks]
ROOT OnPostReport
```

The historical trace used `OnMergeDocumentReport` for an application rendering path. That name and its ordering depend on the application version that produced the trace. In the current platform, ordinary RDLC and Word rendering and custom application rendering use different paths. Custom application rendering can invoke `CustomDocumentMergerEx` and the `ReportManagement.OnCustomDocumentMergerEx` event during rendering, before `OnPostReport`.

## <a name="layout"></a>Report layout flow

### [RDLC layouts](#tab/rdlc)

The following illustration shows the principal RDLC output routes in the version 20.0 baseline. It was published for version 20 and later, but some conditions have changed. The current output table after the tabs supersedes the noted branches.

:::image type="content" source="media/rdlc-layout-flow.png" alt-text="RDLC layout routes for printing, preview, export formats, document services, and client download." lightbox="media/rdlc-layout-flow.png":::

The operation labels `SaveAsRender` and `SaveAsXmlTree` in the diagram describe rendering and XML dataset generation. They aren't AL methods to call. Direct server-side hardware printing is an eligible on-premises Windows route, not an online printing capability.

In the current flow, document-service upload applies to request page downloads of Word or Excel when the service is enabled. XML, PDF, and caller-owned `SaveAs` streams don't take that upload branch. A successful application download handler suppresses the client download; transfer to a supported client is the fallback.

In the version 20.0 baseline, eligible Word and Excel output could enter document-service handling in the shared save/download branch. XML and PDF still didn't use that upload path. The current download-only condition must not be applied to that historical baseline. The unlabeled diamond in the illustration doesn't identify an additional trigger.

### [Word layouts](#tab/word)

The following illustration shows the platform Word-rendering path present in the version 20.0 baseline. In that baseline, the path depended on the Word-rendering feature and application merge strategy. Although published for version 20 and later, the illustration doesn't show all current callbacks.

:::image type="content" source="media/word-layout-flow.png" alt-text="Word layout routes from an XML dataset through Word, PDF, or HTML output and printing or download." lightbox="media/word-layout-flow.png":::

> [!IMPORTANT]
> The **Handled** decision below **Partner extension** has reversed labels. If the extension handles printing, processing stops. If it doesn't, output can proceed to download handling and client fallback.

Current Word rendering also has intermediate-document callbacks for the XML dataset and Word output. These callbacks are already present in the version 25.1 baseline; they aren't a version 26 introduction. Word output can be converted to PDF or HTML before the final document-ready callback. Applicable PDF postprocessing follows document-ready handling. Request page downloads of Word can use document services; PDF, HTML, and XML don't use that upload path. Application download handling can suppress client transfer.

---

### Current layout output routes

Use the following routes rather than the identified incorrect labels or arrows in the illustrations. Document-ready, print, and download events are application boundaries on the `Reporting Triggers` codeunit. Corresponding `ReportManagement` integration events include `OnAfterDocumentReady`, `OnAfterDocumentPrintReady`, and `OnAfterDocumentDownload`. They aren't report-object triggers.

|Layout and action|Current route and destination|
|-----------------|-----------------------------|
|RDLC preview|Render PDF > document-ready handling > applicable preview PDF postprocessing > application download handling > supported client if not handled.|
|RDLC direct Windows print|For eligible on-premises runs, a separate result processor handles Windows printing rather than extension or browser printing.|
|RDLC extension or browser print|Render PDF > document-ready handling > applicable PDF postprocessing > print handler. If handled, there is no download. Otherwise, application download handling and client fallback can follow.|
|RDLC Word, Excel, or PDF output|Render the chosen format > document-ready handling > applicable PDF processing > download or caller-owned save destination. Current document-service handling is only for eligible Word or Excel downloads when enabled.|
|XML output with any layout|Generate the XML dataset without rendering the Word or RDLC layout > document-ready handling > download or caller-owned save destination. XML doesn't use document-service upload.|
|Word preview|XML dataset > intermediate-document handling > generate Word > intermediate-document handling > convert to PDF > document-ready handling > applicable preview PDF postprocessing > application download handling and client fallback.|
|Word print|Prepare XML, Word, and PDF as for preview > document-ready handling and applicable PDF processing > print handler. Handled output stops; unhandled output can proceed to application download handling and client fallback.|
|Word, HTML, or PDF output from a Word layout|Generate and optionally convert > document-ready handling and applicable PDF processing > destination chosen by intent. Eligible Word downloads can use document services; XML, HTML, and PDF don't use that upload path.|

For both layouts, a generated output stream isn't necessarily the caller's final saved file or stream. Applicable document-ready callbacks run before the output is written to that destination. Print handling can consume the output, in which case there is no client download.

## Key design guidelines and considerations

### <a name="multiplepreview"></a>Multiple-preview mode

- Avoid the following implementations:

  - Rely on global state set only by interactions on the primary request page
  - Use the `OnQueryClosePage` trigger to prepare global state needed by a preview child
  - Depend on instance methods to be called to set state variables before report invocation
  - Use request pages with `SaveValues` set to `false` when multiple-preview is required

  If you have reports that use any of these implementations, refactor them to ensure report content renders as expected.

  > [!NOTE]
  > For a legacy report, a single-instance codeunit can share explicitly managed state between the primary report and its preview child in the same session and company. Set the state before preview, read it in the child, and reset it when it's no longer needed. This doesn't persist state for scheduled runs in another session.

  Learn more about the flow in [Request page and preview triggers and operations](#requestpage).

- Child instances receive serialized request page options and filters, not all report instance state.

  Don't rely on `Visible` to determine which values transfer. Initialize values held only in report globals that aren't represented in the parameters, or transfer them explicitly. Applying XML doesn't replay lookup or field `OnValidate` interactions. Learn more about lifecycle triggers in [Visible and headless request page flows](#headless).

- `OnInitReport` trigger calls

  `OnInitReport` runs once for the primary instance and once for each preview child instance. By the first preview, it can have run twice across those two instances. Learn more about these calls in [Detailed child instance triggers and operations in multiple-preview mode](#child).

- The design of some reports may make it impossible or undesirable to run in the multiple-preview mode.

  In these cases, use preview & close mode. For versions that support the property, set `AllowScheduling` to `false` in the report declaration. You can also set `SaveValues` on the request page to `false`, but we don't recommend this option if users need to save settings for later use.

  Learn more about these settings in [Request page preview modes](#modes).

### Procedure name resolution in data items

- Defining methods that have the same name in the report and table

  In a data item's source expressions and triggers, an unqualified name is resolved in the immediate data item's table scope before the report scope. A table procedure can hide a report procedure with the same name in that context. This doesn't apply to every report-level trigger merely because the report references that table. Use distinct procedure names to avoid ambiguity.

## Related information

[Report triggers](triggers-auto/report/devenv-oninitreport-report-trigger.md)  
[Report data item triggers](triggers-auto/reportdataitem/devenv-onpredataitem-reportdataitem-trigger.md)  
[Report object](devenv-report-object.md)  
[Triggers](triggers-auto/devenv-triggers.md)  