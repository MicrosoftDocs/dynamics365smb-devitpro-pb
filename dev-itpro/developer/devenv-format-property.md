---
title: Formatting values, dates, and time
description: Learn how to format values, dates, and time in Business Central.
ms.date: 12/25/2026
ms.topic: concept-article
author: SusanneWindfeldPedersen
ms.reviewer: solsen
ms.author: solsen
ai-usage: ai-assisted
---

# Formatting values, dates, and time

The `Format` method in [!INCLUDE [prod_short](includes/prod_short.md)] sets the format of the source expression for various data types in AL.
  
## Remarks  

Set `Format` to a predefined format, or build your own format. Learn more in [Format method (Integer, Text)](methods-auto/system/system-format-joker-integer-string-method.md) and [Format method (Any [, Integer] [, Integer])](methods-auto/system/system-format-joker-integer-integer-method.md).

## Basic settings  

To choose a predefined format, use the syntax: `<Standard Format,*X*>`. The available values depend on the data type. Values 0, 1, and 2 have the following common meanings. Other values are shown in the standard format tables later in this article.  
  
|Value|Description|  
|-----|---------------------------------------|  
|0|Standard Display Format (the default for all data types)|  
|1|Standard Display Format 2 (edit)|  
|2|AL Code Constant Format|  
  
> [!NOTE]  
> You must enter the `<` and `>` angle brackets, such as `<Standard Format,2>`. 

## Building formats  

Use `Format` to create your own formats. Follow these rules to create a format:
  
- A format property consists of zero or more chars, fields, or attributes.  
- Fields and attributes are expressed by using an identifier enclosed in brackets `<>`.  
- Attributes must contain a comma `,` and a parameter after the identifier.  
- Fields can optionally take a comma `,` and a FieldLen.  
  
The following table shows the syntax.  
  
