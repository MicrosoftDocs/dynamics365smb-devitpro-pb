---
title: "Page Background Tasks in Business Central"
description: Create page background tasks in Business Central to run read-only calculations, handle results and errors, and keep pages responsive.
author: jswymer
ms.author: jswymer
ms.date: 12/31/2026
ms.topic: how-to
ms.reviewer: jswymer
ai-usage: ai-assisted
---

# Page background tasks

[!INCLUDE[2019_releasewave2](../includes/2019_releasewave2.md)]

To improve the performance of a page, you can develop the page to run read-only computations and long processes asynchronously in background tasks. Background tasks make a page quicker to open and more responsive, faster for users to enter information. Users aren't blocked from working while waiting for the computations to finish. Typical places where you might use background tasks are on cues and pages in FactBoxes.

[!INCLUDE[async_note](includes/include-async-note.md)]

## About background tasks

The existing client session in which the user opens a page is the *parent session*. Work that runs synchronously on the page can block the user until it finishes. A background task can move suitable read-only work to a child session instead.

A page background task runs a codeunit in a read-only *child session* associated with the calling page. The user can continue to work while the task runs. When the task finishes, the child session ends. The client receives a completion notification and requests that the parent session handle the results on the [!INCLUDE[server](includes/server.md)] instance. AL callbacks don't run in the browser.

<!--multithreading/asynchronous -->

### Background task flow

A background task is a multithread operation between the parent and child sessions. The following diagram illustrates the flow of a background task. In the illustration, the threads start in the order: THREAD A, THREAD B, THREAD C.

:::image type="content" source="media/page-background-task-flow-v4.png" alt-text="Diagram showing a page enqueuing a child task, running its codeunit, and handling results or errors in the parent session." lightbox="media/page-background-task-flow-v4.png":::

### Background task characteristics and behavior

A page background task has the following characteristics:
- Runs in a read-only child session. It can't persist database changes or perform work that requires database write locks. Read-only access doesn't imply that the database performs no read locking.
- Runs on the same [!INCLUDE[server](includes/server.md)] instance as the parent session.
- Passes input parameters and results as `Dictionary of [Text, Text]` values.
- Calls `OpenCompany` and executes in its own transaction. It can't access page globals or the parent transaction's uncommitted changes.
- The callback triggers can't execute UI operations, except notifications and control updates.
- Closing the calling page or parent session requests cancellation. Inserting or deleting the current record, or navigating to a different record, can also cancel the task. This condition doesn't mean that every field edit cancels it. Renaming a record doesn't automatically cancel the task; cancel it explicitly if your calculation requires that behavior.
- Has configurable default and maximum timeouts. A timeout invokes the error callback. Ordinary cancellation can end a task without invoking either callback.
- Doesn't insert session event records; it relies on the parent session event records.
- Runs isolated from the parent session. Apart from the completion and error triggers, it can't call back to the parent session.
- Queues tasks when the concurrency limit for the parent session is reached, subject to the separate limit on registered unfinished tasks.
- Makes a web service caller wait synchronously for completion, while the work still runs in an isolated, read-only child session.
- Doesn't consume an additional interactive concurrent-session license count. The parent user's license and permissions still apply.

### Background tasks API

The API for background tasks includes the following methods and triggers:

|Type|Name|Description|
|----|----|-----------|
|Methods|[EnqueueBackgroundTask](methods-auto/page/page-enqueuebackgroundtask-method.md)|Queues the codeunit in a child session without a UI. Successful completion invokes `OnPageBackgroundTaskCompleted`; a task error invokes `OnPageBackgroundTaskError`. Closing the page requests cancellation.|
||[GetBackgroundParameters](methods-auto/page/page-getbackgroundparameters-method.md)|Gets the page background task input parameters.|
||[SetBackgroundTaskResult](methods-auto/page/page-setbackgroundtaskresult-method.md)|Sets the result dictionary passed to `OnPageBackgroundTaskCompleted` after successful completion.|
||[RunPageBackgroundTask](methods-auto/testpage/testpage-runpagebackgroundtask-method.md)|Runs the task codeunit in a child session and waits for completion. Completion and error triggers aren't invoked by default; set `RunCompletionTriggers` to `true` to invoke them.|
||[CancelBackgroundTask](methods-auto/page/page-cancelbackgroundtask-method.md)|Attempt to cancel a page background task.|
|Triggers|[OnPageBackgroundTaskCompleted](triggers-auto/page/devenv-onpagebackgroundtaskcompleted-page-trigger.md)|Runs after a page background task has successfully completed.|
||[OnPageBackgroundTaskError](triggers-auto/page/devenv-onpagebackgroundtaskerror-page-trigger.md)|Runs when an error occurs in a page background task. |

