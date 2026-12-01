---
title: System requirements for Business Central 2026 release wave 2
description: This article provides the specifications of minimum hardware and software requirements to install and run Business Central version 29 on-premises.
ms.custom: bap-template
ms.service: dynamics-365-op
ms.topic: overview
ms.date: 11/25/2026
author: jswymer
ms.author: jswymer
ms.reviewer: jswymer
---
# System requirements for Business Central 2026 release wave 2

The following sections list the minimum hardware and software requirements to install and run [!INCLUDE[prod_short](../developer/includes/prod_short.md)] on-premises (version 29). **Minimum** means that later versions, such as SP1, SP2, or R2 versions, of a required software product are also supported.  

> [!NOTE]  
> [!INCLUDE[prodsetup](../developer/includes/prodsetup.md)] installs some software if it's not already present on the target computer. For more information, see the "Additional Information" section for each component.  

## CLIENT COMPONENTS

## <a name="WebClient"></a> Web client

The following table shows the minimum system requirements for the [!INCLUDE[prod_short](../developer/includes/prod_short.md)] Web client on-premises.

|Specification|Requirement|
|------|-----|  
|Supported browsers|<ul><li>Microsoft Edge, latest version</li><li>Google Chrome for Windows, latest version</li><li>Mozilla Firefox for Windows, latest version</li><li>Safari for macOS, latest version</li></ul>Cookies and JavaScript must be enabled in the browser. |
|Additional information|Use a stable channel version of a web browser for the most reliable and stable version that undergoes extensive testing and bug fixing. This version ensures that you have the best experience and are less likely to encounter any problems while using the web client.|

##  <a name="DynNAVApp"></a> [!INCLUDE[nav_uni_app_md](../developer/includes/nav_uni_app_md.md)]

The following table shows the minimum system requirements for the [!INCLUDE[nav_uni_app](../developer/includes/nav_uni_app_md.md)].  

