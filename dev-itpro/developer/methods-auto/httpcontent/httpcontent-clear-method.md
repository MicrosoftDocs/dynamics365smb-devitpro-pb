---
title: "HttpContent.Clear() Method"
description: "Sets the HttpContent object to a default value."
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
# HttpContent.Clear() Method
> **Version**: _Available or changed with runtime version 1.0._

Sets the HttpContent object to a default value. The content contains an empty string and empty headers.


## Syntax
```AL
 HttpContent.Clear()
```
## Parameters
*HttpContent*  
&emsp;Type: [HttpContent](httpcontent-data-type.md)  
An instance of the [HttpContent](httpcontent-data-type.md) data type.  


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

After `Clear`, the content has only a `Content-Type` header with the value `text/plain; charset=utf-8`. An `HttpHeaders` variable that you filled with `GetHeaders` before `Clear` still holds the old headers.

## Related information
[HttpContent Data Type](httpcontent-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)