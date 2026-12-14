---
title: Business Central Implementation Lifecycle Guide
description: Plan a Business Central implementation or migration, define project responsibilities, test your processes, and prepare your users and support team for go-live.
author: brentholtorf
ms.author: bholtorf
ms.reviewer: bholtorf
ms.service: dynamics-365-business-central
ms.topic: overview
ms.date: 12/01/2026
ms.custom: bap-template
ai-usage: ai-assisted
---

# Plan your Business Central implementation lifecycle

Turn your business goals into a working [!INCLUDE[prod_short](../includes/prod_short.md)] solution with a plan that covers processes, data, people, and support. Use this overview whether you set up a new business, replace another application, or move an existing solution to Business Central online.

Start with the business decisions and assign responsibilities across your team. If you work with an implementation partner, agree on who delivers each outcome. Administrators and technical teams can use the linked product documentation for detailed design and deployment tasks.

## Use the guidance that fits your project

The Dynamics 365 implementation guide provides reusable principles for strategy, governance, testing, training, and support. Its *Success by Design* framework has five stages: Discover, Initiate, Implement, Prepare, and Operate. The sections that follow group the work into a shorter Business Central journey.

Scale the project activities to your scope and risk. When you follow a link labeled **General Dynamics 365 guidance**, use the shared planning principles. Use Business Central documentation for product procedures. Sections about other apps, Lifecycle Services, or Dataverse-specific deployment tools aren't Business Central requirements. Use them only when those products are part of your solution.

Learn more about the shared framework in [What is the Dynamics 365 implementation guide?](/dynamics365/guidance/implementation-guide/overview).

## Define outcomes and understand your processes

Agree on the business outcomes, the processes in scope, and how you'll measure success. Assign a business owner to each process and identify who approves scope, configuration decisions, test results, and go-live.

Compare your requirements with standard Business Central functionality before deciding to add apps or develop extensions. Include reporting, country and regional requirements, permissions, and integrations in the discussion.

Learn more about mapping your requirements in [Plan business processes for a Business Central implementation](business-processes.md).

For larger or more complex projects, use these shared resources:

- General Dynamics 365 guidance: Learn more about delivery choices in [Implementation strategy](/dynamics365/guidance/implementation-guide/implementation-strategy).
- General Dynamics 365 guidance: Learn more about responsibilities and scope control in [Project governance](/dynamics365/guidance/implementation-guide/project-governance).

## Choose your data and migration path

Decide whether to start with a new configuration, migrate an existing solution, or reimplement selected processes and data. Agree on the companies, master data, opening balances, open transactions, and historical records that you need. Identify who cleans the data, validates the results, and retains access to records that you don't transfer.

Choose the detailed guidance for your source. Supported versions and the data that tools transfer differ by path.

| Your starting point | Guidance |
| --- | --- |
| Business Central on-premises. | Learn more about preparation, replication, validation, and completion in [Migrate Business Central on-premises to online](../administration/migrate-business-central-on-premises.md). |
| One of the following Microsoft Dynamics apps:<br><br>Dynamics NAV<br>Dynamics GP<br>Dynamics SL<br>Dynamics C5 | Learn more about supported versions and migration prerequisites in:<br><br>- [Migrate Dynamics NAV to Business Central online](../administration/migrate-nav.md)<br>- [Migrate Dynamics GP to Business Central online](../administration/migrate-gp-overview.md)<br>- [Migrate Dynamics SL to Business Central online](../administration/migrate-sl-overview.md)<br>- [Migrate Dynamics C5 to Business Central online](/dynamics365/business-central/ui-extensions-c5-data-migration)|
| QuickBooks online or on-premises. | Learn more about the available options in [Change from a QuickBooks app to Business Central](/dynamics365/business-central/across-quickbooks-to-business-edition). |
| Shopify, where you synchronize data between your Shopify front-end and Business Central, which you use to manage your books and supply chain. | Learn more about the benefits of synchronizing data in [Shopify Connector overview](/dynamics365/business-central/shopify/shopify-connector-overview). |
| A system that stores data in SQL Server | Learn more about migration from any SQL-based source to a Business Central environment in [Custom migration from any SQL source](../administration/cloud-migration-custom-migration.md). |
| Selected data (such as master data, system setup, and setup data) from another application. | Learn more about initial data transfer in [Import business data from other finance systems](/dynamics365/business-central/across-import-data-configuration-packages). |



For a migration, include source versions, customizations, apps, integrations, and data quality in your assessment. Plan trial migrations and reconciliation before cutover. Use the source-specific guidance to determine whether you need an upgrade or a different migration approach.

## Design and configure

Decide how to organize companies, choose country or regional functionality, and separate production work from testing and training. Configure standard functionality first. Then assess apps, extensions, and integrations for the requirements that remain.

Learn more about configuration in [Overview of tasks to set up Business Central](/dynamics365/business-central/setup).

For administrators and partners:

- Learn more about environment choices in [Production and sandbox environments](../administration/tenant-admin-center-environments.md).
- Learn more about access and data protection in [Security and protection](../security/security-and-protection.md).
- Learn more about connecting applications in [Integration overview](../developer/integration-overview.md).

For a migration, decide which existing customizations and integrations to replace, adapt, or retire. Include these decisions in the test plan.

## Test, train, and prepare for go-live

Test complete business processes with representative data and the permissions that users will have. Include integrations, reports, and performance expectations. Assign owners to resolve issues and approve the results. Train users on their daily tasks before they start production work.

For a migration, rehearse the data transfer and reconcile balances and transactions. Agree on the source-system freeze, final transfer, validation, downtime, and recovery plan. Confirm user access, integration connections, and support responsibilities before the go/no-go decision.

Use the following resources to prepare:

- General Dynamics 365 guidance: Learn more about test planning in [Testing strategy](/dynamics365/guidance/implementation-guide/testing-strategy).
- Learn more about recording Business Central acceptance tests in [Page scripting](../developer/devenv-page-scripting.md).
- Learn more about role-based learning in [Business Central training](/training/dynamics365/business-central).
- General Dynamics 365 guidance: Learn more about readiness reviews in [Prepare to go live](/dynamics365/guidance/implementation-guide/prepare-to-go-live).

## Operate and improve

Agree on who supports users, manages access, monitors integrations, and handles incidents. Plan how to test changes and online updates before they affect daily work. Review adoption and business outcomes to prioritize improvements.

For a migration, reconcile the production results and agree on how long to retain the source application and its records.

Learn more about ongoing administration in [Administration tasks](/dynamics365/business-central/admin-setup-and-administration). Learn more about online releases in [Manage updates](../administration/tenant-admin-center-update-management.md).

General Dynamics 365 guidance: Learn more about support ownership and handover in [Transition to support](/dynamics365/guidance/implementation-guide/transition-to-support).

## Related information

[Business Central implementation overview](apply-guidance.md)  
[Get ready to do business](/dynamics365/business-central/ui-get-ready-business)  
[Business intelligence, reporting, and analytics](/dynamics365/business-central/reports-bi-reporting)  

[!INCLUDE[footer-include](../includes/footer-banner.md)]
