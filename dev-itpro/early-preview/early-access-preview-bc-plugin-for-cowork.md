---
title: Business Central plugin for Copilot Cowork (Early Access Preview for Partner Sandbox Environments Only)
description: Learn how to set up and try the Business Central plugin for Microsoft Copilot Cowork in an early access preview environment, and how to share feedback with Microsoft.
author: jswymer
ms.author: ievgk
ms.reviewer: jswymer
ms.topic: how-to
ms.date: 12/14/2026
ms.custom: bap-template
ms.search.keywords: Cowork, Copilot Cowork, plugin, MCP, Model Context Protocol, AI, early access preview
---

# Business Central plugin for Copilot Cowork (early access preview for partners only)

[!INCLUDE [eap-online-only](../developer/includes/eap-online-only.md)]

[!INCLUDE [preview-banner](~/../shared-content/shared/preview-includes/preview-banner.md)]

The Business Central plugin for Microsoft Copilot Cowork connects Cowork to your Business Central environments. With the plugin, Cowork can find business data, analyze records, and complete business processes in Business Central by using your own Business Central permissions. Because Cowork also works across email, meetings, files, and Teams, you can combine Business Central data with the rest of your work in a single task.

Use this article to set up the early access preview, try the plugin in Cowork, and give feedback to Microsoft. Your feedback helps shape the experience.

[!INCLUDE [early-access-preview-disclaimer](../developer/includes/early-access-preview-disclaimer.md)]

## About the Business Central plugin

The plugin adds a **Dynamics 365 Business Central** connector to Cowork. The connector gives Cowork access to Business Central data and business processes through the Business Central MCP server, so Cowork uses the same tools as other MCP clients. Depending on how the MCP server is configured in your environment, Cowork can:

- **Work with records through APIs**: Read records through Business Central API pages and API queries. When the configuration allows it, Cowork can also create, change, and delete records and run actions, such as posting documents.
- **Query data**: Find tables, understand how they're structured and related, and query data that no API exposes. Data query tools are in preview.
- **Work with your agents**: Find your Business Central agents, give them tasks, follow their progress, and get the results. Agent tools are in preview.

You don't need to set up a connection to a specific environment or company. Cowork finds the environments and companies that you have access to. To work with a specific company, name the environment and the company in your prompt.

> [!NOTE]
> The plugin uses the signed-in user's Business Central permissions. Users can only access data and run actions in Cowork that they can already access in Business Central.

## Prerequisites

**Environment requirements:**

- You have an early access preview environment.

   These sandboxes are only available for the United States (US), Germany (DE), and United Kingdom (GB) versions. Learn more in [Prepare for major updates with preview environments](../administration/preview-environments.md).

- The Business Central MCP server is available in your environment. If you want Cowork to query data, change records, or work with agents, you must turn on those capabilities in the environment's default MCP server configuration. Learn more in [Configure the Business Central MCP server](../ai/configure-mcp-server.md).

   Cowork uses the environment's default MCP server configuration. The built-in default configuration provides read-only access to eligible API pages and API queries through dynamic tool mode.

**Microsoft 365 tenant requirements:**

- Copilot Cowork is turned on for your organization.

   Users get access to Cowork through a usage-based billing spending policy that includes Cowork. Learn more in [Manage Copilot Cowork for your organization](/copilot/cowork/cowork-admin-governance) and [Set up usage-based billing for Copilot Credits](/copilot/implement/usage-based-billing-copilot-credits-setup).
