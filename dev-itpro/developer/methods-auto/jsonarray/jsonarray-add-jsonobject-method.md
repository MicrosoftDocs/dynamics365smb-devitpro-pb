---
title: "JsonArray.Add(JsonObject) Method"
description: "Adds a new value at the end of the JsonArray."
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
# JsonArray.Add(JsonObject) Method
> **Version**: _Available or changed with runtime version 1.0._

Adds a new value at the end of the JsonArray.


## Syntax
```AL
 JsonArray.Add(Value: JsonObject)
```
## Parameters
*JsonArray*  
&emsp;Type: [JsonArray](jsonarray-data-type.md)  
An instance of the [JsonArray](jsonarray-data-type.md) data type.  

*Value*  
&emsp;Type: [JsonObject](../jsonobject/jsonobject-data-type.md)  
  



[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

A JSON object that isn't inside another JSON object or array yet is added by reference, and a later `Add` to the same object also shows in the container. If it's already inside one, a copy is added, and later changes don't reach the copy.

## Related information
[JsonArray Data Type](jsonarray-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)