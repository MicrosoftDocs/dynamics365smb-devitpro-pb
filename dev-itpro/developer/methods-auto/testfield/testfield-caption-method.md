---
title: "TestField.Caption() Method"
description: "Gets the current caption of the field as a String."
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
# TestField.Caption() Method
> **Version**: _Available or changed with runtime version 1.0._

Gets the current caption of the field as a String.


## Syntax
```AL
Result :=   TestField.Caption()
```
> [!NOTE]
> This method can be invoked using property access syntax.
## Parameters
*TestField*  
&emsp;Type: [TestField](testfield-data-type.md)  
An instance of the [TestField](testfield-data-type.md) data type.  

## Return Value
*Result*  
&emsp;Type: [Text](../text/text-data-type.md)  
The current caption of the field as a String.


[//]: # (IMPORTANT: END>DO_NOT_EDIT)

## Remarks  
Caption returns the caption of a page field. The caption comes from the [CaptionClass property](../../properties/devenv-captionclass-property.md), or from the [Caption property](../../properties/devenv-caption-property.md) or [CaptionML property](../../properties/devenv-captionml-property.md) and translation files.  
  
If a page field shows a field of the source table and has none of these, the caption comes from the same properties and the translation files of the table field. If the table field is defined in AL and has none of these either, the method returns the name of the table field. If a page field shows a variable and has none of these, the method returns the name of the page field. This means that Caption is enabled for multilanguage functionality.  
  
This method is similar to the [FieldCaption Method \(Record\)](../record/record-fieldcaption-method.md) method.  
  
## Example  
 The following example opens table 18 \(Customer\) as a RecordRef variable that is named CustomerRecref. The code uses the [Field Method \(RecordRef\)](../recordref/recordref-field-method.md) to loop through field 1 through 9 and creates a FieldRef variable that is named MyFieldRef. For each field, the Caption method retrieves the caption of the field, stores it in the varCaption variable and displays it in a message box.

```al
var
    CustomerRecRef: RecordRef;
    MyFieldRef: FieldRef;
    varCaption: Text;
    i: Integer;
    Text000: Label 'The caption for field %1 is "%2".';
begin
    CustomerRecref.Open(18);  
    for i := 1 to 9 do begin  
      MyFieldRef := CustomerRecref.Field(i);  
      varCaption := MyFieldRef.Caption;  
      Message(Text000, i, varCaption);  
    end;  
    CustomerRecref.Close;  
end;
```  
  

## Related information
[TestField Data Type](testfield-data-type.md)  
[Get Started with AL](../../devenv-get-started.md)  
[Developing Extensions](../../devenv-dev-overview.md)