- The Business Central plugin is deployed to users, or users are allowed to add it themselves.

   Learn more in [Set up the plugin for your organization](#set-up-the-plugin-for-your-organization).
- Claude models from Anthropic are turned on for Cowork users.

  These models are off by default for organizations in the European Union (EU), European Free Trade Association (EFTA), or United Kingdom (UK), Learn more in [Claude models from Anthropic in Microsoft Online Services](/copilot/implement/connect-to-ai-subprocessor).

**User requirements:**

- Users have a valid Business Central license and access to the early access preview environment.
- Users have a Microsoft 365 Copilot license. Cowork requires this license.
- Users are included in a spending policy that includes Cowork.

## Deploy the plugin for your organization

As an admin, you can deploy the plugin so that it's added automatically in Cowork for selected users.

1. Sign in to the [Microsoft 365 admin center](https://admin.cloud.microsoft/).
1. Select **Agents** > **Tools**, and then search for **Business Central**.
1. Select the **Business Central** plugin from publisher **Microsoft Corporation**.
1. On the **Users** tab, under **Installed for**, select **All users** or **Specific users and groups**. If you select **Specific users and groups**, search for and select the users or groups you want to deploy the plugin to.
1. If you changed the selection, select **Save**.
1. Select **Install** to deploy the plugin to the selected users.

:::image type="content" source="media/deploy-bc-plugin.png" alt-text="Screenshot of the Business Central plugin in the Microsoft 365 admin center, with the Installed for options All users, No users, and Specific users and groups.":::

The plugin is turned off by default, so each user turns it on in Cowork. Users can't remove a plugin that an admin deployed, but they can turn it on or off for their own conversations. Learn more in [Manage plugins for Copilot Cowork](/copilot/cowork/cowork-manage-plugins).

## Connect Cowork to Business Central

Each user connects the plugin to Business Central once.

1. Open [Copilot Cowork](https://copilot.cloud.microsoft.com/cowork#), and then select **Plugins**.
1. If your admin deployed the Business Central plugin for you, select it under **Added**. Otherwise, if your organization allows you to add plugins, search for **Business Central**, select it, and install it.
1. On the plugin page, turn on the plugin.
1. Under **Connections**, for **Dynamics 365 Business Central**, select **Connect**, and then complete the sign-in. The status changes to **Connected**.

:::image type="content" source="media/connect-bc-plugin.png" alt-text="Screenshot of the Business Central plugin page in Copilot Cowork, with the Dynamics 365 Business Central connection showing Connected.":::

> [!TIP]
> After you connect, Cowork remembers your sign-in unless you or your admin revoke it. To stop using the connection, select **Disconnect**. Learn more in [Use plugins with Copilot Cowork](/copilot/cowork/cowork-plugins).

## Try the plugin in Cowork

1. Open [Copilot Cowork](https://copilot.cloud.microsoft/cowork), and then select **+ New** to start a new task.

   Learn more in [Get started Copilot Cowork](/copilot/cowork/get-started).
1. In the chat input, type a question or describe a task that uses your Business Central data.

   **Business Central** should appear under **Plugins** in the **Workspace** pane.

:::image type="content" source="media/ask-cowork-about-bc-data.png" alt-text="Screenshot of a Cowork conversation that lists the user's Business Central environments and the customers in one environment.":::

Try prompts like these:

- "What are my Business Central environments?"
- "What are my customers in the Production environment?"
- "Which customer invoices in CRONUS USA, Inc. are more than 30 days overdue? Draft a reminder email to each customer."
- "Show how cash moved from customers through receivables into our bank accounts last quarter, grouped by aging bucket, and create a chart."
- "Ask my invoice corrections agent to create a credit memo for the last posted invoice for customer 10000, and tell me when it's done." (Requires that MCP Server default configuration allows creating memos.)

Tips for better results:

- Name the environment and company when you have more than one.
- Start with questions that only read data, and then move on to tasks that change records.
- To check a result, ask Cowork which Business Central data it used.

## Licensing and billing

Cowork uses Copilot Credits through usage-based billing. Learn more in [Understand usage-based billing and cost management for Copilot Credits](/copilot/plan/usage-based-billing-overview-copilot-credits).

Microsoft plans to introduce charges for Business Central MCP tools. Details will be shared in a future update. Learn more in [Model Context Protocol (MCP) in Business Central overview](../ai/mcp-overview.md).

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

Microsoft is still developing this feature. The following limitations apply to the preview. This list is for information only and isn't a commitment to address any limitation before general availability.

- The plugin works only in Copilot Cowork. It isn't available in Microsoft Copilot Chat, Researcher, or Copilot in Word and Excel.
- Business skills aren't supported yet with the plugin. Learn more in [Business skills (preview)](early-access-preview-business-skills.md).
- Cowork always uses the environment's default MCP server configuration. You can't choose another configuration for Cowork.
- When Copilot Cowork lists your environments, some environments might not respond, so the list might be incomplete. Ask Copilot Cowork to check again.
- Copilot Cowork doesn't always show which Business Central tools it used. Ask Copilot Cowork if you want to know.
- This feature was validated in English only. You can use it in other languages, but it might not work as intended.

## Related information

[Prepare for major updates with preview environments](../administration/preview-environments.md)  
[Model Context Protocol (MCP) in Business Central overview](../ai/mcp-overview.md)  
[Configure the Business Central MCP server](../ai/configure-mcp-server.md)  
[Business skills (preview)](early-access-preview-business-skills.md)  
[Use plugins with Copilot Cowork](/copilot/cowork/cowork-plugins)  
[Manage plugins for Copilot Cowork](/copilot/cowork/cowork-manage-plugins)  
[Manage Copilot Cowork for your organization](/copilot/cowork/cowork-admin-governance)  
