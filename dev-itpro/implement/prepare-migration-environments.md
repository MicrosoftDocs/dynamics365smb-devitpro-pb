---
title: Prepare migration environments
description: Plan Business Central online environments for evaluation, development, migration rehearsals, user acceptance testing, and production cutover.
author: brentholtorf
ms.author: bholtorf
ms.service: dynamics-365-business-central
ms.topic: overview
ms.date: 12/18/2026
ms.custom: bap-template
ai-usage: ai-assisted
---

# Prepare migration environments

A [!INCLUDE[prod_short](../includes/prod_short.md)] implementation or migration typically uses different environments as the project moves from evaluation through configuration, testing, acceptance, and production. Planning these environments early helps keep demonstration work, development changes, migration rehearsals, and daily business activity separate.

This article describes an environment lifecycle for new implementations and migrations where **[!INCLUDE[prod_long](../includes/prod_long.md)] online is the destination**. It focuses on choosing and preparing environments; follow the linked articles for detailed sign-up, administration, development, and migration procedures.

The lifecycle consists of:

- Evaluation
- Optional demonstration
- Development and test
- Migration rehearsal
- User acceptance testing (UAT)
- Production

[!INCLUDE[prod_short](../includes/prod_short.md)] guidance recommends separating production work from testing and training, testing complete processes with representative data and end-user permissions, and rehearsing data transfer before cutover. Learn more in [Plan your Business Central implementation lifecycle](overview.md).

The following diagram summarizes the choices and the boundary between nonproduction work and production.

:::image type="content" source="media/prepare-migration-environments-lifecycle.png" alt-text="Lifecycle from evaluation and demonstration through development, migration rehearsal, acceptance testing, and production." lightbox="media/prepare-migration-environments-lifecycle.png":::

## Plan the environment strategy

Before you create project environments, make the following decisions.

### Choose the country or region

Confirm that [!INCLUDE[prod_short](../includes/prod_short.md)] online is available for each country or region in scope. Determine whether Microsoft or a partner provides the required localization, and verify the required application languages and localization apps.

The environment localization determines the Azure geography in which the environment database is deployed. Partner-provided localizations are typically delivered as apps on top of the international version. Learn more in [Country/regional availability and supported languages](../compliance/apptest-countries-and-translations.md).

Use the same intended country or regional functionality when preparing environments that must represent the eventual production solution. Also account for country-specific apps, regulatory features, document formats, and integrations in the test plan.

Learn more in [Country/regional availability and supported languages](../compliance/apptest-countries-and-translations.md).

### Decide which environments you need

[!INCLUDE[prod_short](../includes/prod_short.md)] online provides **production** and **sandbox** environments:

- A **production environment** is intended for daily business activity. It runs on a production service tier and is backed up automatically.
- A **sandbox environment** is a nonproduction environment for development, testing, training, demonstrations, and experimentation. It can be deleted and recreated without affecting production. Development tools and debugging capabilities are available in sandboxes. Learn more in [Production and sandbox environments](../administration/environment-types.md).

[!INCLUDE[prod_short](../includes/prod_short.md)] Essentials and Premium subscriptions include one production environment and three sandbox environments at no extra charge. You can purchase more production environments through your Cloud Solution Provider partner, and each extra production environment adds sandbox and database-capacity entitlements. Learn more in [Production and sandbox environments](../administration/environment-types.md).

> [!IMPORTANT]
> Don't perform development, migration rehearsals, or user testing in an environment already being used for live business transactions.

Learn more in:

- [Production and sandbox environments](../administration/environment-types.md)
- [Manage production and sandbox environments](../administration/tenant-admin-center-environments.md)

### Establish ownership and administration

Decide which Microsoft Entra tenant owns the environments, who can administer them, and how a partner receives delegated access. Define:

- Environment names and purposes.
- Administrators and notification recipients.
- Access controls and security groups.
- Update windows.
- App and extension ownership.
- Telemetry and monitoring ownership.
- Refresh, retention, and deletion expectations for nonproduction data.

If [!INCLUDE[prod_short](../includes/prod_short.md)] integrates with Power Platform, plan corresponding production and sandbox Power Platform environments. A [!INCLUDE[prod_short](../includes/prod_short.md)] environment can link to a Power Platform environment of the same type, and the relationship is exclusive. A copied or restored [!INCLUDE[prod_short](../includes/prod_short.md)] environment doesn’t automatically inherit the original Power Platform link. Learn more in [Managing production and sandbox environments in the admin center](../administration/tenant-admin-center-environments.md)

## Evaluate Business Central

Start with a trial when an organization needs to evaluate [!INCLUDE[prod_short](../includes/prod_short.md)] before purchasing a subscription.

Use a trial to explore the user experience, standard capabilities, sample data, and relevant Marketplace apps. Depending on the trial type, users can also evaluate [!INCLUDE[prod_short](../includes/prod_short.md)] with their own data. Don't use a free trial to run the business. Learn more in [Business Central trials and subscriptions](../administration/trials-subscriptions.md).

Before you use a trial:

- Verify that the organization is in a supported market.
- Choose the appropriate trial type and understand its duration, extension, user, and conversion rules.
- Confirm the expected country or regional functionality.
- Decide whether the trial is disposable or might later be converted to a paid subscription.
- Avoid using the trial as the project’s only record of configuration unless you plan and govern the transition to a subscription.

If a 30-day trial company is to become the production company, follow the documented license-assignment and first-sign-in requirements when converting the trial version to a subscription. Learn more in [Business Central trials and subscriptions](../administration/trials-subscriptions.md).

Learn more in:

- [Trials and sign-ups for Business Central online](../deployment/customer-signup.md)
- [Business Central trials and subscriptions](../administration/trials-subscriptions.md)

## Prepare an optional demonstration environment

A dedicated demonstration phase is optional. Use it when stakeholders need to evaluate scenarios, compare implementation approaches, or explore [!INCLUDE[prod_short](../includes/prod_short.md)] with Microsoft 365, Power Platform, Dynamics 365, or industry-specific apps before you finalize the project design.

Choose from the following approaches.

### MDX demo environment

Use the Microsoft demo experience (MDX) for repeatable, partner-controlled demonstrations in an independent demo tenant. MDX environments can include Microsoft 365 services, demo users, [!INCLUDE[prod_short](../includes/prod_short.md)], and optional Power Platform or Dynamics 365 capabilities. You need Partner Center enrollment. Learn more in [Set up Microsoft 365 and Business Central demo environments with MDX](../administration/demo-environment-mdx.md).

MDX environments are for demonstration and training. They expire and you must not use them to run a prospect’s business or to hold project data that must be retained. Learn more in [Set up Microsoft 365 and Business Central demo environments with MDX](../administration/demo-environment-mdx.md).

### Prospect-owned trial

Use a trial in the prospect’s own organization for a quick evaluation that you might later convert to a subscription. This option gives the prospect ownership of the environment but the environment is governed by the applicable trial rules. Learn more in [Use trial and sandbox demo environments](../administration/demo-environment-trial.md).

### Sandbox-based demo

Use a sandbox in an existing [!INCLUDE[prod_short](../includes/prod_short.md)] tenant for tailored, isolated, or side-by-side scenarios. A sandbox is useful when the demonstration must include an extension, integration, or configuration that shouldn’t affect another environment. Sandbox performance and functionality can differ from production, so don’t use a sandbox to make production-performance commitments. Learn more in [Use trial and sandbox demo environments](../administration/demo-environment-trial.md).

You can enhance a demo with extra sample data, connectivity apps, or integrations with Dynamics 365 Sales and Field Service. These enhancements are demonstration-specific; don’t assume that a demo integration or configuration is ready to become part of the production solution. Learn more in [Add enhancements to Business Central demo environments](../administration/demo-environment-extend-enhancements.md).

Learn more in:

- [Prepare demonstration environments for Business Central](../administration/demo-environment.md)
- [Set up Microsoft 365 and Business Central demo environments with MDX](../administration/demo-environment-mdx.md)
- [Use trial and sandbox demo environments](../administration/demo-environment-trial.md)
- [Add enhancements to Business Central demo environments](../administration/demo-environment-extend-enhancements.md)

## Prepare development and test environments

After evaluation, use sandbox environments for solution configuration, extension development, integration development, and technical or functional testing.

A practical project layout is to assign distinct purposes to sandboxes when the available environment quota permits:

- **Development sandbox**—for active extension development and technical changes.
- **Test sandbox**—for integrated solution testing and regression testing.
- **Migration sandbox**—for data-load or cloud-migration rehearsals.
- **UAT or training sandbox**—for a controlled solution baseline used by business users.

Smaller projects can reuse sandboxes between phases, but establish a refresh and change-control process so that active development doesn’t invalidate migration results or UAT sign-off.

Align each relevant sandbox with the intended production environment:

- Country or regional version.
- Application version.
- Microsoft and Marketplace apps.
- Per-tenant extensions.
- Feature settings that affect the solution.
- Representative companies, configuration, and permissions.
- Test endpoints for integrations and external services.

Use preview sandboxes only to evaluate upcoming releases. Preview environments have a separate lifecycle and are deleted after the preview period; they shouldn’t be used as the durable project test or UAT environment. Learn more in [Prepare for major updates with preview environments](../administration/preview-environments.md).

The *Preparing test environments* article primarily covers partner test environments based on trials and environments for previewing major updates. Use it for those scenarios rather than as a complete UAT methodology. Learn more in [Preparing test environments of Dynamics 365 Business Central](../administration/test-environment.md).

Learn more in:

- [Preparing test environments of Business Central](../administration/test-environment.md)
- [Prepare for major updates with preview environments](../administration/preview-environments.md)

## Prepare a migration rehearsal environment

Use a sandbox to rehearse the initialization or migration of data before the production cutover.

For a new implementation, use the rehearsal to verify the repeatability of configuration and data-import activities. For a migration, use it to validate the migration tooling, data scope, extensions, timing, reconciliation, and the responsibilities recorded in the cutover plan.