For the latest information, see the app in the App Store or Google Play.  
[![App Store.](../developer/media/install-mobile-app/appstore.png)](https://go.microsoft.com/fwlink/?LinkId=734847) [![Google Play](../developer/media/install-mobile-app/googleplay.png)](https://go.microsoft.com/fwlink/?LinkId=734849)  

|Specification|Requirement|  
|------|-----|
|[!INCLUDE[nav_uni_app](../developer/includes/nav_uni_app_md.md)] version|<ul><li>4.0 or later</li></ul>|  
|Supported operating systems|<ul><li>Android (tablet and phone): The latest three major versions and their updates.</li><li> iOS (iPad and iPhone): The latest three major versions and their updates.</li></ul>|  
|Additional information|<ul><li>Device diagonal screen size 7" for tablets.</li><li>Screen resolution 960 × 510 for tablets.</li><li>Device diagonal screen size 4" for phones.</li><li>Screen resolution 854 x 480 for phones.</li></ul>| 

## <a name="desktop"></a> Business Central desktop app

The following table shows the minimum system requirements for the Business Central desktop app. Learn more about the desktop app in [Get the Business Central desktop app](/dynamics365/business-central/install-desktop-app).

|Specification|Requirement|
|------|-----|  
|Supported browsers|<ul><li>Microsoft Edge, latest version</li><li>Google Chrome for Windows, latest version</li><li>Mozilla Firefox for Windows, latest version</li><li>Safari for macOS, latest version</li></ul>Cookies and JavaScript must be enabled in the browser.|
|Additional information|[!INCLUDE[webserver](../developer/includes/webserver.md)] configured for HTTPS. |

## <a name="Office"></a> Microsoft Office applications

[!INCLUDE[prod_short](../developer/includes/prod_short.md)] on-premises offers various features that require Office apps to be available on client devices. The following table shows the minimum system requirements for these features. 

|Specification|Requirement|  
|------|-----|  
|Excel|<ul><li>Sending data to Excel requires Excel 2024, Excel on the web, or Excel mobile app for iOS or Android&trade;.</li><li>Editing in Excel using the Excel Add-In requires Microsoft Office 2024 or Excel on the web.</li></ul>|  
|Word|<ul><li>Microsoft Office 2024, Word for the web, or Word mobile app for iOS or Android&trade;.</li></ul>|
|Outlook|Learn more in [Business Inbox in Microsoft Outlook](#BusInboxOutlook).|  
|Additional software|<ul><li>A third-party telephony or VoIP app such as Microsoft Teams is required for placing calls from [!INCLUDE[prod_short](../developer/includes/prod_short.md)].|  

## AL development

The following table shows the minimum system requirements for customizing or extending [!INCLUDE[prod_short](../developer/includes/prod_short.md)] using the AL Language extension for Microsoft Dynamics 365 Business Central in Visual Studio Code.

|Specification|Requirement|
|-----|-----|
|Supported operating systems|[!INCLUDE[supported-windows-versions](../developer/includes/supported-windows-versions.md)]|
|Required software|<ul><li>[Visual Studio Code](https://code.visualstudio.com/Download)</li><li>[AL Language extension for Microsoft Dynamics 365 Business Central](https://marketplace.visualstudio.com/items?itemName=ms-dynamics-smb.al)</li></ul>|
|Hardware resources|<ul><li>Hard disk space: 500 MB.</li><li>CPU: four cores minimum</li><li>Memory:<br />16 GB for development only. <br />16 GB for developing and locally deploying small extensions (&lt;1000 objects).<br />32-64 GB for developing and locally deploying large extensions (&gt;1000 objects).</li></ul>|
|Reports|<ul><li>For creating and editing RDL report layouts:<ul><li>Report Builder for SQL Server 2019, or</li><li>Visual Studio 2019 (version 16.11) with [Microsoft Rdlc Report Designer for Visual Studio](https://go.microsoft.com/fwlink/?linkid=857038) installed.</li></ul></li><li>For creating and editing Word report layouts:<ul><li>Word 2024 or later</li></ul></li></ul>|  

Learn more in [Get Started with AL](../developer/devenv-get-started.md).

## SERVER COMPONENTS

## <a name="NavServerReqs"></a> [!INCLUDE[prod_short](../developer/includes/prod_short.md)] server

The following table shows the minimum system requirements for [!INCLUDE[server](../developer/includes/server.md)].  

|Specification|Requirement|  
|-----|-----|  
|Supported operating systems|[!INCLUDE[supported-windows-versions](../developer/includes/supported-windows-versions.md)]|
|Hardware resources|<ul><li>Hard disk space: 100 GB</li><li>Memory:<br /> 16 GB for running application only<br />16 GB for publishing small extensions (&lt;1000 objects) to server<br />32-64 GB for publishing large extensions (&gt;1000 objects) to server</li>**Note** The memory for publishing extensions is recommended to ensure extensions publish in a reasonable amount of time. Publishing extensions with less memory is possible but it takes longer.</ul>|  
|[!INCLUDE[crm](../developer/includes/crm_md.md)] integration|<ul><li>Windows Identity Foundation.<br />For a list of supported [!INCLUDE[crm](../developer/includes/crm_md.md)] versions, refer to [Microsoft Dynamics 365 for Sales Integration Requirements](#microsoft-dataverse-and-dynamics-365-for-sales-integration).|  
|Additional software|<ul><li>Microsoft .NET 10.0</li><li>Microsoft .NET Framework 4.8 (required for report rendering and [!INCLUDE[adminshell](../developer/includes/adminshell.md)])</li><li>Windows PowerShell 7.6 (required for [Business Central Administration Shell](../administration/administration-shell.md))</ul>|  
|Additional information|[!INCLUDE[prodsetup](../developer/includes/prodsetup.md)] installs the following software if it's not already present on the target computer:<ul><li>Microsoft .NET Windows Server Hosting 10.0.14, which includes the .NET 10 runtime, ASP.NET Core 10 runtime, and ASP.NET Core Module for IIS.</li><li>Microsoft .NET 10.0</li><li>Microsoft .NET Framework 4.8</li><li>Windows Identity Foundation*</li><li>Report Builder for SQL Server 2019. If Report Builder for SQL Server 2016 is already installed, it updates to Report Builder for SQL Server 2019.</li><li>Windows PowerShell 7.6, unless another Windows PowerShell 7.x version is already installed.</li></ul>|  

\* Starting with update 18.1, Windows Identity Foundation is added to the product by NuGet. Setup doesn't install it.  

## <a name="WebServer"></a> [!INCLUDE[prod_short](../developer/includes/prod_short.md)] web server components

<!-- For operating systems, see the preceding note for the NST -->

|Specification|Requirement|  
|----|----|  
|Supported operating systems|[!INCLUDE[supported-windows-versions](../developer/includes/supported-windows-versions.md)]|
|Web server|<ul><li>Internet Information Services 10.</li></ul>|
|Additional software|<ul><li>Microsoft .NET 10.0</li></ul>|  
|Additional information|<ul><li>[!INCLUDE[prodsetup](../developer/includes/prodsetup.md)] installs the following software if it's not already present on the target computer.<ul><li>Microsoft .NET Windows Server Hosting 10.0.14, which includes the .NET 10 runtime, ASP.NET Core 10 runtime, and ASP.NET Core Module for IIS.</li><li>Microsoft .NET 10.0</li><li>Internet Information Services 10 is installed with the required features enabled.</li></ul></li><li>Learn more about configuring IIS in [Configuring IIS](configure-iis.md).</li></ul>|

## <a name="SQLReq"></a>[!INCLUDE[prod_short](../developer/includes/prod_short.md)] database components

The following table shows the minimum system requirements for [!INCLUDE[prod_short](../developer/includes/prod_short.md)] database components.  

<!-- SQL Server 2022 (and compat level 160) is out of mainstream support on Jan 11, 2028. -->

|Specification|Requirement|  
|----|-----|  
|Hardware resources|Learn more at [Hardware and Software Requirements for Installing SQL Server](https://go.microsoft.com/fwlink/?LinkId=622999). From this page, you can also access requirements for other versions of SQL Server.|  
|Database|<ul><li>Business Central supports database compatibility level 160 and 170 on SQL Server, Azure SQL Database, and Azure SQL Managed Instance. Learn more about  SQL Server Database compatibility levels at [ALTER DATABASE (Transact-SQL) Compatibility Level](/sql/t-sql/statements/alter-database-transact-sql-compatibility-level?view=sql-server-ver15&preserve-view=true).</li><li>If you use nonclustered columnstore (NCCI) indexes and deploy to Azure SQL Database, then the performance tier must be S3 or higher.</li><li>The **Full-text and Semantic Extractions for Search** feature is installed on the SQL Server instance.|  
|Service Packs and Cumulative Updates| Unless explicitly stated, all released Service Packs and Cumulative Updates of the above Microsoft SQL Server versions are supported. Always use the latest released Service Pack and Cumulative Update.|
|Additional information|[!INCLUDE[prodsetup](../developer/includes/prodsetup.md)] installs the following software if it's not already present on the target computer:<ul><li>SQL Server 2022 Express \(64-bit edition\) with **Full-text and Semantic Extractions for Search** feature.<br>If the operating system on the target computer doesn't support SQL Server 2022 Express, Setup displays a prerequisite warning. In this case, exit Setup. Then, update the operating system on the computer to one that supports SQL Server 2022 Express and run Setup again.</li><li>Report Builder for SQL Server 2022.<br><br> If Report Builder for SQL Server 2016 is already installed, it updates to Report Builder for SQL Server 2022.</li></ul>|  

## ADDITIONAL COMPONENTS AND FEATURES

## <a name="ADCS"></a> Automated Data Capture System  

The following table shows the minimum system requirements for Automated Data Capture System \(ADCS\) for [!INCLUDE[prod_short](../developer/includes/prod_short.md)].

|Specification|Requirement|  
|-----|-----|  
|Additional software|<ul><li>MSXML version 6.0.</li><li>Telnet or Microsoft Windows HyperTerminal.</li><li>VT100 Plug-in for each computer on which you install ADCS.</li><li>Microsoft Loopback Adapter.</li></ul>|  
|Additional information|<ul><li>VT100 Plug-in acts as a virtual Telnet server.</li><li>Starting with [!INCLUDE[prod_short](../developer/includes/prod_short.md)] 2020 release wave 1, the VT100 Plug-in for ADCS is no longer included on installation media. You can use VT100 Plug-in from previous releases. However, remember to test that it works properly.</li><li> HyperTerminal is no longer included with Windows.</li></ul>|  

## <a name="BusInboxOutlook"></a>Business inbox in Microsoft Outlook

The following table shows the minimum system requirements for using [!INCLUDE[prod_short](../developer/includes/prod_short.md)] as your business inbox in Outlook.

|Specification|Requirement|  
|-----|-----|
|Supported Outlook Applications |<ul><li>Outlook 2024</li><li>Outlook on the web</li></ul>|
|Supported Exchange Servers|<ul><li>Exchange Online</li><li>Exchange Server 2019<br />In deployments that use Exchange Server, the Exchange PowerShell endpoint must be accessible by [!INCLUDE[server](../developer/includes/server.md)].</li></ul>|
|Supported Authentication|<ul><li>The [!INCLUDE[server](../developer/includes/server.md)] must be configured to authenticate users using Microsoft Entra ID (recommended) or  NavUserPassword.<br /> Also, the [!INCLUDE[nav_web_md](../developer/includes/nav_web_md.md)] must be configured for Secure Sockets Layer (SSL). Learn more in [Configure Microsoft Entra authentication with OpenID Connect](../administration/authenticating-users-with-azure-ad-openid-connect.md) or [Authenticating users with NavUserPassword](../administration/authenticating-users-with-navuserpassword.md).</li></ul>|
|Supported Browsers|<ul><li>When using Outlook on the web, your computer must be running a supported browser listed in the [!INCLUDE[nav_web_md](../developer/includes/nav_web_md.md)] requirements.</li></ul>|

## <a name="CRM"></a>Microsoft Dataverse and Dynamics 365 for Sales integration

The following table shows the product version requirements for integrating Business Central online and on-premises with [!INCLUDE[cds_long_md.md](../developer/includes/cds_long_md.md)] and [!INCLUDE[crm](../developer/includes/crm_md.md)] online and on-premises.

|Specification|Requirement|  
|-----|-----|
|[!INCLUDE[cds_long_md.md](../developer/includes/cds_long_md.md)] and [!INCLUDE[crm](../developer/includes/crm_md.md)] online |One of the following authentication types:<ul><li>Office365 (modern, OAuth2 client secret based)<sup>2</sup></li><li>OAuth<sup>3</sup><br><br>For better security, use Office365 (modern, OAuth2 client secret based) instead of OAuth.</li>|
|Dynamics 365 Customer Engagement on-premises<br><br>**Note**: Not supported with [!INCLUDE[prod_short](../developer/includes/prod_short.md)] online|<ul><li>Dynamics 365 Customer Engagement version 9.0.2</li><li> One of the following authentication types:<ul><li>AD</li><li>IFD</li><li>OAuth<sup>3</sup></li></ul>|

<sup>2</sup> Requires the registration of a third party application in Azure AD. Learn more in [Register an application in Azure AD for connecting from Business Central to Dataverse](/dynamics365/business-central/admin-how-to-set-up-a-dynamics-crm-connection#to-register-an-application-in-azure-ad-for-connecting-from-business-central-to-dataverse).

<sup>3</sup> AD, IFD, and OAuth types are supported with on-premises version of Dynamics 365 Sales. OAuth and Office 365 (legacy – basic) and Office 365 (modern – MFA) authentication are supported for online versions of Dynamics 365 Sales. Learn more about authentication types at [Connection strings in XRM tooling to connect to Dynamics 365](https://msdn.microsoft.com/library/mt608573.aspx).

## Related information

[Welcome to the Developer and IT-Pro Help for Business Central](../index.md)  
[Product and Architecture Overview](product-and-architecture-overview.md)  
[Deployment](Deployment.md)  


[!INCLUDE [footer-banner](../includes/footer-banner.md)]
