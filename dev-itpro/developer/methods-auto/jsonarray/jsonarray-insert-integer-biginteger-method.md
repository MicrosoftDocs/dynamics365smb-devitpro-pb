---
title: "JsonArray.Insert(Integer, BigInteger) Method"
description: "Inserts the value at the given index in the array while shifting all the values to the right by one position."
ms.author: solsen
ms.date: 12/23/2026
ms.topic: reference
author: SusanneWindfeldPedersen
ms.reviewer: solsen
ai-usage: ai-assisted
---
[//]: # (START>DO_NOT_EDIT)
[//]: # (IMPORTANT:Do not edit any of the content between here and the END>DO_NOT_EDIT.)
[//]: # (Any modifications should be made in the .xml files in the ModernDev repo.)
# JsonArray.Insert(Integer, BigInteger) Method
> **Version**: _Available or changed with runtime version 1.0._

Inserts the value at the given index in the array while shifting all the values to the right by one position.


## Syntax
```AL
[Ok := ]  JsonArray.Insert(Index: Integer, Value: BigInteger)
```
## Parameters
*JsonArray*  
&emsp;Type: [JsonArray](jsonarray-data-type.md)  
An instance of the [JsonArray](jsonarray-data-type.md) data type.  

*Index*  
&emsp;Type: [Integer](../integer/integer-data-type.md)  
  

*Value*  
&emsp;Type: [BigInteger](../biginteger/biginteger-data-type.md)  
  


## Return Value
*[Optional] Ok*  
&emsp;Type: [Boolean](../boolean/boolean-data-type.md)  
**true** if the read was successful; otherwise, **false**. If you omit this optional return value and the operation does not execute successfully, a runtime error will occur.  


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

> [!NOTE]  
> The JsonArray is 0-based by design.

The operation fails if Index is smaller than 0 or greater than `JsonArray.Count`. An Index equal to `JsonArray.Count` appends the value at the end.

## Related information
[JsonArray Data Type](jsonarray-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)