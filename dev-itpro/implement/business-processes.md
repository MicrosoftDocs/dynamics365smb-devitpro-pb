---
title: Business Central Business Process Planning Guide
description: Map Dynamics 365 business processes to Business Central capabilities, assess standard functionality, and define the setup and tests your implementation needs.
author: brentholtorf
ms.author: bholtorf
ms.reviewer: edupont
ms.service: dynamics-365-business-central
ms.topic: overview
ms.date: 12/01/2026
ms.custom: bap-template
ai-usage: ai-assisted
---

# Plan business processes for a Business Central implementation

Use your business processes to decide what to configure, which data to prepare, and what to test in [!INCLUDE[prod_short](../includes/prod_short.md)]. Start with the processes that matter to your first release, and compare your needs with standard functionality before planning extensions.

The Dynamics 365 business process catalog gives you shared names and process flows for these discussions. It covers multiple Dynamics 365 apps, so not every feature or configuration in a catalog article applies to Business Central. The mapping below connects relevant process areas to Business Central product guidance. It isn't a claim that Business Central supports every scenario in each catalog process.

Learn more about the catalog structure in [About the business process catalog](/dynamics365/guidance/business-processes/about).

## Map processes to Business Central functionality

Choose the process areas that match your business. Use the catalog links for the end-to-end context and the Business Central links for product capabilities and procedures. Confirm feature availability for your license and country or region.

| Catalog process | Business Central scope to assess | Business Central guidance |
| --- | --- | --- |
| [Record to report](/dynamics365/guidance/business-processes/record-to-report-introduction) | General ledger, dimensions, financial reporting, and period-end work. | [Finance](/dynamics365/business-central/finance) and [Set up finance](/dynamics365/business-central/finance-setup-finance). |
| [Acquire to dispose](/dynamics365/guidance/business-processes/acquire-to-dispose-overview) | Fixed-asset acquisition, depreciation, maintenance costs, and disposal. | [Fixed assets](/dynamics365/business-central/fa-manage) and [Set up fixed assets](/dynamics365/business-central/fa-setup). |
| [Source to pay](/dynamics365/guidance/business-processes/source-to-pay-introduction) | Vendors, purchasing, receipts, purchase invoices, and vendor payments. | [Purchasing](/dynamics365/business-central/purchasing-manage-purchasing) and [Manage payables](/dynamics365/business-central/payables-manage-payables). |
| [Prospect to quote](/dynamics365/guidance/business-processes/prospect-to-quote-introduction) | Contacts, opportunities, and sales quotes. | [Relationship management](/dynamics365/business-central/marketing-relationship-management) and [Sales](/dynamics365/business-central/sales-manage-sales). |
| [Order to cash](/dynamics365/guidance/business-processes/order-to-cash-introduction) | Sales orders, invoicing, returns, and customer payments. | [Sales](/dynamics365/business-central/sales-manage-sales) and [Manage receivables](/dynamics365/business-central/receivables-manage-receivables). |
| [Inventory to deliver](/dynamics365/guidance/business-processes/inventory-to-deliver-introduction) | Items, inventory movements, receipts, picks, and shipments. | [Inventory](/dynamics365/business-central/inventory-manage-inventory) and [Warehouse management](/dynamics365/business-central/design-details-warehouse-management). |
| [Forecast to plan](/dynamics365/guidance/business-processes/forecast-to-plan-introduction) | Demand forecasts and supply planning for purchases, transfers, and production. | [Planning](/dynamics365/business-central/production-planning). |
| [Plan to produce](/dynamics365/guidance/business-processes/plan-to-produce-introduction) | Production bills of materials, routings, capacity, and production orders. Assess assembly separately for simpler item combinations. | [Manufacturing](/dynamics365/business-central/production-manage-manufacturing) and [Assembly management](/dynamics365/business-central/assembly-assemble-items). |
| [Project to profit](/dynamics365/guidance/business-processes/project-to-profit-introduction) | Project budgets, resources, time, costs, and billing. | [Project management](/dynamics365/business-central/projects-manage-projects). |
| [Service to deliver](/dynamics365/guidance/business-processes/service-to-cash-introduction) | Service items, orders, contracts, repair parts, and service invoicing. | [Service management](/dynamics365/business-central/service-service). |
| [Administer to operate](/dynamics365/guidance/business-processes/administer-to-operate-introduction) | User access, permissions, environments, updates, and support. | [Administration tasks](/dynamics365/business-central/admin-setup-and-administration). |

The catalog also includes broader processes, such as hire to retire and case to resolution. For employee records and absences, assess the scope in [Human resources](/dynamics365/business-central/hr-manage-human-resources) rather than assuming a full human resources or payroll solution. Assess broader requirements with your partner.

Dynamics 365 Sales and Dynamics 365 Field Service are separate apps. Use their process-specific guidance only if those apps are part of your solution. Business Central relationship management and service management have their own capabilities and setup.

## Define scope and acceptance criteria

For each process in scope, record the business owner, users, required data, configuration, reports, and integrations. Identify where standard functionality meets your needs and where a gap remains. Agree on the business value of closing each gap before choosing an app, an extension, or a process change.

Turn the agreed requirements into end-to-end acceptance tests. Include permissions, exceptions, and the handoffs between teams. For example, test a sales order through shipment, invoicing, payment application, and financial reporting rather than testing only order entry.

For a migration, compare the source process with the planned Business Central process. Identify data transformations and test migrated balances and open transactions as part of the same business scenarios.

General Dynamics 365 guidance: Learn more about requirements and fit-to-standard analysis in [Implement a solution based on your business processes](/dynamics365/guidance/implementation-guide/process-focused-solution).

Learn more about process configuration in [Overview of tasks to set up Business Central](/dynamics365/business-central/setup).

## Related information

[Business Central implementation lifecycle](overview.md)  
[Business functionality](/dynamics365/business-central/across-business-functionality)  
[Overview of end-to-end business processes](/dynamics365/guidance/business-processes/overview)  

[!INCLUDE[footer-include](../includes/footer-banner.md)]
