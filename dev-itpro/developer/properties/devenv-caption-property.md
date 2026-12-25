---
title: "Caption property"
description: "Sets the string that is used to identify a control or other object in the user interface."
ms.author: solsen
ms.date: 12/25/2026
ms.topic: reference
author: SusanneWindfeldPedersen
ms.reviewer: solsen
ai-usage: ai-assisted
---
[//]: # (START>DO_NOT_EDIT)
[//]: # (IMPORTANT:Do not edit any of the content between here and the END>DO_NOT_EDIT.)
[//]: # (Any modifications should be made in the .xml files in the ModernDev repo.)
# Caption Property
> **Version**: _Available or changed with runtime version 1.0._

Sets the string that is used to identify a control or other object in the user interface.

## Applies to
-   Table
-   Table field
-   Page Field
-   Field Group
-   Page
-   Request Page
-   Page Label
-   Page Group
-   Page Part
-   Page System Part
-   Page Action
-   Page Action Separator
-   Page Action Group
-   Xml Port
-   Report
-   Query
-   Query Column
-   Query Filter
-   Enum Value
-   Page Custom Action
-   Page System Action
-   Page File Upload Action
-   Page View
-   Page Analysis View
-   Report Column
-   Report Layout
-   Profile
-   Enum Type
-   Permission Set

[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Parameters
The property has three optional parameters; `Locked`, `Comment`, and `MaxLength`.

*Locked*  
&emsp;Type: [Boolean](../methods-auto/boolean/boolean-data-type.md)  
If `true` the Caption is locked and should not be translated.  

*Comment*  
&emsp;Type: [Text](../methods-auto/text/text-data-type.md)  
Descriptive text for the Caption, for example, with regards to translation.

*MaxLength*  
&emsp;Type: [Integer](../methods-auto/integer/integer-data-type.md)  
Sets the maximum length of the specific Caption.

## Syntax
```AL
Caption = 'Name';
```

Or, with parameters:

```AL
Caption = 'Name', Locked = true, Comment = 'Keep like this, do not translate.', MaxLength = 20;
```

## Remarks

A caption is the text used to show the identity of a control. For example, in the caption bar of a page or a label for another control.  

If a page field shows a Text, Option, Enum, or Decimal field of a global record variable for a different table than the page's source table, and the page field has no caption of its own, its caption is the name of the page field, not the caption of the table field. For a Text field, this happens even if the table field sets the **Caption** property.

> [!NOTE]  
> For query columns, when you run the query from Object Designer, the About This Query window that opens in the [!INCLUDE[rtc](../includes/rtc_md.md)] displays the value for the [Name Property](./devenv-properties.md) of the query column, not the Caption property or CaptionML Property.  

## Related information

[ShowCaption Property](devenv-showcaption-property.md)  
[Working with Translation Files](../devenv-work-with-translation-files.md)