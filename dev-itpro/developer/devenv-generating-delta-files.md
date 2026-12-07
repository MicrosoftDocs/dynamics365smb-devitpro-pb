---
title: "Generate Legacy Delta Files for C/AL Conversion"
description: "Generate legacy C/AL delta files with Compare-NAVApplicationObject and ExportToNewSyntax for Txt2Al conversion. Review version limits and command parameters."
author: SusanneWindfeldPedersen
ms.date: 12/04/2026
ms.topic: concept-article
ms.author: solsen
ms.reviewer: solsen
ai-usage: ai-assisted
---

# Generating delta files

> [!IMPORTANT]
> This article describes the legacy C/AL-to-AL conversion workflow for application objects exported from the Dynamics NAV or Business Central version 14 development environment. It uses the `Microsoft.Dynamics.Nav.Model.Tools` PowerShell module and the historical Txt2Al converter. It isn't the workflow for creating new AL extensions.
>
> Txt2Al is no longer available starting with Business Central 2022 release wave 2, version 21. Learn more about historical conversion with version 14 tools in [The Txt2Al conversion tool](devenv-txt2al-tool.md). For new extensions, develop directly in AL with Visual Studio Code and the AL Language extension. Learn more about that workflow in [Get started with AL](devenv-get-started.md).

In the legacy workflow, use `Compare-NAVApplicationObject` to compare two versions of application objects exported as text and generate `.delta` files that describe their differences. Learn more about the command in [Compare-NAVApplicationObject](/powershell/module/microsoft.dynamics.nav.model.tools/compare-navapplicationobject).

The `-ExportToNewSyntax` switch includes additional placement information that Txt2Al needs to generate the structure and layout of extension objects. Generate conversion deltas with this switch; the converter can reject deltas created without it.

Converting a delta file provides a starting point for an AL extension. Review and complete the generated AL code for the version you're targeting.

## ExportToNewSyntax parameter reference

|Parameter      |Description|
|---------------|-----------|
|Type          |`SwitchParameter`|
|Aliases       |None|
|Position      |Named|
|Default value |False|
|Accept pipeline input      |False|
|Accept wildcard characters |False|

## Generate delta files for conversion

Run the following command with the historical model tools loaded. The original and modified files must contain application objects exported from the legacy development environment. Replace the sample paths with your files and output folder.

```powershell
Compare-NAVApplicationObject -OriginalPath "C:\PageWith2Controls.txt" -ModifiedPath "C:\PageWith3Controls.txt" -DeltaPath "C:\Delta" -ExportToNewSyntax
```

## Related information

[The Txt2Al conversion tool](devenv-txt2al-tool.md)  
[Developing extensions](devenv-dev-overview.md)  
[Converting extensions V1 to extensions V2](devenv-upgrade-v1-to-v2-overview.md)  
[Compare-NAVApplicationObject](/powershell/module/microsoft.dynamics.nav.model.tools/compare-navapplicationobject)  