## How to create a page background task

The following figure illustrates the application objects and code involved in creating a background task. The code has been simplified for demonstration purposes.

:::image type="content" source="media/page-background-task-code.png" alt-text="Diagram showing input parameters, returned results, and errors exchanged between a page and its background task codeunit." lightbox="media/page-background-task-code.png":::

The general steps are as follows:

1. Create a background task codeunit that includes the logic that you want to run in the background.
2. Add code to the page that creates, or *enqueues*, the task at runtime.
3. Add an [OnPageBackgroundTaskCompleted trigger](triggers-auto/page/devenv-onpagebackgroundtaskcompleted-page-trigger.md) to handle the results and update the UI.
4. Add an [OnPageBackgroundTaskError trigger](triggers-auto/page/devenv-onpagebackgroundtaskerror-page-trigger.md) to handle task errors.

The following sections use a simple example that extends the **Customer Card** page. The task gets the current system time, waits a specified number of milliseconds, and gets the system time again. The page has three new fields: **Start Time**, **Duration**, and **End Time**. After the task completes, the page displays the results and a notification.

:::image type="content" source="media/page-background-cutomer-card.png" alt-text="Illustrative Customer Card showing custom Start Time, Duration, and End Time fields and a task completion notification.":::

The screenshot illustrates the custom fields, not the current client layout. **Duration** displays the requested wait interval in milliseconds, not a measured elapsed duration.

## Creating a background task codeunit

You create a codeunit that does the computations that you want to run in the background. You'll also have to include code that collects the results of computations and passes them back to the calling page for handling.

The background task codeunit is a standard codeunit, which you create like any other codeunit, except it has the following characteristics:

- The `OnRun()` trigger runs without a record.
- It can't display any UI.
- It can read persistent data but can't change it. A write attempt fails with a read-only restriction or a denied write operation. For example, an insert can produce a message such as `You don't have the following permissions on TableData 50125: Insert`. Granting more write permissions doesn't make the child session writable. This also applies to Isolated Storage. For example, when a test runs the task with `TestPage.RunPageBackgroundTask`, `IsolatedStorage.Set` and `IsolatedStorage.Delete` fail with the error code `DB:ReadOnlySession`, and `IsolatedStorage.Get` and `IsolatedStorage.Contains` of a key that doesn't exist return `false` without an error.
- Convert typed values to and from text by using `Format()` and `Evaluate()`.

Learn more about creating the object in [Codeunit object](devenv-codeunit-object.md).

### Getting the input parameters from the page background task

An enqueued task can include input parameters for the worker codeunit. The parameters are key-value pairs in a `Dictionary of [Text, Text]`, available in the codeunit's `OnRun` trigger.

To get the parameters, call [GetBackgroundParameters](methods-auto/page/page-getbackgroundparameters-method.md):

```AL
Parameters := Page.GetBackgroundParameters();
```

Use [Evaluate](methods-auto/system/system-evaluate-method.md) to convert parameter values to the types needed for your calculations.

### Defining and setting the results

The results must be a `Dictionary of [Text, Text]`. When the codeunit completes successfully, the parent session receives them in `OnPageBackgroundTaskCompleted`, as explained later in this article.

The basic steps for defining the results are as follows:

1. Define a variable of the data type `Dictionary of [Text, Text]` for holding the results.
2. Use the [Add](methods-auto/dictionary/dictionary-add-method.md) to add key-value pairs for the results to the dictionary.
3. Call `Page.SetBackgroundTaskResult` to set the task's results.

    ```AL
    Page.SetBackgroundTaskResult(Result);
    ```

### Example

In this example, the page background task codeunit gets the current system time. Then, after waiting a short period of time, it gets the system time again. The waiting period is defined by an input parameter (called `Wait`) that you pass to the background task from the parent session.
<!-- 
```
codeunit 50100 PBTDataSumConcatRow​
{​
  TableNo = PBTData;​
​
  trigger OnRun()​
  var​
    RecId: Code[10];​
    Result: Dictionary of [Text, Text];​
  begin​
    if not Evaluate(RecId, Page.GetBackgroundParameters().Get('RecId')) then​
      Error('RecId could not be parsed.');​
​
    if not Get(RecId) then​
      Error('PBTData record ID %1 was not found.', RecId);​
​
    Result.Add('Sum', Format(IntA + IntB + IntC));​
    Result.Add('Concat', TextA + '-' + TextB);​
​
    Page.SetBackgroundTaskResult(Result);​
  end;​
}​
```
-->
```AL
codeunit 50100 PBTWaitCodeunit
{
    trigger OnRun()
    var
        Result: Dictionary of [Text, Text];
        StartTime: Time;
        WaitParam: Text;
        WaitTime: Integer;
        EndTime: Time;
    begin
        if not Evaluate(WaitTime, Page.GetBackgroundParameters().Get('Wait')) then
            Error('Could not parse parameter WaitParam');

        StartTime := System.Time();
        Sleep(WaitTime);
        EndTime := System.Time();

        Result.Add('started', Format(StartTime));
        Result.Add('waited', Format(WaitTime));
        Result.Add('finished', Format(EndTime));

        Page.SetBackgroundTaskResult(Result);
    end;
}

