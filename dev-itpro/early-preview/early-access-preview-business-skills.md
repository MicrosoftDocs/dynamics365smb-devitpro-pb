---
title: Business Skills in Business Central (Early Access Preview for Partner Sandbox Environments Only)
description: Learn about the early access preview of business skills, try shared instructions with Copilot and custom agents, and provide feedback to Microsoft.
ms.date: 12/28/2026
author: jswymer
ms.author: jswymer
ms.reviewer: jswymer
ms.topic: whats-new
ai-usage: ai-assisted
ROBOTS: NOINDEX, NOFOLLOW
---

# Business skills (early access preview for partners only)

[!INCLUDE [eap-online-only](../developer/includes/eap-online-only.md)]

[!INCLUDE [preview-banner](~/../shared-content/shared/preview-includes/preview-banner.md)]

Business skills guide Copilot and agents by describing business processes and how work should be done in natural language. Use this article to understand the early access preview, try business skills with Copilot and agents, and provide feedback to Microsoft. Your feedback helps shape the experience.

[!INCLUDE [early-access-preview-disclaimer](../developer/includes/early-access-preview-disclaimer.md)]

## About business skills

Unlike personal skills that individuals create and maintain for their own use with AI assistants, business skills are shared organizational assets that define how business processes should be performed. Business skills are stored and managed in Business Central, separately from personal skills.

Business skills describe how to complete work tasks successfully. They can include:

- Prescriptive steps, prerequisites, and conditions for a business task.
- Terminology, rules, verification steps, and handoffs.
- Tips, gotchas, and practical knowledge about how a team works.
- References to other skills and resources that help complete the task.

Copilot and agents automatically find and load relevant skills as needed to guide task execution by reading the title and description of each active skill. Skills complement how Copilot and agents work. In this preview, they aren't intended as a replacement for Copilot or agent instructions.

Each skill can contain instructions that indicate:

- Which specific data to read and use from Business Central.
- How to edit data and act in Business Central.
- How to work with other resources Copilot has access to, such as searching the web, reading documents on SharePoint, or interpreting images.

The preview doesn't support all types of resource references. Learn more in [Preview limitations](#preview-limitations).

## Prerequisites

Environment requirements:

