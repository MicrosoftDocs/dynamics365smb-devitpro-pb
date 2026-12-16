---
title: "SecretText.IsEmpty() Method"
description: "Returns a value indicating whether the secret text does not contain any content."
ms.author: solsen
ms.date: 10/01/2026
ms.topic: reference
author: SusanneWindfeldPedersen
ms.reviewer: solsen
---
[//]: # (START>DO_NOT_EDIT)
[//]: # (IMPORTANT:Do not edit any of the content between here and the END>DO_NOT_EDIT.)
[//]: # (Any modifications should be made in the .xml files in the ModernDev repo.)
# SecretText.IsEmpty() Method
> **Version**: _Available or changed with runtime version 12.0._

Returns a value indicating whether the secret text does not contain any content.


## Syntax
```AL
Ok :=   SecretText.IsEmpty()
```
> [!NOTE]
> This method can be invoked without specifying the data type name.
## Parameters
*SecretText*  
&emsp;Type: [SecretText](secrettext-data-type.md)  
An instance of the [SecretText](secrettext-data-type.md) data type.  

## Return Value
*Ok*  
&emsp;Type: [Boolean](../boolean/boolean-data-type.md)  
**true** if the secret text does not contain any content, otherwise **false**.


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Example

The following example checks whether an API key contains a value before continuing with an API request.

```AL
procedure ValidateApiKey(ApiKey: SecretText)
begin
    if ApiKey.IsEmpty() then
        Error('API key is not configured.');

    // Continue with the API request when the API key is available.
end;
```

In this example, `IsEmpty()` returns `true` when the API key contains no content and `false` when it contains content. The error is raised when the API key is empty. Otherwise, execution continues.

This method only checks whether the SecretText variable contains content. It does not validate whether the API key is correct or accepted by the external API.

## Related information
[SecretText Data Type](secrettext-data-type.md)  
[Getting Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)