```

## Enqueuing a background task on the page

Call [EnqueueBackgroundTask](methods-auto/page/page-enqueuebackgroundtask-method.md) from the page to queue the worker codeunit:

1. Define any input parameters for the background task.

    Use a `Dictionary of [Text, Text]` for input parameters. The following code declares a dictionary and adds one key-value pair.

    ```AL
    var
        TaskParameters: Dictionary of [Text, Text];
    begin

        TaskParameters.Add('Wait', '1000');
      ...
    end
    ```

2. Define an `Integer` variable for the task ID. Keep it as a page global when callbacks need to identify the task, as in this example.

    You don't have to assign a value to this variable. The ID is assigned automatically when the background task is enqueued.

3. Call `CurrPage.EnqueueBackgroundTask`.

    Choose a page trigger from which to enqueue the task.

    > [!IMPORTANT]
    > For work tied to the current record, enqueue the task when that record is established, typically in `OnAfterGetCurrRecord`. Avoid relying on `OnOpenPage` or `OnValidate` when the record might subsequently be inserted, deleted, or replaced, because this condition can cancel the task.

    Once you've determined the location, add the following code to enqueue the background task:

    ```AL
    CurrPage.EnqueueBackgroundTask(TaskID, CodeunitId, Parameters, Timeout, ErrorLevel);
    ```

    |Parameter|Description|Required|
    |---------|-----------|--------|
    | `TaskId` | An `Integer` variable passed by reference to receive the task ID. Use a page global if callbacks need to retain and compare the ID. | Yes |
    |`CodeunitId`|The ID of the background task codeunit. |Yes|
    |`Parameters`|The dictionary variable that is defined for the input parameters to the background task|No|
    | `Timeout` | The timeout in milliseconds. If omitted, **Page Background Task Default Timeout** applies, with a default of 120,000 ms. A positive value above **Page Background Task Max Timeout** is reduced to that configured maximum, whose default is 600,000 ms. These values are configuration defaults, not universal hard limits. A timeout invokes `OnPageBackgroundTaskError`. Learn more about the parameter in [Timeout](methods-auto/page/page-enqueuebackgroundtask-method.md#timeout) and about retrying in [Re-enqueuing background tasks](#reenqueue).|No|
    | `ErrorLevel` | The severity of an unhandled child-task error. `PageBackgroundTaskErrorLevel::Ignore` suppresses its default client indication. `PageBackgroundTaskErrorLevel::Warning` reports it with warning severity. `PageBackgroundTaskErrorLevel::Error` reports it with error severity and is the default. This setting doesn't prevent `OnPageBackgroundTaskError` from running.|No|

### <a name="reenqueue"></a>Re-enqueuing background tasks

There are some scenarios where you want to enqueue a page background task again, after it's been initially enqueued. For example:

- You want to refresh the data on the page, like a part in a FactBox.
- You want to re-enqueue a task if it times out. A timeout returns the error code `ChildSessionTaskTimeout`.

To re-enqueue a task, call `CurrPage.EnqueueBackgroundTask` from `OnPageBackgroundTaskCompleted` or `OnPageBackgroundTaskError`, depending on your scenario. Learn more about automatic refresh in the [PageBackgroundTask.AutoRefresh sample](https://github.com/microsoft/BCTech/tree/master/samples/PageBackgroundTask.AutoRefresh).

> [!NOTE]
> Use this pattern cautiously to avoid endless looping and applying excessive load on the server. Also, consider the **Child Sessions Max Queue Length** limit of the server instance. If this limit is exceeded, enqueuing will fail.

### Design considerations and limitations

- A task tracks the calling page's current record. Closing the page, deleting or inserting its record, or navigating to another record can cancel the task. A rename doesn't automatically cancel it. This rule isn't a promise that every field edit causes cancellation.
- Avoid enqueuing a task for each row in `OnAfterGetRecord`. List pages retrieve multiple records, and a task tied to a record can be canceled when the current record changes. Use `OnAfterGetCurrRecord` for work associated with the selected record rather than expecting a result for each fetched row.
- By default, five child tasks can run simultaneously per parent session. Additional tasks wait for a slot, up to the limit on registered unfinished tasks. In version 15.2 and later, server settings let you configure these limits. Learn more about the settings in [Configuring Business Central Server - asynchronous processing](../administration/server-instance-settings.md#run-background-sessions-and-page-tasks).

The four relevant server settings are:

| Setting | Default | Purpose |
|---------|---------|---------|
| **Child Sessions Max Concurrency** | 5 | Limits simultaneous child tasks per parent session. |
| **Child Sessions Max Queue Length** | 100 | Limits registered unfinished child tasks, including running tasks. Enqueueing fails when this limit is reached. |
| **Page Background Task Default Timeout** | 2 minutes | Applies when the timeout parameter is omitted. |
| **Page Background Task Max Timeout** | 10 minutes | Caps positive timeout values. |

These settings are separate from scheduled-task concurrency. Changing `TaskSchedulerMaximumConcurrentRunningTasks` doesn't change page background task concurrency. Configuration access and service-enforced limits depend on your deployment. Prefer omitting the timeout to use the configured default; don't pass `0` to mean "use the default."

Learn more about limits in Business Central online in [Asynchronous processing limits](../administration/operational-limits-online.md#Task).


<!--
- If a timeout occurs, you can re-schedule the task in the completion trigger by using the automatic refresh capability. ​For more information and samples, see the [BCTech GitHub repository](https://github.com/microsoft/BCTech/tree/master/samples/PageBackgroundTask.AutoRefresh).
-->
### Example

The following example extends **Customer Card** page of the base application to include three fields for displaying times that are calculated in a page background task.

Add the completion and error triggers shown in the following sections to this same page extension. The example waits for 1,000 ms and allows a 10,000-ms timeout to leave time for startup and result processing. This sample timeout isn't a scheduling guarantee and is subject to the configured maximum.

```AL
pageextension 50100 CustomerCardExt extends "Customer Card"
{
    layout
    {
        addlast(General)
        {

            field(starttime;starttime)
            {
                ApplicationArea = All;
                Caption = 'Start Time';
                ToolTip = 'Specifies the time when the background task started waiting.';
                Editable = false;
            }

            field(durationtime;durationtime)
            {
                ApplicationArea = All;
                Caption = 'Duration';
                ToolTip = 'Specifies the requested waiting time, in milliseconds.';
                Editable = false;
            }

            field(endtime;endtime)
            {
                ApplicationArea = All;
                Caption = 'End Time';
                ToolTip = 'Specifies the time when the background task finished waiting.';
                Editable = false;
            }
        }
    }

    var
        // Global variable used for the TaskID
        WaitTaskId: Integer;

        // Variables for the three fields on the page
        starttime: Text;
        durationtime: Text;
        endtime: Text;

    trigger OnAfterGetCurrRecord()
    var
        //Defines a variable for passing parameters to the background task
        TaskParameters: Dictionary of [Text, Text];
    begin
         TaskParameters.Add('Wait', '1000');

        CurrPage.EnqueueBackgroundTask(WaitTaskId, Codeunit::PBTWaitCodeunit, TaskParameters, 10000, PageBackgroundTaskErrorLevel::Warning);
    end;
}

