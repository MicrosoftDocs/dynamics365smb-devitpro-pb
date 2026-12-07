---
title: Indented Hierarchy Lists in Business Central
description: Design fixed and collapsible hierarchy lists with AL repeater properties. Configure indentation, initial tree state, and editable examples in Business Central.
ms.date: 12/04/2026
ms.topic: concept-article
author: jswymer
ai-usage: ai-assisted
---
# Designing indented hierarchy lists

Use AL indentation properties to organize related records in fixed or collapsible hierarchy lists.

## Choose a hierarchy style

Using the indentation properties in AL, you can display rows in a parent-child structure.

:::image type="content" source="media/static-tree.png" alt-text="Diagram of a fixed hierarchy list with related rows indented in the first column.":::

Indentation levels visually identify *parent* and *child* rows. Arrange records in display order so that each parent is followed by its descendants. Indenting rows can make related records easier to read.

Use a repeater on a page with a source table. Supported page types include `List`, `Worksheet`, and `ListPart`. The page can also be editable.

There are two kinds of indented hierarchy lists: fixed and collapsible. In a fixed hierarchy, indented rows are always shown. In a collapsible hierarchy, users can collapse and expand parent rows to hide and show child records.

## Create the shared sample table

The examples use the following table and two alternative versions of page `50100 MyPage`. Create the table once, and add only one page version to your project at a time. To try the other hierarchy style, replace the page definition. Use object IDs that are available in your extension.

Use the fixed hierarchy page to create sample records and set their indentation levels before switching to the collapsible version. Both page versions can edit existing records. The user running the example needs permissions to the sample page and table.

```al
table 50100 MyTable
{
    Caption = 'Hierarchy Sample';
    DataClassification = CustomerContent;

    fields
    {
        field(1; Number; Code[10])
        {
            Caption = 'Number';
        }
        field(2; Name; Text[50])
        {
            Caption = 'Name';
        }
        field(3; Indent; Integer)
        {
            Caption = 'Indentation';
        }
    }

    keys
    {
        key(PK; Number)
        {
        }
    }
}
```

The examples leave the **Indentation** field visible so you can enter its value. In a production page, you typically hide this layout field. For more detailed implementations, inspect the **Item Categories** and **Chart of Accounts** pages in the base application.

<!--
### Optional setup page

```al
page 50100 MyPage
{
    PageType = List;
    ApplicationArea = All;
    UsageCategory = Lists;
    Caption = 'Hierarchy Sample';
    SourceTable = MyTable;
    Editable = true;

    layout
    {
        area(Content)
        {
            repeater(Control1)
            {
                field(Number; Rec.Number)
                {
                    ApplicationArea = All;
                    Caption = 'Number';
                    ToolTip = 'Specifies the number that identifies the sample row.';
                }
                field(Name; Rec.Name)
                {
                    ApplicationArea = All;
                    Caption = 'Name';
                    ToolTip = 'Specifies the name of the sample row.';
                }
                field(Indent; Rec.Indent)
                {
                    ApplicationArea = All;
                    Caption = 'Indentation';
                    ToolTip = 'Specifies the indentation level of the sample row.';
                }
            }
        }
    }
}
```

Typically, you wouldn't display the **Indentation** field because it's only used for layout purposes.

In the client, run the page and add records to the table. Be sure to set the **Indentation** field.
-->
## Set up a fixed indented hierarchy

In a fixed hierarchy, child rows are always shown, as illustrated in the following figure.

:::image type="content" source="media/static-tree-2.png" alt-text="Diagram of a fixed hierarchy with child rows indented in the second column.":::

In the figure, indentation is applied to the second column. Configure two properties on the page's repeater: `IndentationColumn` and `IndentationControls`.

- The [IndentationColumn property](properties/devenv-indentationcolumn-property.md) determines which records get indented and by how much. Set it to an `Integer` field in the page's source table or to an `Integer` variable. The value determines the indentation level.

- The [IndentationControls property](properties/devenv-indentationcontrols-property.md) specifies which column gets indented. For the web client, specify one column. The property accepts a comma-separated list, but multiple controls can produce an unexpected layout.

### Fixed hierarchy example

This example uses the value of the `Indent` field to indent records in the **Name** column. Set `IndentationColumn` and `IndentationControls` on the repeater.

<!--
```al
repeater(Control1)
{
    IndentationColumn = Rec.Indent;
    IndentationControls = Name;
    ...
}

```

The code indents each record based on the value of the Indent field.

-->
```al
page 50100 MyPage
{
    PageType = List;
    ApplicationArea = All;
    UsageCategory = Lists;
    Caption = 'Hierarchy Sample';
    SourceTable = MyTable;
    Editable = true;

    layout
    {
        area(Content)
        {
            repeater(Control1)
            {
                IndentationColumn = Rec.Indent;
                // IndentationColumn = IndentVariable;
                IndentationControls = Name;

                field(Number; Rec.Number)
                {
                    ApplicationArea = All;
                    Caption = 'Number';
                    ToolTip = 'Specifies the number that identifies the sample row.';
                }
                field(Name; Rec.Name)
                {
                    ApplicationArea = All;
                    Caption = 'Name';
                    ToolTip = 'Specifies the name of the sample row.';
                }
                field(Indent; Rec.Indent)
                {
                    ApplicationArea = All;
                    Caption = 'Indentation';
                    ToolTip = 'Specifies the indentation level of the sample row.';
                }
            }
        }
    }

    // trigger OnAfterGetRecord()
    // begin
    //     IndentVariable := Rec.Indent;
    // end;
    //
    // var
    //     IndentVariable: Integer;
}
```

