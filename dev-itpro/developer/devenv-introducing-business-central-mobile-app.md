---
title: Business Central Mobile App Development Overview
description: Learn how to design Business Central mobile experiences for phones and tablets, choose suitable tasks, and plan page layouts and authentication.
ms.date: 12/07/2026
ms.topic: concept-article
author: SusanneWindfeldPedersen
ms.author: solsen
ms.reviewer: solsen
ai-usage: ai-assisted
---

# Introducing the Dynamics 365 Business Central mobile app

Give users in small and medium-sized businesses access to [!INCLUDE[d365fin_long_md](includes/d365fin_long_md.md)] data from a tablet or phone. The mobile app offers portability and flexibility for focused tasks away from a desk. Users can install the Business Central mobile app from the App Store or Google Play and access your solution from a supported mobile device.

<!-- Some of the advantages of offering this solution are portability and flexibility, when the user is away from the desk, on the train, between meetings, passing time and so on.
   -->
 <!-- The tablet is lighter than a laptop, and thereby provides portability. Most tablets have an on-screen keyboard, but the keyboard plays a less central role on the tablet, and this forces you to have to consider the touch experience.

 The phone is a very light device and has an even smaller screen than tablets, which is why the tasks that usually make sense to perform using the phone are brief and typically reading of data or very lightweight data entry, such as approving an invoice or getting an overview of the business.  -->

 <!--Studies show that design for phone apps must cater for one-hand use; and in some cases, when switching to a panorama view, users will use both hands.
 The [!INCLUDE[nav_phone](includes/nav_phone_md.md)] layout is designed to support one-hand and both hands use, which allows the important data and buttons to be available within thumbs reach.  -->

 <!-- Having a [!INCLUDE[d365fin_long_md](includes/d365fin_long_md.md)] solution that runs on a smaller device brings it in the hands of many more users and your app is easy to distribute. Other advantages are that using a tablet or phone, you can capture data closer to the source, for example, at the customer site, and thereby improve accuracy and reduce end-to-end time.   -->

> [!IMPORTANT]
> The tablet and phone interfaces complement the web client rather than replace it. Use the mobile app for focused tasks that work well with touch and a smaller screen. Use the web client for workflows that need desktop capabilities or more extensive data entry.

The web client is better suited to complex business processes and intensive data entry. In the web client, users can open supported pages in separate windows. The tablet and phone interfaces don't support this feature. Learn more about mobile capabilities in [Differences and limitations when developing pages for the Business Central mobile app](devenv-differences-and-limitations-developing-pages-business-central-mobile-app.md).

Design tablet pages for touch and minimize unnecessary text entry on the on-screen keyboard. Phone layouts also need to work with touch on a smaller screen. Consider both one-handed and two-handed use. Keep essential data and frequently used actions easy to reach, and test the layout on your target devices.

> [!NOTE]
> In this documentation, [!INCLUDE[nav_tablet](includes/nav_tablet_md.md)] and [!INCLUDE[nav_phone](includes/nav_phone_md.md)] refer to the interfaces tailored to these device categories. Dynamics 365 Business Central mobile app is the common name for the app that provides those interfaces.

## Choose scenarios for mobile devices

Focus on simple, useful tasks. For example, traveling salespeople and service technicians might review daily tasks, check stock, or enter small amounts of data. Plan for the device to have a network connection to the Business Central service while users work in the mobile app.

You can share a Role Center across client types or create a dedicated Role Center for mobile scenarios and associate it with an appropriate profile. If desktop and mobile tasks need different experiences, consider separate profiles with appropriate Role Centers and page customizations. Users can change their role in **My Settings** unless permissions restrict this. A profile isn't a separate sign-in identity.

For substantially different mobile tasks, consider dedicated versions of pages and make them available through the Role Center or navigation for those tasks. Otherwise, reuse existing pages and simplify them for the target scenarios.

When you reuse existing page objects, plan time to evaluate which actions, sections, and fields each scenario needs. Hide fields and actions that users don't need. Simplify the UI so that it works well on a small device. Learn more about adapting pages in [Designing for different screen sizes on tablet and phone](devenv-designing-different-screen-sizes-tablet-and-phone.md).

## Plan authentication for mobile access

For Business Central online, users sign in to the mobile app with their Microsoft Entra account. For Business Central on-premises, sign-in depends on the authentication configured for the deployment. Configure the environment for mobile access and verify that the sign-in flow works on the target devices. Don't assume that every web client authentication configuration is supported by the mobile app.

Learn more about authentication in [Authentication and credential types](../administration/users-credential-types.md). Learn more about installation and access in [Install the Business Central app](/dynamics365/business-central/install-mobile-app).

## Related information  
[Get started developing for the Dynamics 365 Business Central mobile app](devenv-getting-started-developing-business-central-mobile-app.md)  
[Differences and limitations when developing pages for the Dynamics 365 Business Central mobile app](devenv-differences-and-limitations-developing-pages-business-central-mobile-app.md)  