|Syntax|Values|  
|------|------|  
|FormatProperty :=|\[\<Char> &#124; \<Field> &#124; \<Attribute>\]|  
|\<Char> :=|character with ASCII value \[32..255\]|  
|\<Field> :=|'\<' \<FieldName> \[',' \<FieldLen>\] '>'<br /><br /> \[, \<Attribute>\]|  
|\<FieldName> :=|literal name of field \(format component\)|  
|\<FieldLen> :=|length of field \(0 or no entry means that the length is dynamic\)|  
|\<Attribute> :=|\['\<' \<AttributeName> ',' \<Char> '>'\]|  
|\<AttributeName> :=|\[Standard Format &#124; 1000Character &#124; Comma &#124; Overflow &#124; Filler Character &#124; Precision\]|  

### AttributeName values

|AttributeName value|Description|
|----------------|----------------------|
|Standard Format| The `Standard Format` attribute specifies the standard format that you want to use.|
|1000Character| The `1000Character` attribute specifies the character that separates groups of thousands in the integer part of the value. The `1000Character` attribute must be after the `Integer` or `Integer Thousand` field name and before the Decimals field name.|
|Comma| The `Comma` attribute specifies the character that separates the integer from the decimals. The `Comma` attribute must be after the `Decimals` field name.|
|Overflow| The `Overflow` attribute specifies the character that's used when the formatted result exceeds the field length.|
|Filler Character | The `Filler Character` indicates the character that's used to fill empty spaces.|
|Precision| The `Precision` attribute specifies the minimum and maximum number of decimal places.|

### FieldName values

The FieldName is a component that you can use to build a format expression. Depending on the data type in the field, you can choose the appropriate FieldName from this list.  
  
|Data type|FieldName values|  
|---------------|----------------------|  
|Decimal|Sign, Integer, Decimals, Integer Thousand|  
|Date|Day, Month, Month Text, Quarter, Year, Year4, Week, Week Year, Week Year4, Weekday, Weekday Text, Closing|  
|Time|Hours24, Hours12, Minutes, Seconds, Thousands, AM/PM, Second dec|  
|DateTime|Day, Month, Month Text, Quarter, Year, Year4, Week, Week Year, Week Year4, Weekday, Weekday Text, Hours24, Hours12, Minutes, Seconds, Thousands, AM/PM, Second dec **Note:**  "Second dec" specifies a fraction of a second, in decimal format.|  
|Integer, BigInteger|Sign, Integer, Integer Thousand|  
|Boolean|Text, Number|  
|Option|Text, Number|  
|Code|Text|  
|Char|Char/Number, Char, Number|  
|Text|Text|  
  
#### Example  

These examples demonstrate how to use `Format`:
  
- Choosing a standard format.  
  
     Use the Standard Format attribute to select one of the standard formats (these are listed at the end of this article).  
  
     For example, <Standard Format,5> selects Standard Format 5.  
  
- Using a standard format with an attribute.  
  
     <Precision,2:3><Standard Format,0> will use Standard Format 0 and will format the data with a minimum of 2 and a maximum of 3 decimal places. Learn more in [DecimalPlaces property](properties/devenv-decimalplaces-property.md). If you don't specify a precision, then the page uses the precision that is specified in the [DecimalPlaces property](properties/devenv-decimalplaces-property.md) of the corresponding field in the table.  
  
- Building a format.  
  
     You can create your own formats using Chars (which are displayed literally), Fields (to choose specific components of a value, for example the year-part of a date) and Attributes (for example to select which character to use as a filler).  
  
     For example, a field that's based on a source expression of the Date data type can use the following format string:  
  
     \<Weekday Text>, \<Month Text> \<Day>   
  
     This expression displays the date as **Monday, April 15**.  
  
    > [!NOTE]  
    > The settings that are specified under the Regional and Language Options in Windows determine how some separators are displayed. In the [!INCLUDE [prod_short](includes/prod_short.md)] client, you can specify a **Region** under **Settings**, this determines how thousand and decimal separators are displayed.
  
## Standard decimal formats

This table shows the standard Decimal formats with the regional setting of a European country/region.  
  
|**Europe Decimal**|**Format**|**Example**|  
|------------------------|----------------|-----------------|  
|\<Sign>\<Integer Thousand>\<Decimals>|0|-76.543,21|  
|\<Sign>\<Integer>\<Decimals>|1|-76543,21|  
|\<Sign>\<Integer>\<Decimals>\<Comma,.>|2|-76543.21|  
|\<Integer Thousand>\<Decimals>\<Sign,1>|3|76.543,21-|  
|\<Integer>\<Decimals>\<Sign,1>|4|76543,21-|  
|\<XML format>|9|-76543.21|  
  
The following table shows the standard Decimal formats with the regional setting of English \(US\).  
  
|**US Decimal**|**Format**|**Example**|  
|--------------------|----------------|-----------------|  
|\<Sign>\<Integer Thousand>\<Decimals>|0|-76,543.21|  
|\<Sign>\<Integer>\<Decimals>|1|-76543.21|  
|\<Sign>\<Integer>\<Decimals>|2|-76543.21|  
|\<Integer Thousand>\<Decimals>\<Sign,1>|3|76,543.21-|  
|\<Integer>\<Decimals>\<Sign,1>|4|76543.21-|  
|\<XML format>|9|-76543.21|  
  
## Standard date formats

The following table shows the standard Date formats with the regional setting of a European country/region.  
  
|**Europe Date**|**Format**|**Example**|  
|---------------------|----------------|-----------------|  
|\<Closing>\<Day,2>-\<Month,2>-\<Year>|0|05-04-21|  
|\<Closing>\<Day,2>-\<Month,2>-\<Year>|1|05-04-21|  
|\<Day,2>\<Month,2>\<Year>\<Closing>D|2|050421D|  
|\<Closing>\<Year>-\<Month,2>-\<Day,2>|3|21-04-05|  
|\<Closing>\<Day>. \<Month Text> \<Year4>|4|5. April 2021|  
|\<Closing>\<Day,2>\<Month,2>\<Year>|5|050421|  
|\<Closing>\<Year>\<Month,2>\<Day,2>|6|210405|  
|\<Day,2>\<Filler Character, >. \<Month Text,3> \<Year4>|7|5. Apr 2021|  
|\<XML format>|9|2021-04-05|  
  
The following table shows the standard Date formats with the regional setting of English \(US\).  
  
|**US Date**|**Format**|**Example**|  
|-----------------|----------------|-----------------|  
|\<Closing>\<Month,2>/\<Day,2>/\<Year>|0|04/05/21|  
|\<Closing>\<Month,2>/\<Day,2>/\<Year>|1|04/05/21|  
|\<Month,2>\<Day,2>\<Year>\<Closing>D|2|040521D|  
|\<Closing>\<Year>/\<Month,2>/\<Day,2>|3|21/04/05|  
|\<Month Text> \<Closing>\<Day>, \<Year4>|4|April 5, 2021|  
|\<Closing>\<Month,2>\<Day,2>\<Year>|5|040521|  
|\<Closing>\<Year>\<Month,2>\<Day,2>|6|210405|  
|\<Day,2>\<Filler Character, >. \<Month Text,3> \<Year4>|7|5. Apr 2021|  
|\<XML format>|9|2021-04-05|  
  
## Standard time formats

The following table shows the standard Time formats with the regional setting of a European country/region.  
  
|**Europe Time**|**Format**|**Example**|  
|---------------------|----------------|-----------------|  
|\<Hours24>.\<Minutes,2>.\<Seconds,2>|0|4.35.55|  
|\<Hours24>.\<Minutes,2>.\<Seconds,2>\<Second dec.>|1|4.35.55.553|  
|\<Hours24,2>\<Filler Character,0>\<Minutes,2>\<Seconds,2> \<Second dec.>\<Comma,.>T|2|043555.553T|  
|\<XML format>|9|04:35:55.553|  
  
The following table shows the standard Time formats with the regional setting of English \(US\).  
  
|**US Time**|**Format**|**Example**|  
|-----------------|----------------|-----------------|  
|\<Hours12,2>:\<Minutes,2>:\<Seconds,2> \<AM/PM>|0|4:35:55 AM|  
|\<Hours12,2>:\<Minutes,2>:\<Seconds,2>\<Second dec.> \<AM/PM>|1|4:35:55.553 AM|  
|\<Hours24,2>\<Filler Character,0>\<Minutes,2>\<Seconds,2>\<Second dec.>T|2|043555.553T|  
|\<XML format>|9|04:35:55.553|  

In the US time formats 0 and 1, the text starts with a space if the hour has only one digit.

## Standard dateTime formats

The following table shows the standard DateTime formats with the regional setting of a European country/region.  
  
|**Europe DateTime**|**Format**|**Example**|  
|-------------------------|----------------|-----------------|  
|\<Day,2>-\<Month,2>-\<Year> \<Hours24,2>.\<Minutes,2>|0|05-04-21 04:35|  
|\<Day,2>-\<Month,2>-\<Year> \<Hours24,2>.\<Minutes,2>.\<Seconds,2>\<Second dec>|1|05-04-21 04:35:55,553|  
|\<Day,2>-\<Month,2>-\<Year> \<Hours24,2>.\<Minutes,2>|2|05-04-21 04:35|  
|\<Day,2>-\<Month,2>-\<Year> \<Hours24,2>.\<Minutes,2>.\<Seconds,2>|3|05-04-21 04:35:55|  
|\<XML format> **Warning:**  A DateTime is stored in the database as Coordinated Universal Time \(UTC\). For example, on a computer in the \(UTC+01:00\) Brussels, Copenhagen, Madrid, Paris time zone, UTC is one hour earlier than local time on the computer and probably two hours earlier during summer time.|9|2021-04-05T03:35:55.553Z|  
  
The following table shows the standard DateTime formats with the regional setting of English \(US\).  
  
|**US DateTime**|**Format**|**Example**|  
|---------------------|----------------|-----------------|  
|\<Month,2>/\<Day,2>/\<Year> \<Hours12,2>:\<Minutes,2> \<AM/PM>|0|04/05/21 04:35 AM|  
|\<Month,2>/\<Day,2>/\<Year> \<Hours12,2>:\<Minutes,2>:\<Seconds,2>\<Second dec> \<AM/PM>|1|04/05/21 04:35:55.553 AM|  
|\<Month,2>/\<Day,2>/\<Year> \<Hours12,2>:\<Minutes,2> \<AM/PM>|2|04/05/21 04:35 AM|  
|\<Month,2>/\<Day,2>/\<Year> \<Hours12,2>:\<Minutes,2>:\<Seconds,2> \<AM/PM>|3|04/05/21 04:35:55 AM|  
|\<XML format> **Warning:**  A DateTime is stored in the database as Coordinated Universal Time \(UTC\). For example, on a computer in the \(UTC-08:00\) Pacific Time zone, UTC is eight hours later than local time on the computer.|9|2021-04-05T12:35:55.553Z|  

## Standard integer formats  

|**Integer and BigInteger**|**Format**|**Example**|  
|--------------------------------|----------------|-----------------|  
|\<Sign>\<Integer>|0|-567|  
|\<Sign>\<Integer>|1|-567|  
|\<Sign>\<Integer>|2|-567|  
|\<XML format>|9|-567|  

## Standard boolean formats  

|**Boolean**|**Format**|**Example**|  
|-----------------|----------------|-----------------|  
|\<Text>|0|Yes/No|  
|\<Text>|1|Yes/No|  
|\<Number>|2|1/0|  
|\<XML format>|9|true/false|  

The examples for formats 0 and 1 are for English. The text depends on the language, for example `Nein` for `false` in German. To get `true` or `false` independent of the language, use format 9.

## Standard GUID formats  

|**GUID**|**Format**|**Example**|  
|----------------|----------------|-----------------|  
|{<4byte>-<2byte>-<2byte>-<2byte>-<6byte>}|0|{EA48A3E0-48E0-4AB7-B1A1-E3EA85BF1B75}|  
|{<4byte>-<2byte>-<2byte>-<2byte>-<6byte>}|1|{EA48A3E0-48E0-4AB7-B1A1-E3EA85BF1B75}|  
|{<4byte>-<2byte>-<2byte>-<2byte>-<6byte>}|2|{EA48A3E0-48E0-4AB7-B1A1-E3EA85BF1B75}|  
|<16byte>|3|EA48A3E048E04AB7B1A1E3EA85BF1B75|  
|<4byte>-<2byte>-<2byte>-<2byte>-<6byte>|4|EA48A3E0-48E0-4AB7-B1A1-E3EA85BF1B75|  
|(<4byte>-<2byte>-<2byte>-<2byte>-<6byte>)|5|(EA48A3E0-48E0-4AB7-B1A1-E3EA85BF1B75)|  
|{0X<4byte>,0X<2byte>,0X<2byte>,{0X<1byte>,0X<1byte>,0X<1byte>,0X<1byte>,<br/>0X<1byte>,0X<1byte>,0X<1byte>,0X<1byte>}}|6|{0XEA48A3E0,0X48E0,0X4AB7,{0XB1,0XA1,0XE3,0XEA,0X85,0XBF,0X1B,0X75}}|  
|\<XML format>|9|{EA48A3E0-48E0-4AB7-B1A1-E3EA85BF1B75}|  

## Standard enum formats  

|**Enum value**|**Format**|**Example**|  
|----------------|----------------|-----------------|  
|\<Text>|0|Bronze|  
|\<Text>|1|Bronze|  
|\<Number>|2|1|  
|\<XML format>|9|1|  

## Standard option formats

|**Option**|**Format**|**Example**|  
|----------|----------|-----------------|  
|\<Text>|0|Blue|  
|\<Text>|1|Blue|  
|\<Number>|2|1|  
|\<XML format>|9|1|  

## Standard XML and string formats

Standard format `9` is used to display the data in the standard XML formats.  
  
For Chars, all formats should resemble the following: <Char/Number>.  
  
For Text and Code, all formats should resemble the following: \<Text>.  
  
## Related information

[AutoFormatType property](properties/devenv-autoformattype-property.md)  
[AutoFormatExpression property](properties/devenv-autoformatexpression-property.md)  
[FormatEvaluate property](properties/devenv-formatevaluate-property.md)  
[DecimalPlaces property](properties/devenv-decimalplaces-property.md)  
[About dates in Business Central](devenv-about-dates.md)
