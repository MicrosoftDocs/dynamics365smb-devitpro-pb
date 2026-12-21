---
title: Business Central Implementation and Migration Guide
description: Plan your Business Central implementation or migration, connect your business processes, prepare for go-live, and find guidance to operate your solution.
author: brentholtorf
ms.author: bholtorf
ms.service: dynamics-365-business-central
ms.topic: overview
ms.date: 12/21/2026
ms.custom: bap-template
ai-usage: ai-assisted
---

# Implement or migrate to Business Central

Plan your [!INCLUDE[prod_short](../includes/prod_short.md)] implementation, choose a migration path, and prepare your business processes and users for go-live. Use the guidance in the following tables to find the tasks and resources that fit your project.

Start with the implementation lifecycle, then explore the business and technical guidance you need. Administrators and partners can use the technical resources for more complex solutions. Links labeled *General Dynamics 365 guidance* provide shared planning principles. Use Business Central documentation for product-specific procedures.

The following table helps you choose where to start.

| To | Go to |
| --- | --- |
| Plan a new Business Central implementation. | [Business Central implementation lifecycle](overview.md) |
| Choose your data and migration approach. | [Choose your data and migration path](overview.md#choose-your-data-and-migration-path) |
| Plan ongoing support and improvements. | [Operate and improve](overview.md#operate-and-improve) |
| Map your business processes to Business Central functionality. | [Plan business processes for a Business Central implementation](business-processes.md) |

## Plan and configure your implementation

Define your goals and scope before you configure companies, environments, and business functionality. The following table links to planning guidance and product setup tasks.

| To | Go to |
| --- | --- |
| Choose an implementation approach. | General Dynamics 365 guidance: [Implementation strategy](/dynamics365/guidance/implementation-guide/implementation-strategy) |
| Define project responsibilities and control scope. | General Dynamics 365 guidance: [Project governance](/dynamics365/guidance/implementation-guide/project-governance) |
| Plan adoption and organizational change. | General Dynamics 365 guidance: [Change management](/dynamics365/guidance/implementation-guide/change-management) |
| Understand security, compliance, and privacy. | [Business Central security and protection](../security/security-and-protection.md) |
| Review setup best practices for complex application areas. | [Set up complex application areas using best practices](/dynamics365/business-central/set-up-complex-application-areas-using-best-practices) |
| Configure Business Central functionality. | [Overview of tasks to set up Business Central](/dynamics365/business-central/setup) |
| Create companies for your business. | [Create new companies](/dynamics365/business-central/about-new-company) |
| Review country and regional requirements. | [Country and regional functionality](/dynamics365/business-central/about-localization) |
| Plan environments for production, testing, and training. | [Production and sandbox environments](../administration/tenant-admin-center-environments.md) |
| Choose apps and extensions for additional functionality. | [Customize Business Central using extensions](/dynamics365/business-central/ui-extensions) |

## Plan data and migration

Choose the guidance for your source application and the data you need to transfer. Supported versions and migration prerequisites differ by path.

| To | Go to |
| --- | --- |
| Review supported sources and prerequisites for cloud migration. | [Business Central online data migration overview](../administration/migrate-data.md) |
| Move an existing Business Central on-premises solution to online. | [Migrate Business Central on-premises to online](../administration/migrate-business-central-on-premises.md) |
| Import business data with configuration packages. | [Import business data from other finance systems](/dynamics365/business-central/across-import-data-configuration-packages) |
| Explore migration options from QuickBooks. | [Change from a QuickBooks app to Business Central](/dynamics365/business-central/across-quickbooks-to-business-edition) |
| Import business data from Dynamics C5 | - [Migrate Dynamics C5 data to Business Central online](/dynamics365/business-central/ui-extensions-c5-data-migration) |

## Test and prepare for go-live

Test your business processes and prepare users before you start production work. Use the following resources to plan testing, training, and readiness reviews.

| To | Go to |
| --- | --- |
| Plan testing and acceptance criteria. | General Dynamics 365 guidance: [Testing strategy](/dynamics365/guidance/implementation-guide/testing-strategy) |
| Record Business Central acceptance tests. | [Page scripting](../developer/devenv-page-scripting.md) |
| Plan training for different roles. | General Dynamics 365 guidance: [Training strategy](/dynamics365/guidance/implementation-guide/training-strategy) |
| Find training for Business Central users. | [Business Central training](/training/dynamics365/business-central) |
| Review Business Central go-live decisions. | [Test, train, and prepare for go-live](overview.md#test-train-and-prepare-for-go-live) |
| Plan a go-live readiness review. | General Dynamics 365 guidance: [Prepare to go live](/dynamics365/guidance/implementation-guide/prepare-to-go-live) |
| Assign users and permissions. | [Create users according to licenses](/dynamics365/business-central/ui-how-users-permissions) |

## Set up business processes

Use the following table to find Business Central functionality for the process areas in your project. Confirm feature availability for your license and country or region.

| To | Go to |
| --- | --- |
| Support record to report with financial management. | [Finance](/dynamics365/business-central/finance) |
| Support acquire to dispose with fixed-asset management. | [Fixed assets](/dynamics365/business-central/fa-manage) |
| Support source to pay with purchasing. | [Purchasing](/dynamics365/business-central/purchasing-manage-purchasing) |
| Manage vendor payments. | [Manage payables](/dynamics365/business-central/payables-manage-payables) |
| Support prospect to quote with relationship management. | [Relationship management](/dynamics365/business-central/marketing-relationship-management) |
| Support order to cash with sales. | [Sales](/dynamics365/business-central/sales-manage-sales) |
| Support project to profit with project management. | [Project management](/dynamics365/business-central/projects-manage-projects) |
| Support service to deliver with service management. | [Service management](/dynamics365/business-central/service-service) |
| Support inventory to deliver with warehouse management. | [Warehouse management](/dynamics365/business-central/design-details-warehouse-management) |
| Support forecast to plan with supply planning. | [Planning](/dynamics365/business-central/production-planning) |
| Support plan to produce with manufacturing. | [Manufacturing](/dynamics365/business-central/production-manage-manufacturing) |

## Connect your apps and business data

[!INCLUDE[prod_short](../includes/prod_short.md)] integrates with a variety of Microsoft apps to help you reduce manual work, collaborate, and make informed decisions. The following are just a few examples of the available integrations and their benefits.

- Integrate with Office and Microsoft 365 apps to work with business data in the apps you already use. For example, analyze customer data in Excel, create sales quotes directly in Outlook, and share record details in Teams to respond to customer inquiries faster.
- Use Microsoft Power Platform to automate tasks and build apps that fit your business processes. For example, set up approval flows with Power Automate, use your business data in custom apps built with Power Apps, and analyze performance with Power BI reports to support decisions.
- You can also integrate with Shopify through the Shopify Connector to manage your online stores and business operations together. For example, bring Shopify orders into [!INCLUDE[prod_short](../includes/prod_short.md)] for fulfillment and invoicing to reduce manual data entry and get a combined view of your sales.

Learn more about the available connections in [Integration overview for Business Central](../developer/integration-overview.md).

## Administer, develop, and support your solution

Plan how to support users, manage updates, and monitor your solution after go-live. Administrators and partners can use the technical guidance for integration and performance decisions.

| To | Go to |
| --- | --- |
| Manage administration tasks in Business Central. | [Administration tasks](/dynamics365/business-central/admin-setup-and-administration) |
| Manage online releases and updates. | [Manage updates](../administration/tenant-admin-center-update-management.md) |
| Monitor your solution with telemetry. | [Telemetry overview](../administration/telemetry-overview.md) |
| Find technical support resources. | [Technical support](../technical-support.md) |
| Plan support ownership and handover. | General Dynamics 365 guidance: [Transition to support](/dynamics365/guidance/implementation-guide/transition-to-support) |
| Plan integrations with other applications. | [Integration overview](../developer/integration-overview.md) |
| Design for performance. | [Performance overview](../performance/performance-overview.md) |
| Find development and administration documentation. | [Business Central development and administration](../index.md) |
| Help users get ready for daily work. | [Get ready to do business](/dynamics365/business-central/ui-get-ready-business) |
| Explore Business Central business functionality. | [Business functionality](/dynamics365/business-central/across-business-functionality) |
| Plan reporting and analysis. | [Business intelligence, reporting, and analytics](/dynamics365/business-central/reports-bi-reporting) |

## Connect to related products

Use the following guidance only if your Business Central solution includes these products.

| To | Go to |
| --- | --- |
| Connect to Dataverse. | [Integrate with Microsoft Dataverse](/dynamics365/business-central/admin-common-data-service) |
| Connect to Dynamics 365 Sales. | [Integrate with Dynamics 365 Sales](/dynamics365/business-central/admin-prepare-dynamics-365-for-sales-for-integration) |
| Connect to Dynamics 365 Field Service. | [Integrate with Dynamics 365 Field Service](/dynamics365/business-central/admin-integrate-field-service) |

## Related information

[What is the Dynamics 365 implementation guide?](/dynamics365/guidance/implementation-guide/overview)  
[About the business process catalog](/dynamics365/guidance/business-processes/about)  

[!INCLUDE[footer-include](../includes/footer-banner.md)]
