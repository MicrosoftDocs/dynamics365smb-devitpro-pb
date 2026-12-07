---
title: "Customize Business Central Cards in Microsoft Teams"
description: Learn how to customize Business Central cards in Microsoft Teams with field groups and events, including field order, images, captions, and values.
ms.date: 11/30/2026
ms.topic: how-to
author: jswymer
ai-usage: ai-assisted
---
# Extending Teams cards

[!INCLUDE [online_only](includes/online_only.md)]

In this article, you'll learn how to customize the fields that display on a Teams card. You customize the fields by using the `fieldgroups` control on the source table or using events. You can also combine these two methods to achieve the results that you want.

## Extend Teams cards by using field groups

This section explains how to customize the fields that display on Teams card by setting metadata in [!INCLUDE [prod_short](includes/prod_short.md)] page and table objects.

<a name="card"></a>

### Understanding the card layout in Teams

The main metadata elements for displaying fields in Teams are the `Brick` [field group](devenv-field-groups.md), together with the page and field captions. If a table doesn't have a `Brick` field group, the `DropDown` field group and primary keys help determine the fields that display. This section describes how the app selects and arranges fields on the card in Teams. Use this information to help define your `Brick` field group.

#### What fields are displayed

A `Brick` field group lets you specify fields for a Teams card, but it isn't required. The app selects fields in this order:

1. If a `Brick` field group exists, the app uses the fields specified by the `Brick` field group.
2. If a `Brick` field group doesn't exist, the app uses fields that are defined in the `DropDown` field group.
3. If a `DropDown` field group doesn't exist, the app uses the primary key fields and any existing `Name` and `Description` fields in the table.

Page visibility and removed controls can further limit the fields included in the summary.

#### How fields are arranged

The app uses different layouts depending on whether it can load an image from the summary fields. A media field in the `Brick` field group doesn't produce an image layout if it has no usable image data. The image arrangement also depends on the layout used by the Teams integration service.

Except for media fields, the field order in the `Brick` field group determines the order on the card. These customization methods control summary fields and their order. They don't let you supply an arbitrary card layout, add custom action buttons, or change the overall card style. The Teams integration service controls the layout and built-in actions.

The following table explains layouts with and without an image. The figures illustrate the stacked layout.

|With media|Without media|
|----------|-------------|
|:::image type="content" source="media/teams-card-with-media.png" alt-text="Illustration of the stacked Teams card layout with a title, page caption, image, and remaining fields.":::<br /><br />The second field defined in the `Brick` field group supplies the identifying value shown as a large title. The page caption is the subtitle, and the remaining fields appear below. Image placement depends on the service layout:<ul><li>The stacked layout shows the title, page caption, media thumbnail, and remaining fields from top to bottom.</li><li>The side-by-side layout shows a small thumbnail to the left of the title and the subtitle that shows the page caption, with the remaining fields below.</li></ul>If the identifying field is blank, the page caption is used as the title.<br /><br />Guidelines:<ul><li>For the second field, use a field that identifies the record, like a name or description field.</li><li>Don't place a media field as the second field in the `Brick` field group. Image placement is controlled by the service layout, not the media field's position.</li><li>Only one image is shown. The renderer uses the first media field in the supplied field order that it can successfully load as an image. If an earlier media field is empty or invalid, a later media field can supply the image.</li><li>BLOB data type fields aren't supported.</li></ul>|:::image type="content" source="media/teams-card-without-media.png" alt-text="Illustration of a Teams card without an image, showing the page caption followed by summary fields.":::<br /><br />The card is laid out from top to bottom as follows:<ol><li>The page's caption property value.</li><li>The second field defined in the `Brick` field group.</li><li>The remaining brick fields in the order they're defined.</li></ol><br />Guidelines:<ul><li>BLOB data type fields aren't supported.</li></ul>|

### Using the Brick field group

By default, the fields that display on a card in Teams are based on the `Brick` [field group](devenv-field-groups.md) that's defined on a page's source table. The `Brick` field group is the same element that determines which fields display with records in list pages viewed as tiles in the client. So you'll have to keep it in mind when designing for Teams.

Use the `Brick` field group to identify a subset of table fields that best summarize a record. Typically, you include fields that allow users to quickly identify the record and give insight about the record at a glance. The following code illustrates the syntax of a `Brick` field group on a table:

```al
fieldgroups
{
    fieldgroup(Brick; field[, field][, field])
    {
    }
}
```

The order that you specify fields is important. For an explanation, see [Understanding the card layout in Teams](#card) in this article.

#### Example

This code example adds a simple table and card page. The `Brick` field group specifies which fields of the table will display in a Teams card, as illustrated by the following figure:

:::image type="content" source="media/teams-card-simple-example.png" alt-text="Illustration of a Teams card for the sample table, with a description, image placeholder, and record number.":::

```al
Table 50100 MyTable
{

    fields
    {
        field(1; Number; Integer)
        {
        }
        field(2; Description; Text[50])
        {
        }
        field(3; Inventory; Integer)
        {
        }
        field(4; Image; Media)
        {
        }
    }

    keys
    {
        key(PK; Number)
        {
        }
    }

    fieldgroups
    {
        fieldgroup(Brick; Number, Description, Image)
        {
        }
    }
}

page 50100 MyPage
{
    PageType = Card;
    ApplicationArea = All;
    UsageCategory = Administration;
    SourceTable = MyTable;
    Caption = 'My Card Page';

    layout
    {
        area(Content)
        {
            group(GroupName)
            {
                field(Number; Rec.Number)
                {
                    ApplicationArea = All;
                    Caption = 'Number';
                    ToolTip = 'Specifies the record number.';
                }
                field(Description; Rec.Description)
                {
                    ApplicationArea = All;
                    Caption = 'Description';
                    ToolTip = 'Specifies a description of the record.';
                }
                field(Inventory; Rec.Inventory)
                {
                    ApplicationArea = All;
                    Caption = 'Inventory';
                    ToolTip = 'Specifies the inventory quantity.';
                }
            }
        }
    }
}
```

Learn more about the `Brick` field group in [Displaying data as tiles](devenv-lists-as-tiles.md).

#### Extensibility limitations on the Brick field group

The following list provides information to keep in mind when designing table and table extension objects in your extensions:

- You can add a `Brick` field group to a new table object.
- In a table extension object, use `addlast(Brick; <Field>)` to append fields to an existing `Brick` field group. You can't overwrite the existing field group.
- Starting with Business Central 2023 release wave 2, if the base table doesn't define a `Brick` field group, the `addlast` control creates it dynamically.

## Extending Teams cards by using events

Business Central offers the following events for customizing the fields and data that appear in a Teams card:

|Event|Description|
|-----|-----------|
|`OnBeforeGetPageSummary`|Use this event to supply a custom JSON array of summary fields and values. Set `Handled` to `true` to use that array and skip the default selection and retrieval of summary fields. Subscribing without setting `Handled` to `true` doesn't skip the default processing.|
|`OnAfterGetSummaryFields`|Use this event to specify a custom set of fields from the same table as the record. You can add fields that aren't in the source table's `Brick` field group, including fields added by a table extension.|
|`OnAfterGetPageSummary`|Use this event to modify fields and values that the platform selected for the card. For example, you can change a field's caption or value.|

The events are part of the [Page Summary Provider](https://github.com/microsoft/BCApps/tree/main/src/System%20Application/App/Page%20Summary%20Provider) module of the Microsoft System Application.

> [!NOTE]
> In most cases, we recommend you set the `Brick` field group instead of using events to define card content. This ensures a consistent experience across the Business Central Web client, mobile devices, and Teams.

### Event flow

The following figure illustrates the sequence of the events and operations involved in building the card in Teams. The flow has been simplified for illustration purposes.

<!-- ![Sequence of events and operations for building a card in Teams.](media/teams-events-flow-v17.png) -->

:::image type="content" source="media/teams-events-flow-v17_3.png" alt-text="Flowchart showing how Handled bypasses default summary retrieval and the two later Teams card events." lightbox="media/teams-events-flow-v17_3.png":::

### OnBeforeGetPageSummary event

The `OnBeforeGetPageSummary` event gives you the most control over the fields and data that appear in the card. With this event, you supply summary fields and values in a JSON array. When `Handled` is `true`, the provider uses that array instead of retrieving the default fields. Other subscribers to `OnBeforeGetPageSummary` can still run and modify the shared event parameters.

#### Syntax

The `OnBeforeGetPageSummary` event subscription has the following syntax:

```al
[EventSubscriber(ObjectType::Codeunit, Codeunit::"Page Summary Provider", 'OnBeforeGetPageSummary', '', false, false)]
local procedure OnBeforeGetPageSummary(PageId: Integer; RecId: RecordId; var FieldsJsonArray: JsonArray; var Handled: Boolean)
```

#### Parameters

|Parameter|Description|
|---------|-----------|
|`PageId`|The ID of the page for which to retrieve page summary.|
|`RecId`|The underlying record ID of the source table for the page being retrieved, based on the bookmark.|
|`FieldsJsonArray`|A JSON array that includes the fields and values to display on the card, if the event is handled.|
|`Handled`|When `true`, uses `FieldsJsonArray` and skips the default processing of summary fields, including `OnAfterGetSummaryFields` and `OnAfterGetPageSummary`.|

#### Behavior and recommended use

This event is raised before the provider retrieves the default summary fields, for example, from the `Brick` field group. If `Handled` is `true` after the subscribers run, the provider uses `FieldsJsonArray` and skips both `OnAfterGetSummaryFields` and `OnAfterGetPageSummary`. Otherwise, the default processing continues.

For these reasons, use this event only if you don't want to use any fields of the source table in the card.

#### Example

The following code example uses `OnBeforeGetPageSummary` to change the fields on a Teams card, as shown in the following table:

|Before|After|
|------|-----|
|:::image type="content" source="media/teams-card-vendor-before-1.png" alt-text="Illustration of the original vendor card in Teams before the summary is replaced by an event subscriber.":::|:::image type="content" source="media/teams-card-vendor-after-1.png" alt-text="Illustration of a vendor card with Name, Note, Address, and Phone No. supplied by the summary event.":::|

```al
[EventSubscriber(ObjectType::Codeunit, Codeunit::"Page Summary Provider", 'OnBeforeGetPageSummary', '', false, false)]
local procedure OnBeforeGetPageSummary(PageId: Integer; RecId: RecordId; FieldsJsonArray: JsonArray; var Handled: Boolean)
var
    Vendor: Record Vendor;
begin
    if PageId <> Page::"Vendor Card" then
        exit;

    if not Vendor.Get(RecId) then
        exit;

    AddField(FieldsJsonArray, 'Name', Vendor.Name, 'Text');
    AddField(FieldsJsonArray, 'Note', 'Added by extension', 'Text');
    AddField(FieldsJsonArray, 'Address', Vendor.Address, 'Text');
    AddField(FieldsJsonArray, 'Phone No.', Vendor."Phone No.", 'Text');

    Handled := true;
end;

local procedure AddField(var FieldsJsonArray: JsonArray; Caption: Text; FieldValue: Text; FieldType: Text)
var
    FieldsJsonObject: JsonObject;
begin
    FieldsJsonObject.Add('caption', Caption);
    FieldsJsonObject.Add('fieldValue', FieldValue);
    FieldsJsonObject.Add('fieldType', FieldType);
    FieldsJsonArray.Add(FieldsJsonObject);
end;
```

### OnAfterGetSummaryFields event

The `OnAfterGetSummaryFields` event lets you add or remove fields selected by the platform. For example, if the platform selects fields from the `Brick` field group, use this event to add other fields from the same table.

#### Syntax

```al
[EventSubscriber(ObjectType::Codeunit, Codeunit::"Page Summary Provider", 'OnAfterGetSummaryFields', '', false, false)]
local procedure OnAfterGetSummaryFields(PageId: Integer; RecId: RecordId; var FieldList: List of [Integer])
```

#### Parameters

|Parameter|Description|
|---------|-----------|
|`PageId`|The ID of the page object in Business Central that the card is generated for.|
|`RecId`|The underlying record ID in the source table for the page being retrieved, based on the bookmark.|
|`FieldList`|The list of fields that will be returned.|

#### Behavior and recommended use

This event is raised after the platform gets the summary fields from the table. It isn't raised if `OnBeforeGetPageSummary` was handled.

The event is useful for specifying a custom set of fields from the same table. It enables the platform to fetch the corresponding values for the current record. If you extended a table with fields, use this event to add the fields to the card.

Here are some considerations, when using this event:

- Use `FieldList` to add or remove individual fields you want to show on the card in Teams.
- Fields on the card in Teams are shown in the order specified by `FieldList`.
- Don't remove all fields from the list, because you'll be removing fields that are added by other partner extensions.

#### Example

The following code example uses `OnAfterGetSummaryFields` to change the fields on a Teams card, as shown in the following table. It requires a table extension that adds the **Vendor Role Name** field to the **Vendor** table.

|Before|After|
|------|-----|
|:::image type="content" source="media/teams-card-vendor-before-1.png" alt-text="Illustration of the original vendor card in Teams before the selected summary fields are changed.":::|:::image type="content" source="media/teams-card-vendor-after-2.png" alt-text="Illustration of a vendor card with balance fields removed and phone number and Vendor Role Name added.":::|

```al
[EventSubscriber(ObjectType::Codeunit, Codeunit::"Page Summary Provider", 'OnAfterGetSummaryFields', '', false, false)]
local procedure OnAfterGetSummaryFields(PageId: Integer; RecId: RecordId; var FieldList: List of [Integer])
var
    Vendor: Record Vendor;
begin
    if PageId <> Page::"Vendor Card" then
        exit;

    // Remove Balance Due  details
    FieldList.Remove(Vendor.FieldNo("Balance Due (LCY)"));
    FieldList.Remove(Vendor.FieldNo("Balance (LCY)"));

    // Add contact number
    FieldList.Add(Vendor.FieldNo("Phone No."));

    // Add new field "Vendor Role Name" from extension
    FieldList.Add(Vendor.FieldNo("Vendor Role Name"));
end;
```

### OnAfterGetPageSummary event

This event allows you to modify, add, or remove fields included in the card through direct access to `FieldsJsonArray`.

#### Syntax

```al
[EventSubscriber(ObjectType::Codeunit, Codeunit::"Page Summary Provider", 'OnAfterGetPageSummary', '', false, false)]
local procedure OnAfterGetPageSummary(PageId: Integer; RecId: RecordId; var FieldsJsonArray: JsonArray)
```

#### Parameters

|Parameter|Description|
|---------|-----------|
|`PageId`|The ID of the page for which to retrieve page summary.|
|`RecId`|The underlying record ID of the source table for the page being retrieved, based on the bookmark.|
|`FieldsJsonArray`|A JSON array that lists the fields and values to include in the card.|

#### Behavior and recommended use

This event is ideal for modifying the list of fields and their values that are selected by the platform.

Use the event to change the value of existing fields or to add fields that don't already exist on the record.

#### Example

The following code example uses `OnAfterGetPageSummary` to change the fields on a Teams card, as shown in the following table:

|Before|After|
|------|-----|
|:::image type="content" source="media/teams-card-vendor-before-1.png" alt-text="Illustration of the original vendor card in Teams before a summary field caption and value are changed.":::|:::image type="content" source="media/teams-card-vendor-after-3.png" alt-text="Illustration of a vendor card with the Contact caption changed to Contact Company and its value to Microsoft.":::|

```al
[EventSubscriber(ObjectType::Codeunit, Codeunit::"Page Summary Provider", 'OnAfterGetPageSummary', '', false, false)]
local procedure OnAfterGetPageSummary(PageId: Integer; RecId: RecordId; var FieldsJsonArray: JsonArray)
var
    FieldJsonToken: JsonToken;
    CaptionToken: JsonToken;
    fieldNo: Integer;
begin
    if PageId <> Page::"Vendor Card" then
        exit;

    // Change value of field caption
    for fieldNo := 0 to FieldsJsonArray.Count() - 1 do begin
        FieldsJsonArray.Get(fieldNo, FieldJsonToken);
        FieldJsonToken.AsObject().Get('caption', CaptionToken);
        if CaptionToken.AsValue().AsText() = 'Contact' then begin
            FieldJsonToken.AsObject().Replace('caption', 'Contact Company');
            FieldJsonToken.AsObject().Replace('fieldValue', 'Microsoft');
            FieldsJsonArray.Set(fieldNo, FieldJsonToken);
            exit;
        end;
    end;
end;
```

This example changes the `Contact` field's caption to `Contact Company` and its displayed value to `Microsoft`.

## Related information

[FAQ for Teams integration](devenv-dev-faq-teams.md)  
[Field groups](devenv-field-groups.md)  
[Designing list pages](devenv-designing-list-pages.md)  
[Working with media on records](devenv-working-with-media-on-records.md)  