```

<!--
var​
  TaskSumId: Integer;​
​
trigger OnAfterGetRecord()​
var​
  TaskParameters: Dictionary of [Text, Text];​
begin​
  if (TaskSumId > 0) then​
    Currpage.CancelBackgroundTask(TaskSumId);​
​
  TaskParameters.Add('RecId', Id);​
  CurrPage.EnqueueBackgroundTask(TaskSumId, 50100, TaskParameters, 1000, PageBackgroundTaskErrorLevel::Warning);​
end;

-->
## Coding the background task completion trigger to handle the results

When a page background task completes successfully, `OnPageBackgroundTaskCompleted` runs in the parent session with the result dictionary. Add code to update page controls or cache results in the database. The parent callback can write data if the user has permission, even though the child task is read-only. The trigger has the following signature:

```AL
trigger OnPageBackgroundTaskCompleted(TaskId: Integer; Results: Dictionary of [Text, Text])
```

|Parameter|Description|
|---------|-----------|
|`TaskId`|The ID that is assigned to the background task.|
|`Results`|The results of the background task|

### Design considerations and limitations

- Use the task ID assigned by `EnqueueBackgroundTask` to identify a specific task.
- The client user must have the appropriate write permission to cache results in the database.
- Don't call `CurrPage.Update` to apply callback results. Its normal update effect is cleared; the client applies changed control values after the callback.
- Apart from notifications and control updates, the callback can't display UI.

### Example

The following example modifies the `OnPageBackgroundTaskCompleted` trigger to update the page with the started and finished times that were calculated in the page background task, and displays a notification that the times have been updated.

```AL
    trigger OnPageBackgroundTaskCompleted(TaskId: Integer; Results: Dictionary of [Text, Text])
    var
        started: Text;
        waited: Text;
        finished: Text;
        PBTNotification: Notification;
    begin
        if (TaskId = WaitTaskId) then begin
            Evaluate(started, Results.Get('started'));
            Evaluate(waited, Results.Get('waited'));
            Evaluate(finished, Results.Get('finished'));

            starttime := started;
            durationtime := waited;
            endtime := finished;
            PBTNotification.Message('Start and finish times have been updated.');
            PBTNotification.Send();
        end;
    end;
