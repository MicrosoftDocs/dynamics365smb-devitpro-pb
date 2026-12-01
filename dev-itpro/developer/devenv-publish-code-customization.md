---
title: Publishing a Code-Customized Base Application
description: Publish a code-customized Base Application for Business Central on-premises, configure development settings, and manage dependent extensions.
author: SusanneWindfeldPedersen
ms.date: 11/30/2026
ms.topic: how-to
ms.author: solsen
ms.reviewer: solsen
ai-usage: ai-assisted
---

# Publishing a code-customized Base Application for Business Central on-prem

[!INCLUDE[2019_releasewave2.md](../includes/2019_releasewave2.md)]

This article describes the steps and development environment configuration settings that are needed in order to customize the Base Application code in [!INCLUDE[d365fin_long_md](includes/d365fin_long_md.md)] on-premises and publish the code-customized Base Application to the local server.

> [!IMPORTANT]
> Instead of code-customizing the Base Application, it's *strongly* recommended to create extensions whenever possible.

> [!NOTE]
> The steps in this topic aren't validated against a Docker environment. If you are running the on-premises installation and development from Docker, there can be dependencies and other steps that you need to take into consideration.

## Prerequisites

Make sure to have the following prerequisites installed to be able to follow the steps in this topic.

- [!INCLUDE[d365fin_long_md](includes/d365fin_long_md.md)] on-premises with the AL Language Development Environment option installed
- Visual Studio Code
- The AL Language extension

<a name="to-publish-a-code-customization-for-business-central-on-premises"></a>

## Publish a code customization for Business Central on-premises

1. Get the Base Application source from the `/Applications/BaseApp/Source` folder on the DVD.
1. Unzip the *BaseApplication.source.zip* file and open the source folder in Visual Studio Code. This folder contains all of the base application objects and an `app.json` file with the settings enabled for `OnPrem`.
1. Now, you must configure your `launch.json` file settings to the local server. Learn more in [JSON Files](devenv-json-files.md).
1. Next, download symbols for the Base Application using **Ctrl+Shift+P** and then select **Download Symbols**.
1. Customize the Base Application. In this example, we will just modify the text in the **Name** field on the **Customer Card** page to be **Strong**. So, in the `CustomerCard.Page.al` file, we specify the following extra line of code:
    ```AL
    ...
    field(Name; Name)
    {
        ApplicationArea = All;
        Importance = Promoted;
        ShowMandatory = true;

        Style = Strong;       // Show name in bold
        
        ToolTip = 'Specifies the customer''s name. This name will appear on all sales documents for the customer.';

        trigger OnValidate()
        begin
            CurrPage.SaveRecord;
        end;
    }
    ...
    ```
1. For versions earlier than 21, use the Business Central Administration tool to configure the following development settings:
    - **Allowed Extension Target Level** is set to **OnPrem**.
    - **Enable Developer Service Endpoint** checkbox is selected.

    Starting with version 21, use the [Business Central Administration Shell](../administration/administration-shell.md). Set `ExtensionAllowedTargetLevel` to `OnPrem` and `DeveloperServicesEnabled` to `true`. Learn more about these settings in [Business Central Server settings](../administration/server-instance-settings.md).
1. In the `app.json` file, in the `dependencies` section, make sure that `version` is set to the version of the System Application found in the project under `.alpackages`. For example:
    ```json
    "dependencies": [
        {
        "appId": "63ca2fa4-4f03-4f2b-a480-172fef340d3f",
        "publisher": "Microsoft",
        "name": "System Application",
        "version": "16.0.10037.0"
        }
    ],
    ```
1. Configure **User Settings** or **Workspace Settings** to include the following paths for the `"al.assemblyProbingPaths"` setting. Learn more in [AL Language Extension Configuration](devenv-al-extension-configuration.md).

    ```json
    "al.assemblyProbingPaths": [
        "C:\\Program Files\\Microsoft Dynamics 365 Business Central\\170\\Service",
        "C:\\Program Files (x86)\\Microsoft Dynamics 365 Business Central\\170",
        "C:\\Program Files (x86)\\Reference Assemblies\\Microsoft\\Framework\\.NETFramework\\v4.8",
        "C:\\Program Files (x86)\\Reference Assemblies\\Microsoft\\WindowsPowerShell"
    ],        
    ```