To use a variable instead of the table field, replace the active `IndentationColumn` line with the commented alternative. Uncomment the `OnAfterGetRecord` trigger and the `IndentVariable` declaration.

Learn more about a fixed hierarchy implementation in [Chart of Accounts](https://businesscentral.dynamics.com/?page=16), a page in the base application. The link requires sign-in to Business Central online.


## Set up a collapsible indented hierarchy

In a collapsible hierarchy, users can collapse and expand parent rows to show and hide child records.

:::image type="content" source="media/collapsible-tree.png" alt-text="Diagram of a collapsible hierarchy with controls to expand and collapse parent rows.":::

A collapsible hierarchy uses `IndentationColumn`, `ShowAsTree`, and optionally `TreeInitialState`.

- The [IndentationColumn property](properties/devenv-indentationcolumn-property.md) specifies an `Integer` field or variable that determines each record's indentation level.
- The [ShowAsTree property](properties/devenv-showastree-property.md) makes the hierarchy collapsible.
- The [TreeInitialState property](properties/devenv-treeinitialstate-property.md) specifies whether the list is collapsed or expanded when the page opens. This property is optional and requires runtime 5.0 or later.

Unlike a fixed hierarchy, a collapsible hierarchy indents the leftmost visible column in the repeater and ignores `IndentationControls`. If users personalize the page by moving another column first, the moved column is indented instead.

### Collapsible hierarchy example

This example uses `Indent` to indent records in the **Number** column. Users can collapse parent rows. Replace the fixed page definition with this version, which sets `IndentationColumn`, `ShowAsTree`, and `TreeInitialState` on the repeater.

<!--
```al
repeater(Control1)
{
    IndentationColumn = Rec.Indent;
    ShowAsTree = true;
    TreeInitialState = CollapseAll;

   ...
}

```
-->
```al
page 50100 MyPage
{
    PageType = List;
    ApplicationArea = All;
    UsageCategory = Lists;
    Caption = 'Hierarchy Sample';
    SourceTable = MyTable;
    Editable = true;

    layout
    {
        area(Content)
        {
            repeater(Control1)
            {
                IndentationColumn = Rec.Indent;
                // IndentationColumn = IndentVariable;
                ShowAsTree = true;
                TreeInitialState = CollapseAll;

                field(Number; Rec.Number)
                {
                    ApplicationArea = All;
                    Caption = 'Number';
                    ToolTip = 'Specifies the number that identifies the sample row.';
                }
                field(Name; Rec.Name)
                {
                    ApplicationArea = All;
                    Caption = 'Name';
                    ToolTip = 'Specifies the name of the sample row.';
                }
                field(Indent; Rec.Indent)
                {
                    ApplicationArea = All;
                    Caption = 'Indentation';
                    ToolTip = 'Specifies the indentation level of the sample row.';
                }
            }
        }
    }

    // trigger OnAfterGetRecord()
    // begin
    //     IndentVariable := Rec.Indent;
    // end;

    // var
    //     IndentVariable: Integer;
}
```

The same variable alternative works here. Replace the active `IndentationColumn` line with the commented alternative, and uncomment the trigger and variable declaration.

Learn more about a collapsible hierarchy implementation in [Assisted Setup](https://businesscentral.dynamics.com/?page=1801), a page in the base application. The link requires sign-in to Business Central online.

### Personalize the initial tree state

Users can override `TreeInitialState` by expanding or collapsing all rows with the control in the first column's header or the upper-left corner of the repeater. The client remembers this preference until the user clears personalization for the page.

## Design and behavior considerations

When using an indented hierarchy, consider the following behavior:

- Indented hierarchies don't support sorting by repeater columns or displaying the list as tiles.
- Right-aligned data, such as `Integer` values, doesn't appear indented.
- Indentation communicates structure without changing the table's records. It doesn't enforce parent-child relationships. Implement any relationship logic that your records need. For example, deleting a parent record doesn't automatically delete its child records.
- Indentation doesn't automatically style parent records differently from child records. Use style expressions to add emphasis, such as bold values on parent rows. Learn more about styling in [StyleExpr property](properties/devenv-styleexpr-property.md).

> [!NOTE]
> Test large hierarchies carefully, especially those with more than 1,000 nested rows under a root row. Large branches can reduce responsiveness in the web client. This is performance guidance, not a hard row limit.

## Related information

[IndentationColumn property](properties/devenv-indentationcolumn-property.md)  
[IndentationControls property](properties/devenv-indentationcontrols-property.md)  
[ShowAsTree property](properties/devenv-showastree-property.md)  
[TreeInitialState property](properties/devenv-treeinitialstate-property.md)  
[Page and page extension properties](properties/devenv-page-property-overview.md)  