For supported cloud-migration scenarios, Microsoft recommends using a sandbox for dry runs and validation and using a production environment as the migration target only for the final cutover. Replication can overwrite data in the target environment, so cloud migration must not be configured for a production environment already in use for business. Learn more in [Prepare and plan for cloud migration from Business Central on-premises](../administration/cloud-migration-plan-prepare.md).

During rehearsals:

- Use the intended migration path for the source system.
- Install the required migration apps and solution extensions.
- Use representative data volume and all companies in scope.
- Record migration and upgrade durations.
- Resolve failed tables, schema differences, and extension-data issues.
- Reconcile migrated data to the source.
- Verify permissions, reports, integrations, and critical processes.
- Refine the cutover runbook, decision gates, and recovery plan.

Current cloud-migration guidance recommends at least two dry runs: one to discover technical issues and measure timing, and another to confirm fixes and conduct business validation. Learn more in [Prepare and plan for cloud migration from Business Central on-premises](../administration/cloud-migration-plan-prepare.md).

Keep source and destination versions stable after cloud migration is enabled, and schedule [!INCLUDE[prod_short](../includes/prod_short.md)] updates so that they don't conflict with migration activity. Learn more in [Prepare and plan for cloud migration from Business Central on-premises](../administration/cloud-migration-plan-prepare.md).

> [!IMPORTANT]
> The source-system migration procedure depends on the product and version. This article doesn't replace the source-specific migration guidance.

Learn more in:

- [Migrate on-premises data to Business Central online](../administration/migrate-data.md)
- [Prepare and plan for cloud migration from Business Central on-premises](../administration/cloud-migration-plan-prepare.md)
- [Cloud migration prerequisites for Business Central](../administration/cloud-migration-prerequisites.md)

## Prepare the UAT environment

Use a stable sandbox for UAT. The environment should represent the planned production solution closely enough that business stakeholders can validate complete processes, migrated data, reports, integrations, roles, and permissions.

Before you do UAT:

- Establish a configuration and extension baseline.
- Load representative or rehearsed migration data.
- Separate the environment from active development.
- Configure safe test endpoints for external systems.
- Assign users their intended roles and permissions.
- Define acceptance criteria, issue severity, sign-off owners, and retest rules.
- Plan how approved corrections move back to development and forward to production.

Test complete business processes rather than isolated pages. Include reports, integrations, performance expectations, and the permissions users have in production. For migrations, reconcile balances and transactions and confirm the source-system freeze, final transfer, validation, downtime, and recovery plan before the go/no-go decision. Learn more in [Plan your Business Central implementation lifecycle](overview.md).

If UAT is based on an environment copy, review the copy precautions. [!INCLUDE[prod_short](../includes/prod_short.md)] stops scheduled tasks, disables various integration settings, blocks extension HTTP calls by default, and doesn't copy a linked Power Platform environment. Privacy and regulatory obligations also apply independently to the copied environment. Learn more in [Copy a production or sandbox environment in the admin center](../administration/tenant-admin-center-environments-copy.md).

Learn more in:

- [Copy a production or sandbox environment](../administration/tenant-admin-center-environments-copy.md)
- [Plan your Business Central implementation lifecycle](overview.md)

## Prepare production

Use a production environment for the final solution and daily business transactions.

Depending on the implementation approach, you can create a clean production environment or create one as a copy of an approved sandbox. An environment copy retains the source application version and installed per-tenant and Marketplace extensions, but copied integrations, scheduled tasks, agents, credentials, and Power Platform links require review. A sandbox containing preview Marketplace apps can’t be copied to production until those apps are updated to public versions or removed. Learn more in [Copy a production or sandbox environment in the admin center](../administration/tenant-admin-center-environments-copy.md).

Before go-live, confirm:

- Subscription, licenses, environment capacity, and administrative access.
- Country or regional version and application version.
- Required Microsoft, Marketplace, migration, and per-tenant extensions.
- Companies and production configuration.
- Users, permission sets, security groups, and partner access.
- Production integration endpoints and authentication.
- Power Platform environment links, where applicable.
- Update window, notifications, telemetry, and operational ownership.
- Final migration or data-load sequence and reconciliation criteria.
- Source-system freeze, downtime communication, and go/no-go authority.
- Support and escalation responsibilities.

For cloud migrations, complete the final replication and any required data upgrade before enabling production work. Complete the migration so that later replication can’t overwrite new online transactions. Then configure online users and permissions, reconnect integrations, validate critical processes, and monitor the environment after go-live. Learn more in [Complete your cloud migration to Business Central online](../administration/migration-finish.md).

> [!NOTE]
> Keep nonproduction environments after go-live only when they have an assigned purpose, owner, access model, and refresh or deletion plan. Continue to test solution changes and [!INCLUDE[prod_short](../includes/prod_short.md)] updates in a sandbox before they affect daily work.

Learn more in:

- [Manage production and sandbox environments](../administration/tenant-admin-center-environments.md)
- [Complete your cloud migration to Business Central online](../administration/migration-finish.md)

## Related information

[Plan your Business Central implementation lifecycle](overview.md)  
[Managing production and sandbox environments in the admin center](../administration/tenant-admin-center-environments.md)  
[Prepare and plan for cloud migration from Business Central on-premises](../administration/cloud-migration-plan-prepare.md)
