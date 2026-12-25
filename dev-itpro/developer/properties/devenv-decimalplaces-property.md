---
title: "DecimalPlaces property"
description: "Sets display and storage requirements for the Decimal Data Type."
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
# DecimalPlaces Property
> **Version**: _Available or changed with runtime version 1.0._

Sets display and storage requirements for the Decimal Data Type.

## Applies to
-   Table field
-   Page Field
-   Report Column

[//]: # (IMPORTANT: END>DO_NOT_EDIT)


## Property Value  

You can enter minimum, maximum, or both values for the number of decimal places, as shown in the following examples.  
  
|Value|Description|  
|-----------|---------------------------------------|  
|**1**|A minimum of 1 and a maximum of 1 decimal place.|  
|**1:4**|A minimum of 1 and a maximum of 4 decimal places.|  
|**2:**|At least 2 decimal places.|  
|**:2**|No more than 2 decimal places.|  


> [!NOTE]
> The maximum number of decimal places that can be specified is 18. If you set a maximum number of decimal places greater than 18, the digits following the 18th decimal place will be ignored.

## Syntax

```AL
DecimalPlaces = 0 : 5;
```
  
## Remarks

Use this property to set the minimum and maximum number of decimal places that are shown for a decimal value. The setting is also evaluated during validation when a user enters a value in a page field.

The property doesn't round a value that AL code assigns to a table field, sets through a `var` parameter, or writes with the [Validate method](../methods-auto/record/record-validate-method.md). In these cases, the decimal places that aren't shown are still stored. If code assigns a value to a decimal field that doesn't set this property, the value isn't limited to two decimal places either: the database stores up to 20 decimal places.

For example, a table field has `DecimalPlaces = 3 : 3`. If code assigns 1.23456 to the field, the `Format` method returns 1.235, but the field still contains 1.23456.

To store a rounded value from code, use the [Round method](../methods-auto/system/system-round-method.md) before you write the value to the field.
  
When you create a new field of [Decimal Data Type](../methods-auto/library.md), the value is automatically formatted as a currency. If your decimal field does not contain a currency value, then you can use this property to determine the number of decimal places that appear on the screen. For example, in the G/L Entry table, the DecimalPlaces property of field 42, Quantity, is set to 0:5. The minimum number of decimal places that you can enter is 0 and the maximum is 5. 

For more information about formatting decimal values, see [Formatting Decimal Values in Fields](../devenv-format-field-data.md).
  
## Related information

[Decimal Data Type](../methods-auto/library.md)