- You have an early access preview environment with version 30.0.59454.0 or later. These sandboxes are only available for the United States (US), Germany (DE), and United Kingdom (GB) country/region versions. Learn more about early access preview environments in [Prepare for major updates with preview environments](../administration/tenant-admin-center-environments.md).
- Your tenant has an eligible Microsoft 365 subscription, such as Microsoft 365 Business Premium. Learn more in [Microsoft Copilot Chat eligibility](/copilot/manage#microsoft-copilot-chat-eligibility).
- Copilot Chat is enabled in your Business Central environment. Depending on the country or region, some environments require administrators to opt in to Copilot Chat. Learn more in [Configure Copilot and agent capabilities](/dynamics365/business-central/enable-ai).

User requirements:

- Users have a valid Business Central license. A Microsoft 365 Copilot license isn't required for this feature, but it is required to experience the full range of Copilot capabilities.
- Users have access to Microsoft Copilot in the Microsoft 365 tenant. Learn more in [Manage Microsoft Copilot settings in the Microsoft 365 admin center](/microsoft-365/copilot/microsoft-365-copilot-page).

No additional environment setup, MCP connectivity, or model training is required to use business skills. Enable business skills for individual agents as described in this article.

## Use business skills with Copilot

Copilot is automatically connected to the business skills catalog. When you give Copilot a task, it searches the catalog of active business skills for skills that might be useful and uses matching skills as guidance.

### Try Copilot with business skills

1. Search for and open the **Business skills** page.
1. Select **New** to create a new skill. Give it a meaningful name and description that Copilot can use to match the skill to related tasks. For example, create a skill named "Registering new products" with content that defines defaults, such as typical profit margins and categorization.
1. Select **Activate**, and then close the page.
1. Open the **Copilot** pane and ask Copilot to add a few new products to Business Central. Copilot should find your skill and use it as additional guidance.

## Use business skills with custom agents

When you create a custom agent, the agent configuration window includes a **Use business skills** toggle that lets the agent search for and use skills from the skill catalog. Business skills can enhance and tailor how agents operate.

:::image type="content" source="media/business-skills-agent-configuration-callout.png" alt-text="Screenshot of agent configuration with the Use business skills toggle turned on.":::

The **Use business skills** toggle is on by default for new agents and off by default for agents you created earlier in the early access preview environment.

### Try business skills with custom agents

1. Search for and open the **Business skills** page.
1. Select **New** to create a new skill. Give it a meaningful name and description that Copilot can use to match the skill to related tasks. For example, create a skill named "Partial shipments" with the following content:

   ```text
   Never release a sales order when Shipping Advice is Partial.
   Release only when Shipping Advice is Complete and Reservation Stock is Full for the complete order.
   Leave all other orders open.
   Report Shipping Advice and Reservation Stock as the reason for non-release.

   Note: Reservation Stock means the Reserved from stock field on the Sales Order Statistics page.
   Use that value directly; no separate Reservation Stock field or wording clarification is required.
   ```

1. Select **Activate**, and then close the page.
1. Find an open sales order. Set **Shipping Advice** to **Partial**, set **Shipment Date** to today, and set **Qty. to Ship** to a value lower than **Quantity** on one of the sales lines.
1. Create a new agent from the agent avatar in Business Central. You can create your own agent from scratch or use the Sales Validation Agent sample. The remaining steps assume you're using the Sales Validation Agent sample. Learn more in [Create a Sales Validation Agent (preview)](../ai/ai-development-toolkit-sales-validation.md).
1. In the agent dialog, make sure **Use business skills** is turned on. Activate the agent and follow the steps to run a task from a template.
1. Review the agent task list. The agent should find the sales order you modified and indicate that it isn't ready to release because of partial shipping.

## Control business skills for coded agents

From Business Central version 30.0, developers can control whether agents implemented in AL use business skills through `IAgentTaskExecution.IsBusinessSkillsEnabledForAgent(AgentId: Guid): Boolean`. To explicitly enable or disable business skills for your agent, implement the method and register the codeunit as the `IAgentTaskExecution` implementation for your agent type.

Learn more in [Control business skills for an agent](../ai/ai-agent-sdk-define-register.md#control-business-skills-for-an-agent). The preview prerequisites and limitations in this article also apply to coded agents.

## Manage business skills with AL

From Business Central version 30.0, you can package skill instructions in extensions and use the public AL APIs to create skills, update their content and versions, and manage their activation state.

Learn more in [Manage business skills programmatically (preview)](../ai/ai-agent-sdk-business-skills.md).

## AI consumption and billing

During the early access preview, you might incur usage-based billing, depending on how you use business skills.

- **In the Copilot pane**: You can try business skills with Copilot without incurring pay-as-you-go or consumption-based billing. Fair use limits apply to ensure a consistent experience for all users. Microsoft Copilot is generally available and includes other advanced AI capabilities that are metered, such as Copilot Cowork. Metered features might result in billing. Learn more in [Usage-based billing and cost management for Copilot Credits](/microsoft-365/copilot/usage-based-billing-overview-copilot-credits).
- **Custom agents**: Trying business skills with your custom agents might incur usage-based billing costs if the agent depleted any limited free credits for your tenant.

This preview doesn't constitute a commitment or indication from Microsoft about pricing or licensing requirements at general availability.

## Preview feedback

Microsoft welcomes all feedback about your experiences with authoring skills, skill discovery and matching, execution, and task outcomes. Comparing the same task with and without a skill can help identify its impact.

### How to provide feedback

For community discussion, post to the [Dynamics 365 Business Central Partner Community Network](https://go.microsoft.com/fwlink/?linkid=2229283) on Viva Engage.

To report an issue with a specific Copilot conversation, including failed skill discovery, inaccurate following of skill instructions, or undesirable outcomes, submit feedback directly from the **Copilot** pane:

1. Open the **Copilot** menu and select **Send feedback**.
1. Select the feedback type.
1. When possible, select the option to share relevant prompts. This information gives Microsoft the best possible context to troubleshoot the issue.

   :::image type="content" source="../developer/media/copilot-share-feedback.png" alt-text="Screenshot that shows the Copilot button on a page.":::

You can also use the thumbs-up or thumbs-down controls in your conversation with Copilot.

> [!NOTE]
> The ability to provide feedback directly from Business Central or Microsoft 365 is governed outside Business Central as part of general Copilot settings. In the Microsoft 365 admin center, go to **Copilot feedback** and select **Allow users to send feedback**. Also select **Include log files and relevant content samples when users submit feedback**.

To report an issue from a specific agent task, use the thumbs-up or thumbs-down controls for that task.

## Preview limitations

Microsoft is actively working on evolving this feature. The following limitations apply to this preview. This list is for information only and doesn't constitute a commitment that any limitation will be addressed before general availability.

### Limitations with agents

- Built-in agents, such as Payables Agent and Sales Order Agent, aren't yet connected to business skills.

### Limitations with authoring

- You can't author skills that are only used by a specific agent.
- AI-assisted authoring of business skills and automated quality checks aren't supported in Copilot chat.
- You can't reference additional resources from skills, such as documents, people, custom MCP servers, or scripts.
- You can't add skills via MCP.
- This feature was validated in English only. You can use it in other languages, but it might not work as intended. Language quality can vary based on your interaction or system settings, which might affect accuracy and the user experience.

### Limitations with governance and distribution

- There's currently no grouping or organizing mechanism for skills.
- You can't use security permissions to determine which users can edit or read specific business skills.
- The platform currently offers no way to hide skill content to protect intellectual property.

### Limitations with skill discovery and usage

- Business skills aren't yet supported with the Copilot Cowork plugin for Business Central or via MCP tools.

## Responsible AI FAQ for business skills

Learn more about how Copilot uses AI in [Application Card for Microsoft Copilot in Business Central](/dynamics365/business-central/microsoft-copilot-in-business-central-application-card). This FAQ focuses on how reusable skill instructions guide Copilot and Business Central agents.

### What are business skills?

Business skills are reusable, composable recipes for completing work tasks. They capture how work should be done and are designed as a shared organizational asset, rather than an individual's instructions for personal AI.

### What are the capabilities?

- Users can author new business skills.
- Copilot and custom agents can discover those skills and use them as guidance for their tasks.

### What is the intended use?

During this preview, business skills are intended for partners only, as a way to explore the concept while Microsoft is still developing it and prepare for a future launch to customers.

The feature is intended only for evaluation in sandbox environments using demonstration or test data. It isn't intended for production use.

### What are the AI limitations?

- **Language**: In this preview, business skills support only English. The feature might work in other languages, but it hasn't been evaluated in those languages.
- **Transparency**: In this preview, agents using business skills might not indicate in the UI and logs which skills they've applied from the catalog.
- **Impact on external systems**: When used by Copilot, business skills might affect surrounding production systems within the same tenant, such as Outlook email, Teams conversations, or files on SharePoint. Copilot's access to these systems is already generally available.

Learn more about general limitations of Microsoft Copilot in Business Central in [Limitations](/dynamics365/business-central/microsoft-copilot-in-business-central-application-card#limitations).

### How was it evaluated?

Business skills were evaluated using manual and automated English-language tests that simulate different types of skills used by Copilot and agents, with a measurable improvement to task success rate.

### What does it offer for safety, security, and controls?

Copilot and agents are built on Microsoft's comprehensive approach to enterprise security, privacy, compliance, and responsible AI. Learn more in [FAQ for Copilot data security and privacy for Dynamics 365](/power-platform/faqs-copilot-data-security-privacy).

Business skills guide Copilot and agents within the boundaries of their own guardrails. The following list provides a high-level overview of these safeguards:

- **Security**: Business skills don't grant additional permissions. When applied to guide a task, their instructions are bound to that agent's permissions or to the permissions of the user who gave Copilot the task. If a skill contains instructions to access resources the user doesn't have access to, Copilot and agents might not be able to complete the task.
- **Observability**: When Copilot and agents use business skills to guide tasks, a summary of the steps performed in Business Central appears in the **Copilot** pane or the agent task pane. In this preview, agents might not identify which business skills they matched and followed in the UI or logs.
- **Transparency**: When Copilot completes a task by following business skills, the list of affected Business Central records appears in the **Copilot** pane.
- **Control**: Skills don't replace or circumvent any approval controls. For example, if a skill instructs Copilot to delete a record, Copilot still pauses and asks the user for authorization before proceeding with deletion.
- **Auditability**: Administrators can view detailed logs showing steps performed by Copilot and agents, including steps originating from business skills. In this preview, agent logs might not identify the skills that guided those steps.
- **Governance**: During the early access preview, governance controls are limited to activating or deactivating skills.

Learn more about general safeguards and controls for Microsoft Copilot in Business Central in [Safety components and mitigations](/dynamics365/business-central/microsoft-copilot-in-business-central-application-card#safety-components-and-mitigations).

### What data does Microsoft collect, and how is it used?

Microsoft collects diagnostic and usage data to operate and improve the preview. This data doesn't include prompts or responses. When you submit feedback, you include prompts, responses, screenshots, and diagnostic content only when you choose to share the relevant content. Microsoft doesn't use customer prompts, feedback, and Business Central data to train foundation models.

Learn more in [FAQ for Copilot data security and privacy for Dynamics 365 and Power Platform](/dynamics365/faqs-copilot-data-security-privacy?toc=/dynamics365/business-central/toc.json) and [Data, privacy, and security for web search in Microsoft Copilot and Microsoft Copilot Chat](/microsoft-365/copilot/manage-public-web-access).

## Related information

[Use Microsoft Copilot in Business Central (preview)](/dynamics365/business-central/chat-with-copilot)  
[Create a new sandbox environment](../administration/tenant-admin-center-environments.md#create-a-new-environment)  
[Early access preview features in Business Central](early-access-preview-environments.md)
