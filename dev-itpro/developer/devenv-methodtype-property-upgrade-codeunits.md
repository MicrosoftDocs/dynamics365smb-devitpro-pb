---
title: MethodType Property for Legacy Upgrade Codeunits
description: Understand the five legacy upgrade function types, their historical C/AL scope, and which guidance to use for upgrading AL extensions.
ms.date: 12/07/2026
ms.topic: upgrade-and-migration-article
ms.reviewer: solsen
ms.author: solsen
author: SusanneWindfeldPedersen
ai-usage: ai-assisted
---

# MethodType property (upgrade codeunits)

This article describes legacy upgrade function types. These classifications were documented as the `FunctionType` property for C/AL upgrade codeunits. They aren't a `MethodType` property that you can set on AL procedures in Extensions 2.0.

## Applicability and current AL guidance

An upgrade codeunit has its [SubType property](properties/devenv-subtype-codeunit-property.md) set to `Upgrade`. AL extensions use this subtype with upgrade triggers, rather than the legacy function types. Learn more about the supported AL upgrade process in [Upgrading extensions](devenv-upgrading-extensions.md).

## Legacy property values

| Value | Historical meaning |
|-------|--------------------|
| `Normal` | Acts as an ordinary function. It isn't automatically run as an upgrade phase. |
| `UpgradePerCompany` | Upgrades data for each company included in the data upgrade, with that company open. Use this scope for company-specific table data, as specified by the table's [DataPerCompany property](properties/devenv-datapercompany-property.md). |
| `UpgradePerDatabase` | Runs once during the data upgrade without opening a company. Use this scope for table data that isn't company-specific. |
| `TableSyncSetup` | Provides instructions for synchronizing the table schemas in the business database with the table definitions. This is a legacy classification, not an AL upgrade trigger. |
| `CheckPrecondition` | Checks conditions that must be met before the data upgrade proceeds to the upgrade functions. |

In the legacy workflow, functions ran in system sessions on [!INCLUDE[d365fin_server_md](includes/d365fin_server_md.md)]. Historical parallel execution could use separate sessions for upgrade activities. Serial execution could reuse a session. Running upgrade work for shared data once per database, rather than once per company, could reduce contention in parallel upgrades. These session and parallel execution details aren't guarantees for current AL extension upgrades.

## Related information

[SubType property (codeunit)](properties/devenv-subtype-codeunit-property.md)  
[Upgrading extensions](devenv-upgrading-extensions.md)  