```
<!--
```
trigger OnPageBackgroundTaskCompleted(TaskId: Integer; Results: Dictionary of [Text, Text])​
var​

begin​
  if (TaskId = TaskSumId) then begin​
    Evaluate(RecordSumAsync, Results.Get('Sum'));​
    Results.Get('Concat', RecordTextContatAsync);​
  end;​
end;
```
-->
## Handling errors

Within the page background task flow, errors can occur in three different locations:

- The page background task codeunit.

    > [!NOTE]
    > A background task timeout also results in an error.
- The `OnPageBackgroundTaskError` trigger of the page.
- The `OnPageBackgroundTaskCompleted` trigger of the page.

When errors occur in the page background codeunit, you can control how the errors affect the client UI and the resultant data. For example, some errors are more severe than others. In some cases, you should notify users when an error occurs. In other cases, you can ignore the error.

Errors in `OnPageBackgroundTaskError` or `OnPageBackgroundTaskCompleted` are reported in the client with error severity, regardless of the child task's `ErrorLevel`.

### Handling errors that occur in the background task

When an error occurs in the page background task codeunit, the `OnPageBackgroundTaskError` trigger of the page in the parent session is automatically called with information about the error. To handle these errors, you can either use the `OnPageBackgroundTaskError` trigger as-is, that is with no custom code, or you can add custom code to the trigger to handle the errors separately.

The `OnPageBackgroundTaskError` trigger has the following signature:

```AL
trigger OnPageBackgroundTaskError(TaskId: Integer; ErrorCode: Text; ErrorText: Text; ErrorCallStack: Text; var IsHandled: Boolean)
```

The following table describes the parameters of the trigger:

|Parameter|Description|
|---------|-----------|
|`TaskId`|Specifies the ID assigned to the background task.|
|`ErrorCode`|Specifies the error code assigned to the error that occurred in the background task, for example, `NDBCS:Deadlock` or `DB:FatalCode`. The error code is assigned by the [!INCLUDE[server](includes/server.md)] instance.|
|`ErrorText`|Specifies the error message of the error that occurred in the background task.|
|`ErrorCallStack`|Specifies the error's call stack on the [!INCLUDE[server](includes/server.md)] instance.|
|`IsHandled`|Specifies whether the error is handled. The default is `false`. |

#### Using the error trigger as-is

<!--
If you don't add any code to the `OnPageBackgroundTaskError`, then all errors that occurs in the page background task will appear in the client UI with the severity level that was specified for the background task when it was enqueued by the ENQUEUEBACKGROUNDTASK method.
-->
To use the configured severity for all task errors, leave `OnPageBackgroundTaskError` empty or omit it. The `ErrorLevel` parameter that you pass to `EnqueueBackgroundTask` controls default handling in the client.

- If `ErrorLevel` is `PageBackgroundTaskErrorLevel::Ignore`, the unhandled error has no default client indication.
- If `ErrorLevel` is `PageBackgroundTaskErrorLevel::Warning` or `PageBackgroundTaskErrorLevel::Error`, the failure is reported in the client with the configured severity.

In the current web client, these two severity levels use the same default notification presentation. They remain distinct runtime error levels.

For this implementation, you can either add the empty `OnPageBackgroundTaskError` trigger or omit the trigger entirely.
<!--
|`ErrorLevel`|Description|
|------------|---------|
|`PageBackgroundTaskErrorLevel:Ignore`|The error is ignored; the client UI is not affected.|
|`PageBackgroundTaskErrorLevel:Warning`|The error appears with the severity level **Warning**.|​
|`PageBackgroundTaskErrorLevel:Error`|The error appears ith the severity level **Error**.|​

-->
#### Customizing the OnPageBackgroundTaskError trigger

When `OnPageBackgroundTaskError` runs, it receives the error code, text, and call stack. Use this information and the `IsHandled` Boolean parameter to handle selected failures:

- If `IsHandled` is `true`, your code replaces default error handling. You can update controls and the associated record within the callback restrictions. Handling an error doesn't invoke the success callback or restore discarded task results.
- If `IsHandled` remains `false`, its default, the client uses the `ErrorLevel` specified when the task was enqueued.

### Example

The following example modifies the `OnPageBackgroundTaskError` trigger to display a more user-friendly notification in the client when the error `Could not parse parameter WaitParam` or timeout occurs in the page background task.
<!--
```
trigger OnPageBackgroundTaskError(TaskId: Integer; ErrorCode: Text; ErrorText: Text; ErrorCallStack: Text; var IsHandled: Boolean)​
begin​
  if (TaskId = TaskSumId) then begin​
    if (ErrorCode = 'NDBCS:Deadlock') then begin​
      // Suppress the error, and show -2000 for this example​
      IsHandled := true;​
      RecordSumAsync := -2000;​
      exit;​
    end else if (ErrorCode = 'DB:FatalCode') then begin​
      // Throws a new error message with the severity PageBackgroundTaskErrorLevel:Error​
      Error('Fatal error while calculating data');​
    end;​
