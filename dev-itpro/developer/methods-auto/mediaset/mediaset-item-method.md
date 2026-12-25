---
title: "MediaSet.Item(Integer) Method"
description: "Gets the unique identifier (GUID) of a media object that is assigned to a MediaSet on a record."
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
# MediaSet.Item(Integer) Method
> **Version**: _Available or changed with runtime version 1.0._

Gets the unique identifier (GUID) of a media object that is assigned to a MediaSet on a record.


## Syntax
```AL
MediaId :=   MediaSet.Item(Index: Integer)
```
## Parameters
*MediaSet*  
&emsp;Type: [MediaSet](mediaset-data-type.md)  
An instance of the [MediaSet](mediaset-data-type.md) data type.  

*Index*  
&emsp;Type: [Integer](../integer/integer-data-type.md)  
Specifies the index number that is assigned to the media object in the MediaSet.  


## Return Value
*MediaId*  
&emsp;Type: [Guid](../guid/guid-data-type.md)  
The unique identifier (GUID) of the media object.


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

The index of the first media object in the MediaSet is 1. Learn more in [Indexing of media objects in a media set](../../devenv-working-with-media-on-records.md#Indexing). An error occurs if *Index* is 0 or greater than the number of media objects in the MediaSet. To get this number, use the [Count method](mediaset-count-method.md).


## Example  
For an example of using the Item method, see this [example](../../methods-auto/mediaset/mediaset-insert-method.md).

## Related information
[MediaSet Data Type](mediaset-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)