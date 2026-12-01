---
title: "Upgrading Marketplace Apps in Production"
description: Review options for updating Marketplace apps installed in Business Central production environments and find the administration center guidance.
author: SusanneWindfeldPedersen
ms.date: 11/30/2026
ms.reviewer: jswymer
ms.topic: how-to
ms.author: solsen
ai-usage: ai-assisted
---

# Upgrading Marketplace apps in production

Review the available update options before updating a Marketplace app in a [!INCLUDE[d365fin_long_md](includes/d365fin_long_md.md)] production environment. Learn more about in-place updates, scheduling, and updates during environment upgrades in [Manage apps in the administration center](../administration/tenant-admin-center-manage-apps.md).

<a name="to-upgrade-a-marketplace-app"></a>

## Uninstall and reinstall a Marketplace app

The following procedure describes the uninstall-and-reinstall workflow. Before using it in production, review the app's dependencies and data-retention requirements. Don't select an option that deletes extension data if you need to retain that data.

1. Sign in to the [!INCLUDE[d365fin_long_md](includes/d365fin_long_md.md)] browser client.
1. In the **Tell Me** box, enter **Extension Management**, and then select the related link.
1. Locate the app that you want to update.
1. Under **Manage**, choose **Uninstall**.
1. Go to [Marketplace](https://appsource.microsoft.com/marketplace/apps?product=dynamics-365%3Bdynamics-365-business-central&page=1) and then install the app again.

> [!NOTE]
> You can manage app updates in the administration center if you have the required permissions. Learn more in [Manage apps in the administration center](../administration/tenant-admin-center-manage-apps.md).

## Related information

[Developing extensions](devenv-dev-overview.md)  
[Get started with AL](devenv-get-started.md)  
[How to: Publish and install an extension](devenv-how-publish-and-install-an-extension-v2.md)  