​
   // IsHandled = false, so the original error will be displayed in the client​
   // with the severity specified at enqueuing, and with ErrorText as content.​
   end;​
end;
```
-->
```AL
trigger OnPageBackgroundTaskError(TaskId: Integer; ErrorCode: Text; ErrorText: Text; ErrorCallStack: Text; var IsHandled: Boolean)
var
    PBTErrorNotification: Notification;
begin
    if TaskId <> WaitTaskId then
        exit;

    if (ErrorCode = 'ChildSessionTaskTimeout') then begin
        PBTErrorNotification.Message('It took too long to get results. Try again.');
    end
    else if (ErrorText = 'Could not parse parameter WaitParam') then begin
        PBTErrorNotification.Message('Something went wrong. The start and finish times haven''t been updated.');
    end
    else
        exit;

    IsHandled := true;
    PBTErrorNotification.Send();
end;
```

The task ID check leaves errors from unrelated tasks untouched. This demonstration matches the worker's exact parse-error text; that comparison is sensitive to localization. Use a stable application error identifier when your error design provides one. The timeout case uses `ChildSessionTaskTimeout`, not a localized timeout message. Unknown errors remain subject to `ErrorLevel`.

## Testing page background tasks

The `TestPage` data type includes `RunPageBackgroundTask`, which runs the worker in a child session and waits for completion. The following test codeunit is a smoke-test example that displays the returned dictionary. It isn't an assertion-based test suite.

By default, this helper doesn't invoke completion or error triggers. Set `RunCompletionTriggers` to `true` to test their handling. The helper doesn't reproduce production scheduling, timeouts, or page-close and navigation cancellation.

```AL
codeunit 50122 MyPBTCodeunit
{
    Subtype = Test;
    trigger OnRun()
    begin
        CustomerCard.OpenEdit();

        // Adds the parameters to be used as input to the background task
        TaskParameters.Add('Wait', '1000');

        // Runs the background task codeunit
        Results := CustomerCard.RunPageBackgroundTask(50100, TaskParameters);

        // Returns the results in the client
        Message('Start time: ' + '%1' + ', Duration :' + '%2' + ', Finished time: ' + '%3', Results.Get('started'), Results.Get('waited'), Results.Get('finished'));
    end;

    var
        CustomerCard: TestPage "Customer Card";

        Results: Dictionary of [Text, Text];
        TaskParameters: Dictionary of [Text, Text];
}
```

## Debugging page background tasks

Use the interactive debugger for page background tasks. Learn more about configuring a debugging session in [Debugging](devenv-debugging.md). The following limitations apply within one debugger connection, not across all developers' sessions:

- Only one session can be debugged at a time.
- If you hit a breakpoint in a child session, the child session becomes the debugged session.
- Other sessions continue to run normally.
- In other sessions, the breakpoints and error sessions will be ignored until the child session is completed.

Snapshot debugging doesn't capture page background tasks in the current implementation.

## Monitoring page background tasks

If you have access to server monitoring, use the **# Active Child sessions** performance counter and the event log.  

The **# Active Child sessions** performance counter monitors active child sessions on the [!INCLUDE[server](../developer/includes/server.md)] instance.

In server event-log entries, **Session type** identifies the child as `ChildSession`. Errors and warnings can appear in the server's **Admin** channel; other diagnostics use their configured channels. Entries from `OnPageBackgroundTaskError` or `OnPageBackgroundTaskCompleted` use the parent session's connection type, such as `WebClient`, not a fixed `Background` label.

## <a name="partpages"></a>Designing part pages for page background tasks

Parts are pages embedded within other pages. Part types include `ListPart`, `CardPart`, and `HeadlinePart`; a `HeadlinePart` is hosted on a `RoleCenter`. A part can use one or more page background tasks.

In contexts that mask pending data, such as cues and FactBoxes, values can appear as dashes while the part's initial tasks are pending. This masking can hide synchronous values in the same part. Refresh presentation can differ, and tasks re-enqueued by completion or error callbacks don't add the initial pending-data state. To show independent synchronous values immediately, place them in a separate part.


## Related information
[Async processing overview](devenv-async-overview.md)  
[Performance articles for developers](../performance/performance-developer.md)  
[Configuring Business Central Server - asynchronous processing](../administration/server-instance-settings.md#run-background-sessions-and-page-tasks)  
[Business Central performance counters](../administration/performance-counters.md)  
[Monitoring Business Central Server events](../administration/monitor-server-events.md)  
[Page parts overview](devenv-designing-parts.md)  
