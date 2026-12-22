---
title: "Translations Overview for Business Central Apps"
description: "Understand how Business Central combines translations from apps and extensions, resolves caption overrides, and selects language fallbacks."
ms.date: 06/15/2021
ms.topic: overview
author: SusanneWindfeldPedersen
ai-usage: ai-assisted
---

# Translations overview

Translate your [!INCLUDE[prod_short](../includes/prod_short.md)] app to meet the language needs of your users. The translations that users see depend on how apps and extensions contribute captions and which language fallback applies.

In [!INCLUDE[prod_short](../includes/prod_short.md)], app translations use XLIFF files, a standard format for computer-based translation. Learn more about these files in [Working with translation files](devenv-work-with-translation-files.md).

## The life of a caption

Several sources can provide caption text:

1. Page name, used as a fallback
2. Page caption
3. Page extension caption
4. Translations supplied by an app
5. Page customizations associated with a profile, including tenant profile configuration

This list isn't an unconditional overwrite order. [!INCLUDE[prod_short](../includes/prod_short.md)] applies page extension and profile customization metadata, then merges app translations when it builds page metadata. For an existing control, a caption modification preserves the control's translation key. An app translation for that key and culture can replace the modified caption.

> [!NOTE]
> Profile customizations supplied by AL apps and changes saved through tenant profile configuration are separate sources of customization metadata. Among configuration deltas, tenant profile configuration is applied after the profile's app customizations. This doesn't prevent an app translation from replacing an existing control's caption during the subsequent language merge.

## Translations in the same layer

To make one translation app override another, declare a dependency on the other app in the `app.json` file of the app whose translation should be applied last. For a matching translation key and culture, the dependent app's translation is applied after the translation from its dependency.

For example, to change text from Translation app XYZ, create another translation app. In the new app's `app.json` file, specify a dependency on Translation app XYZ. The new app's translation then overrides the original translation for the same key and culture.

The following example shows the dependency section, not a complete app manifest. Replace the sample dependency values with the values for your translation app.

```json
{
  "dependencies": [
    {
      "id": "00001111-aaaa-2222-bbbb-3333cccc4444",
      "name": "Translation app XYZ",
      "publisher": "Default publisher",
      "version": "1.0.0.0"
    }
  ]
}
```

Learn more about app manifests in [JSON files](devenv-json-files.md).

## Translations in different layers

Extensions and translation apps can introduce more translation layers. Translations are collected by key and culture before a language fallback is selected. A later translation replaces only the matching culture. It doesn't remove translations for other cultures.

The following example applies a base object, an extension, and a language app in that order. The language app replaces the `en-US` and `es-ES` translations. The extension's `es-MX` translation and the base object's `en-GB` translation remain.

:::image type="content" source="../media/Translation_1.png" alt-text="Three translation layers combine four cultures, replacing only cultures supplied by a later layer." lightbox="../media/Translation_1.png":::

## Picking the language to display

After translations are collected, the language selection depends on the caption or text category. The following definitions distinguish the language settings used in that selection.

*Local language*

For page and control captions, this term refers to the session display language that localizes page metadata. Users select their language in **My Settings**. For enum value captions and text constants evaluated in AL, the requested language is the current local language in the AL session. A local language scope, such as a report language, can differ from the global language. Without a local language scope, the AL local language is the global language.

*Global language*

The AL session language that `GlobalLanguage` returns or changes. It normally matches the user's language. It is separate from the region used for formatting. Page metadata doesn't perform an additional lookup in the global language after the fallback steps for the page language.

*Default language*

For [!INCLUDE[prod_short](../includes/prod_short.md)] on-premises, the `DefaultLanguage` server setting defines the environment's default language. For [!INCLUDE[prod_short](../includes/prod_short.md)] online, it's set to the same language that you select when signing up for [!INCLUDE[prod_short](../includes/prod_short.md)].

*Primary language*

[!INCLUDE[prod_short](../includes/prod_short.md)] maps a language ID to its primary Windows language ID. For example, Spanish in Mexico, `es-MX` with language ID 2058, maps to Spanish in Spain with traditional sort, `es-ES` with language ID 1034. This mapping differs from the neutral `es` parent returned by .NET culture-parent lookup.

*Field caption*

If a page control bound to a table field has no resolved caption of its own, [!INCLUDE[prod_short](../includes/prod_short.md)] uses the resolved caption of the table field. If no caption is available, the control can fall back to its name. Controls that explicitly hide their caption can remain blank.

The following illustration shows the earlier fallback model. Its fallbacks to the environment's default language or a name don't apply to every current category. Use the table after the illustration for the current selection order.

:::image type="content" source="../media/Translations_2.png" alt-text="Earlier language fallback diagram for page captions, control captions, enum captions, and text constants." lightbox="../media/Translations_2.png":::

Read each column in numbered order. The first matching translation is used. For page and control captions, the requested language is the session display language used for page metadata. For enum value captions and text constants, it's the current local language in the AL session. Repeated language IDs don't add another distinct fallback.

|Step or fallback|Page caption|Control caption|Enum value caption|Text constant|
|---------------|------------|---------------|------------------|-------------|
|Requested language|1|1|1|1|
|Primary requested language|2|2|2|2|
|Global language|Not used|Not used|3|3|
|Primary global language|Not used|Not used|4|5|
|Environment default language|Not used|Not used|Not used|Not used|
|English in the United States, `en-US`|3|3|5*|4|
|Resolved caption of the table field|Not used|4, if bound|Not used|Not used|
|Name|4|5|6, enum value name|Not used|
|First declared non-comment text|Not used|Not used|Not used|6|

The table shows static caption and text selection. Dynamic captions and controls with hidden captions have additional behavior. For a control without a bound table field, skip the step that resolves the caption of that field.

The enum column describes captions of enum values, not the enum object's own caption or every caption API. For example, if no translation matches the local or primary local language but the global language has a matching caption, enum value lookup uses that caption.

A text constant doesn't fall back to its variable name. If no language matches, it uses its first declared non-comment text, or an empty string if no such text exists. In the current implementation, English in the United States is checked before the primary global language for text constants.

> [!NOTE]
> The English fallback marked with an asterisk was introduced for enum value formatting in [!INCLUDE[prod_short](../includes/prod_short.md)] version 18.3. The table shows the current fallback order.

## Related information

[Working with translation files](devenv-work-with-translation-files.md)  
[CaptionML property](properties/devenv-captionml-property.md)  
