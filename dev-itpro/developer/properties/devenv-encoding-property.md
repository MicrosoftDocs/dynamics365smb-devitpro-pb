---
title: "Encoding property"
description: "Sets a value that specifies which system is applied to the XmlPort for character encoding."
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
# Encoding Property
> **Version**: _Available or changed with runtime version 1.0._

Sets a value that specifies which system is applied to the XmlPort for character encoding.

## Applies to
-   Xml Port

## Property value

|Value|Available or changed with|Description|
|-----------|-----------|---------------------------------------|
|**UTF8**|runtime version 1.0|Use UTF-8 encoding with BOM (Byte Order Mark).|
|**UTF16**|runtime version 1.0|Use UTF-16 encoding. This is the default value for an XmlPort with `Format = Xml`.|
|**ISO88592**|runtime version 1.0|Use ISO88592 encoding.|

[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Syntax

```AL
Encoding = UTF16;
```
  
## Remarks  

The three options available for this property are UTF8, UTF16, and ISO88592. UTF16 is the default setting for an XmlPort with `Format = Xml`. To write UTF-8, set `Encoding = UTF8`. Information about the encoding system used is inserted into the header of the XML document.
  
## Related information  

[Properties](devenv-properties.md)