---
title: "ObsoleteState property"
description: "Marks whether the object will be deprecated."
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
# ObsoleteState Property
> **Version**: _Available or changed with runtime version 10.0._

Marks whether the object will be deprecated.

## Applies to
-   Page Action Ref
-   Page Custom Action
-   Page File Upload Action
-   Report Layout
-   Page User Control
-   Table
-   Table field
-   Table key
-   Codeunit
-   Enum Type
-   Enum Value
-   Page Action
-   Page Action Group
-   Page Action Separator
-   Page Part
-   Page System Part
-   Page Chart Part
-   Page Group
-   Page Label
-   Query
-   Query Column
-   Query Filter
-   Report
-   Report Data Item
-   Report Column
-   Request Page
-   Xml Port
-   Page Field
-   Page Action Area
-   Page Area
-   Page
-   Page View
-   Profile
-   Interface
-   Control Add In
-   Permission Set
-   Field Group

## Property value

|Value|Available or changed with|Description|
|-----------|-----------|---------------------------------------|
|**No**|runtime version 10.0|Not obsolete. This is the normal/default setting.|
|**Pending**|runtime version 10.0|Will become obsolete in a future version.|

[//]: # (IMPORTANT: END>DO_NOT_EDIT)


## Syntax

```AL
ObsoleteState = Pending;
```

## Remarks

> [!NOTE]
> The list of available options depends on the element, you're working with. For some elements, the options may be more limited, for other elements you have a wider range of options. The full list of options is: `Moved`, `No`, `Pending`, `PendingMove`, and `Removed`. Some of these settings are used when [moving tables and fields between extensions](../devenv-move-table-fields-between-extensions.md).

By coding against this property, you can use this property as a way to communicate through code to other developers which objects and elements will become obsolete over time and those which are already obsolete, enabling them to adjust their application code accordingly.

> [!NOTE]  
> For all elements, except for **Tables**, **Table fields**, and **Table keys**, setting `ObsoleteState = Removed` will throw [Compiler Error AL0169](../diagnostics/diagnostic-al169.md) because after an appropriate warning state of `Pending`, these elements can be deleted.

> [!NOTE]  
> When developing using [!INCLUDE[nav_dev_long_md](../includes/nav_dev_long_md.md)] (C/SIDE), you do not get warnings or errors when you compile objects that reference table objects, fields, or keys that are marked as **Pending** or **Removed**. **ObsoleteState** property is only detected by the AL compiler, which will return warnings for references to elements marked as **Pending** and errors for references to elements marked as **Removed**.

Learn more about obsoletion in [Obsolete objects, methods, and symbols in AL](../devenv-obsolete-objects.md).

## Related information

[ObsoleteReason Property](devenv-obsoletereason-property.md)  
[Properties](devenv-properties.md)  
[Upgrade Codeunits](../devenv-methodtype-property-upgrade-codeunits.md)  
[Obsolete Attribute](../attributes/devenv-obsolete-attribute.md)  