---
title: "HttpRequestMessage.Method([Text]) Method"
description: "Gets or sets the method type as defined in the HTTP standard."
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
# HttpRequestMessage.Method([Text]) Method
> **Version**: _Available or changed with runtime version 1.0._

Gets or sets the method type as defined in the HTTP standard.


## Syntax
```AL
[CurrentMethod := ]  HttpRequestMessage.Method([NewMethod: Text])
```
> [!NOTE]
> This method can be invoked using property access syntax.
## Parameters
*HttpRequestMessage*  
&emsp;Type: [HttpRequestMessage](httprequestmessage-data-type.md)  
An instance of the [HttpRequestMessage](httprequestmessage-data-type.md) data type.  

*[Optional] NewMethod*  
&emsp;Type: [Text](../text/text-data-type.md)  
The HTTP method used by the request message.  


## Return Value
*[Optional] CurrentMethod*  
&emsp;Type: [Text](../text/text-data-type.md)  
The HTTP method used by the request message. The default is the GET method.


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks

The method returns the name as you set it, including its casing. Besides DELETE, GET, POST, PATCH, and PUT, you can also set HEAD and OPTIONS without an error.

## Related information
[HttpRequestMessage Data Type](httprequestmessage-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)