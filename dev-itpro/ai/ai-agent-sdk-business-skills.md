---
title: Manage business skills programmatically (preview)
description: Learn how to create, update, activate, deactivate, and delete business skills with AL in Dynamics 365 Business Central.
author: solsen
ms.author: solsen
ms.reviewer: solsen
ms.topic: how-to
ms.collection:
  - get-started
  - bap-ai-copilot
ms.date: 12/28/2026
ms.update-cycle: 180-days
ai-usage: ai-assisted
---

# Manage business skills programmatically (preview)

[This article is prerelease documentation and is subject to change.]

Use the `Business Skill Builder` and `Business Skill` codeunits in the `System.AI.BusinessSkills` namespace to create and maintain business skills from AL.

These APIs are available from Business Central version 30.0. Business skills are an early access preview feature. Your environment must meet the [Business skills preview prerequisites](../early-preview/early-access-preview-business-skills.md#prerequisites).

## Create a business skill

Use `Business Skill Builder.Initialize(SkillCode, Name, Content)` to supply a stable skill code, a name, and the instructions as `SecretText`. Configure the skill, and then call `Create()` to save it and return its numeric ID.

You can package skill instructions as Markdown resources in your extension. For example, save a file as `Resources/Skills/ReleaseSalesOrders.md` and add the resource folder to `app.json`:

```json
{
    "resourceFolders": ["Resources"]
}
```

The following example loads the resource and creates an inactive skill. New skills default to inactive, content-locked, and version `v1.0`. The example explicitly unlocks the content so it can be updated later.

```al
using System.AI.BusinessSkills;

codeunit 50103 "My Business Skills"
{
    procedure CreateSkill(): BigInteger
    var
        Builder: Codeunit "Business Skill Builder";
        Content: SecretText;
    begin
        Content := NavApp.GetResourceAsText('Skills/ReleaseSalesOrders.md');
        exit(Builder.Initialize('RELEASE-SALES-ORDERS', 'Release sales orders', Content)
            .SetDescription('Checks that sales orders are ready for release.')
            .SetContentVersion('v1.0')
            .SetContentLocked(false)
            .SetActive(false)
            .Create());
    end;
}
```

Before calling `Create()`, use `SetName`, `SetDescription`, and `SetContent` to adjust the values, or `SetActive`, `SetContentLocked`, and `SetContentVersion` to configure the initial state. Content versions can contain up to 50 characters.

Call `Create()` only for a new skill; use the update methods for an existing skill. A builder can create only one skill. Clear the builder before creating another skill. `Create()` doesn't commit the transaction.

## Update a business skill

Use the stable skill code supplied to `Initialize` when updating a skill:

| Method | Purpose |
|---|---|
| `SetNewContentAndUpdateVersion(SkillCode, Content, ContentVersion)` | Replaces the instructions and updates their version without changing the skill's activation state or metadata. |
| `UpdateMetadata(SkillCode, Name, Description)` | Updates the name and description without changing the instructions, version, or activation state. |

Supply a new, nonempty version whenever the content changes. Changing only the version isn't supported. If the content and version are both unchanged, the content update doesn't write any changes.

The following procedure can be added to the codeunit in the previous example:

```al
procedure UpdateSkill(Content: SecretText; ContentVersion: Text[50])
var
    BusinessSkill: Codeunit "Business Skill";
begin
    BusinessSkill.SetNewContentAndUpdateVersion('RELEASE-SALES-ORDERS', Content, ContentVersion);
    BusinessSkill.UpdateMetadata(
        'RELEASE-SALES-ORDERS',
        'Release sales orders',
        'Checks that sales orders are ready for release.');
end;
```

When you change packaged instructions in a new extension version, update existing skills as part of your upgrade logic instead of creating duplicates.

## Activate, deactivate, and delete skills

Use the `Business Skill` codeunit to manage the skill's lifecycle. These methods take the numeric ID returned by `Create()`, not the skill code.

| Method | Purpose |
|---|---|
| `Activate(SkillId)` | Makes a skill available for use after validating its name and content. |
| `Deactivate(SkillId)` | Makes a skill inactive without changing its content. |
| `Delete(SkillId)` | Deletes an inactive skill. Deactivate the skill before deleting it. |

These operations remain subject to the applicable permissions and validation.

## Read content and check availability

The `Business Skill` codeunit also provides methods that take a `Business Skill` record:

- `GetContent(var BusinessSkill)` loads and returns the stored instructions as `SecretText`.
- `IsAvailable(BusinessSkill)` returns whether the skill is active and available for use.

## Related information

[Control business skills for an agent](ai-agent-sdk-define-register.md#control-business-skills-for-an-agent)  
[Configure agents programmatically (preview)](ai-agent-sdk-configuration.md)  
[Coding agents in AL (preview)](ai-agent-sdk-overview.md)  
[Business skills (early access preview for partners only)](../early-preview/early-access-preview-business-skills.md)
