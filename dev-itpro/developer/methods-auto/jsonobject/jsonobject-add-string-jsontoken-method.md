---
title: "JsonObject.Add(Text, JsonToken) Method"
description: "Adds a new property to a JsonObject."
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
# JsonObject.Add(Text, JsonToken) Method
> **Version**: _Available or changed with runtime version 1.0._

Adds a new property to a JsonObject.


## Syntax
```AL
[Ok := ]  JsonObject.Add(Key: Text, Value: JsonToken)
```
## Parameters
*JsonObject*  
&emsp;Type: [JsonObject](jsonobject-data-type.md)  
An instance of the [JsonObject](jsonobject-data-type.md) data type.  

*Key*  
&emsp;Type: [Text](../text/text-data-type.md)  
  

*Value*  
&emsp;Type: [JsonToken](../jsontoken/jsontoken-data-type.md)  
  


## Return Value
*[Optional] Ok*  
&emsp;Type: [Boolean](../boolean/boolean-data-type.md)  
**true** if the operation was successful; otherwise **false**. If you omit this optional return value and the operation does not execute successfully, a runtime error will occur.  


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks
The operation will fail if the object already contains a property with the given key.

A JSON object that isn't inside another JSON object or array yet is added by reference, and a later `Add` to the same object also shows in the container. If it's already inside one, a copy is added, and later changes don't reach the copy.

## Related information
[JsonObject Data Type](jsonobject-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)