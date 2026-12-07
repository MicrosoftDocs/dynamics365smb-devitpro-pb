---
title: Adding Data for Business Central Extensions
description: Add installation data to Business Central extensions. Define permission sets and package web services, data for shared tables, and legacy custom report layouts.
author: SusanneWindfeldPedersen
ms.date: 12/04/2026
ms.topic: how-to
ms.author: solsen
ms.reviewer: solsen
ai-usage: ai-assisted
---

# Adding data for extensions

Your extension might need configuration and starting data to run properly. You can include the following definitions and data with an extension for use during installation:

- Permission sets
- Web services
- Starting table data
- Custom report layouts

For current development, define app permission sets as AL objects. The procedure below for exporting permission sets as XML describes legacy packaged permission data. The other procedures describe exporting supported data into files that you add to your extension project.

Run the export commands against a [!INCLUDE [prod_short](includes/prod_short.md)] Server instance that you administer, such as an on-premises development installation or a container sandbox. These commands don't export directly from a Business Central online sandbox. Replace `BC` in the examples with the name of your server instance.

Learn more about container-based development in [Running a container-based development environment](devenv-running-container-development.md).

## Add permission sets

For Business Central version 18 and later, we recommend defining app permissions with `PermissionSet` and `PermissionSetExtension` objects. User-defined permission sets continue to be stored as tenant data. Learn more about these approaches in [Entitlements and permission sets overview](devenv-entitlements-and-permissionsets-overview.md).

For an extension that uses legacy XML for permission sets, use the following procedure.

1. Open the [!INCLUDE[bc_dev_shell](includes/bc_dev_shell.md)].
2. Export the relevant permission set using the `Export-NAVAppPermissionSet` cmdlet to export the permission set to a file. For example, the following command exports the BASIC permission set.

    `Export-NAVAppPermissionSet -ServerInstance BC -Path '.\PermissionSet.xml' -PermissionSetId BASIC`

3. Add the exported permission set files to the Visual Studio Code project that contains your extension.

> [!NOTE]
> Export each permission set to a separate XML file.

> [!IMPORTANT]
> Users need permissions to the extension's objects and data. Include appropriate permission sets with your extension, and ensure administrators assign the required permissions to users. Permissions can also come from other permission sets, including user-defined sets.


## Add web services

1. Open the [!INCLUDE[bc_dev_shell](includes/bc_dev_shell.md)].
2. Export the relevant web service using the `Export-NAVAppTenantWebService` cmdlet to export the web service to a file. The following command exports the Customer Card page.

    `Export-NAVAppTenantWebService -ServerInstance BC -Path TenantWebService.xml -ServiceName Customer -ObjectType Page -ObjectId 21`

3. Add the exported web services files to the Visual Studio Code project that contains your extension. An exported web service XML file looks like the following:

    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <ExportedData>
        <TenantWebServiceCollection>
            <TenantWebService>
                <ObjectType>Page</ObjectType>
                <ObjectID>21</ObjectID>
                <ServiceName>Customer</ServiceName>
                <Published>true</Published>
            </TenantWebService>
        </TenantWebServiceCollection>
    </ExportedData>
    ```

    You can export web services to separate files or merge multiple definitions into one XML file:

    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <ExportedData>
        <TenantWebServiceCollection>
            <TenantWebService>
                <ObjectType>Page</ObjectType>
                <ObjectID>21</ObjectID>
                <ServiceName>Customer</ServiceName>
                <Published>true</Published>
            </TenantWebService>
            <TenantWebService>
                <ObjectType>Page</ObjectType>
                <ObjectID>26</ObjectID>
                <ServiceName>Vendor</ServiceName>
                <Published>true</Published>
            </TenantWebService>
        </TenantWebServiceCollection>
    </ExportedData>
    ```

## Add starting table data

This workflow supports new, non-company tables defined by the extension. The table must have `DataPerCompany = false` and contain data before you export it. The example uses extension table `50100`; replace this ID with your table ID in both the export command and the load call.

1. Open the [!INCLUDE[bc_dev_shell](includes/bc_dev_shell.md)].
2. Export the data with the `Export-NAVAppTableData` cmdlet. Set the path to the folder where you want the `.navxdata` file created. The filename has the format `TAB<TABLEID>.navxdata`, such as `TAB50100.navxdata`.

    `Export-NAVAppTableData -ServerInstance BC -Path 'C:\NAVAppTableData' -TableId 50100`

3. Add the exported table data files to the Visual Studio Code project that contains your extension.
4. Call `NavApp.LoadPackageData` from a codeunit with `Subtype = Install` or `Subtype = Upgrade`. Specify the ID of the table whose data you exported. The following example loads table `50100` during upgrade.

    ```al
    codeunit 50100 MyExtensionUpgrade
    {
        Subtype = Upgrade;
        trigger OnUpgradePerDatabase()
        begin
            NavApp.LoadPackageData(50100);
        end;
    }
    ```

> [!WARNING]
> An extension can only include table data for new tables that are added as part of the extension. Export each table to its own `.navxdata` file.

## Add legacy custom report layouts

This procedure packages layouts from the legacy **Custom Report Layouts** feature. It isn't a general export procedure for every type of report layout. Replace `LAYOUT001` with the code of an existing custom report layout.

1. Open the [!INCLUDE[bc_dev_shell](includes/bc_dev_shell.md)].
2. Export the relevant report layouts using the `Export-NAVAppReportLayout` cmdlet to export to a file:

    `Export-NAVAppReportLayout -ServerInstance BC -Path '.\ReportLayout.layoutdata' -LayoutCode 'LAYOUT001'`

3. Add the exported custom report files to the Visual Studio Code project that contains your extension.

> [!NOTE]
> Use the `.layoutdata` file extension for the exported layout data.

## Related information

[Developing extensions in AL](devenv-dev-overview.md)  
[Writing extension install code](devenv-extension-install-code.md)  