1. For improved performance when working with a large project like the Base Application, see the [Optimize Visual Studio Code Editing and Building Performance](devenv-optimize-visual-studio-code.md) topic.

## Uninstall and unpublish the Base Application

1. Uninstall the Base Application and the apps that depend on it. If you try to publish the globally deployed Base Application directly from Visual Studio Code, you can get an error such as:

    `The request for path /BC170/dev/apps?SchemaUpdateMode=synchronize&DependencyPublishingOption=ignore failed with code 422. Reason: The extension could not be deployed because it is already deployed on another tenant.`

    You get the error because the extensions are installed in the `global` scope. If you want to publish an extension from Visual Studio Code, within the `developer` scope, you will have to first uninstall and then unpublish the extensions from the command line.

    Uninstall the Base Application and the apps that depend on it. Review the affected dependent apps before using `-Force`. To uninstall the Base Application use the following cmdlet:<br>
    `Uninstall-NavApp -Name "Base Application" -ServerInstance BC170 -Force`

    The `-Force` parameter also uninstalls apps that depend on the Base Application.

    > [!NOTE]
    > Alternatively, uninstall everything using the following cmdlet. `Get-NAVAppInfo -ServerInstance BC170 | %{Uninstall-NAVApp -Name $_.Name -ServerInstance BC170 -Force}`

1. Having uninstalled, the next step is to unpublish the application and the apps that depend on it. This needs to happen before we can publish it. The following command can be used if there are no dependencies to the Base Application:

    `Unpublish-NavApp -Name "Base Application" -ServerInstance BC170`

    But if there are dependencies on the Base Application this will give an error. To solve this, you must unpublish all the applications with dependencies on the Base Application. This is easier to do using a script that recursively removes the dependencies. Use Windows PowerShell ISE to create a new script with the following lines of code:

    ```powershell
    function UnpublishAppAndDependencies($ServerInstance, $ApplicationName)
    {
         Get-NAVAppInfo -ServerInstance $ServerInstance | Where-Object { 
        # If the dependencies of this extension include the application that we want to unpublish, it means we have to unpublish this application first.
        (Get-NavAppInfo -ServerInstance $ServerInstance -Name $_.Name).Dependencies | Where-Object {$_.Name -eq $ApplicationName}
     } | ForEach-Object {
        UnpublishAppAndDependencies $ServerInstance $_.Name
     }

     Unpublish-NavApp -ServerInstance $ServerInstance -Name $ApplicationName
    }

    function UninstallAndUnpublish($ServerInstance, $ApplicationName)
    {
        Uninstall-NavApp -ServerInstance $ServerInstance -Name $ApplicationName -Force
        UnpublishAppAndDependencies $ServerInstance  $ApplicationName
    
    }  
    
    UninstallAndUnpublish -ServerInstance "BC170" -ApplicationName "Base Application"
    ```
1. Save the script as **unpublish.ps1**.
1. Run the script from the PowerShell commandline to handle the uninstall and unpublishing of the Base Application and its dependent apps:
    `.\unpublish.ps1`
    > [!NOTE]
    > Use `"dependencyPublishingOption": "Ignore"` in the `launch.json` file to only publish this extension. Learn more in [JSON Files](devenv-json-files.md).

## Publish the modified Base Application

1. Import a license with rights to publish the extension. For example:

    ```powershell
    Import-NAVServerLicense -ServerInstance BC -LicenseFile "C:\Users\mylicense.BCLicense"
    ```

1. Select <kbd>Ctrl</kbd>+<kbd>F5</kbd> to publish the modified Base Application as an extension from Visual Studio Code.

The Base Application is now published with the small customization of bolding the text in the **Name** field on the **Customer Card** page.

## Related information

[Unpublishing and uninstalling extensions](devenv-unpublish-and-uninstall-extension-v2.md)  
[Developing extensions](devenv-dev-overview.md)  
