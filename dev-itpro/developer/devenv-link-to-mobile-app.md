---
title: "Link to the Business Central Mobile App"
description: Learn how to construct a URL that opens the Business Central mobile app on a phone or tablet, and distribute the link to your users.
ms.date: 12/07/2026
ms.topic: how-to
author: jswymer
ms.author: jswymer
ms.reviewer: jswymer
ai-usage: ai-assisted
---
# Linking to the Dynamics 365 Business Central app

Create links that open the [!INCLUDE[d365fin_uni_app_md](includes/d365fin_uni_app_md.md)] on a phone or tablet. You can share these links with users by email or on a web page.

You must install the app on the target device. Installation registers the `ms-businesscentral` URI scheme. Invoking a link opens the installed app, which uses supported link parameters to select the connection and page context. Connection selection can depend on the app's sign-in and saved connection context.

## Construct a mobile app link

Start with the `ms-businesscentral` scheme and the hostname for the connection. Add query parameters to open a page, select a company, or specify other supported page context.

<!-- pointing to your [!INCLUDE[navnow](includes/navnow_md.md)] Web server.-->

The following pattern shows a link with an explicit hostname and optional query parameters. It doesn't describe tenant- or environment-specific connection paths.

```text
ms-businesscentral://<HostName>/[?<Parameter>=<Value>[&<Parameter>=<Value>]]
```

For the standard Business Central online service, use `businesscentral.dynamics.com` as the hostname. Specifying this hostname doesn't by itself select a tenant, environment, company, or page.

You can omit the hostname, as in `ms-businesscentral:///`. In that case, connection selection depends on the app's sign-in and saved connection context. Don't assume that a hostless link selects a particular server, tenant, or environment.

Use `%20` for spaces in parameter values. Start the query string with `?` and separate additional parameters with `&`. A mobile app link resembles a web client URL, but that doesn't mean that every web client feature or URL parameter works in the mobile app.

## Connection path compatibility

Earlier documentation used the following tenant and sandbox path form. This form is retained here for compatibility reference, not as a guarantee that every optional combination works with your mobile app and endpoint. For a link that must target a particular tenant or environment, use the connection path confirmed for your mobile app version and deployment.

<!--

```
ms-businesscentral://<hostname>[:<port>]
[/<instance>]/[?<parameter>=<value>[&<parameter>=<value>]]
```
-->

```
ms-businesscentral://[<hostname>][/<aadtenantid>][/sandbox]/[?<parameter>=<value>[&<parameter>=<value>]]
```

`[]` indicates an optional component in the notation. Don't type the square brackets. The legacy notation doesn't establish which combinations your mobile app and endpoint support.

`<>` indicates a placeholder for a value that you supply. Don't include the angle brackets in the address.

The following table retains the components and examples from that reference for connection paths, up to and including <!--`[/<port>]/` `[/<instance>]/`--> `[/sandbox]/`. The tenant and sandbox suffixes are compatibility-sensitive examples, not generally applicable routing instructions.

|Parameter|Description| Example |
|---------|-----------|---------|
|`hostname`|The server hostname for the connection. For standard Business Central online, use `businesscentral.dynamics.com`. In the custom-host examples, `businesscentral.mysolution.com` represents a server address configured by your solution provider. Replace it with the address supplied for your mobile app connection. For ISV Embed deployments, use the connection address supplied by the provider; don't assume that an arbitrary domain is a supported online or Embed endpoint. Hostless links depend on the app's connection context.|`ms-businesscentral://businesscentral.dynamics.com/`<br /><br />`ms-businesscentral:///`<br /><br />`ms-businesscentral://businesscentral.mysolution.com/`|
|`aadtenantid`|The legacy placeholder represents a Microsoft Entra tenant identifier, expressed as a GUID or domain name. Explicit tenant targeting is useful to delegated administrators, support personnel, and external accountants who work across organizations. Confirm the connection path for your app and endpoint before using this example. If you omit the tenant identifier, tenant selection depends on the app's sign-in and connection context. Don't rely on an omitted identifier to select a particular organization.|`ms-businesscentral://businesscentral.mysolution.com/mysolutionaadtenant.onmicrosoft.com`|
|`sandbox`|The `/sandbox/` form is retained as compatibility-sensitive reference. Don't treat it as a universal switch to any sandbox environment. Confirm the connection path for the mobile app version and endpoint you use before distributing the link.|`ms-businesscentral://businesscentral.dynamics.com/sandbox/`<br /><br />`ms-businesscentral://businesscentral.mysolution.com/sandbox/`|


<!--
|hostname|The onprem computer name, domain name, or IP address of the computer or server that hosts the [!INCLUDE[d365fin_long_md](includes/d365fin_long_md.md)] solution.| `ms-businesscentral://businesscentral.mysolution.com`<br /><br />`ms-businesscentral://192.168.0.254/`|
|port|The port number on which your [!INCLUDE[nav_web_server_instance_md](includes/nav_web_server_instance_md.md)] instance [!INCLUDE[d365fin_long_md](includes/d365fin_long_md.md)] solution runs. If not provided, the standard SSL port \(443\) is used.| `ms-businesscentral://businesscentral.mysolution.com:80/`<br /><br />`ms-businesscentral://192.168.0.254:80/`  |
|instance|The <!-  [!INCLUDE[nav_web_server_instance_md](includes/nav_web_server_instance_md.md)] instance [!INCLUDE[d365fin_long_md](includes/d365fin_long_md.md)] web server that you want to connect to.| `ms-businesscentral://businesscentral.mysolution.com:80/myserverinstance/`<br /><br />`ms-businesscentral://192.168.0.254:80/myserverinstance/`|
|Instance|The [!INCLUDE[nav_web_server_instance_md](includes/nav_web_server_instance_md.md)] instance that you want to connect to.| `dynamicsnav110`|

-->
## Add page context with query parameters

Use the following query parameters to request a page, record, filter, profile, company, or opening mode. The `customize` row provides a web client workflow for profile customization; it isn't a promise that native mobile customization is supported.

Custom-host examples require a compatible server address configured for your mobile connection. The example records and companies must exist in the target deployment. Replace placeholders with values for that connection.

|Parameter|Description| Example |
|---------|-----------|---------|
|`page`|The ID of the page to open. Page `21` is **Customer Card**.|`ms-businesscentral:///?page=21`<br /><br />`ms-businesscentral://businesscentral.mysolution.com/?page=21`|
|`bookmark`|An opaque record identifier generated by Business Central. On supported `Card`, `CardPart`, and `Document` pages, it identifies the displayed record. On supported `List`, `ListPart`, and `Worksheet` pages, it identifies the initial selected record. Worksheet pages are available on tablets, not phones. Learn more about page support in [Differences and limitations when developing pages for the Business Central mobile app](devenv-differences-and-limitations-developing-pages-business-central-mobile-app.md).<br /><br />Open the target record in the web client and copy its URL-encoded bookmark from the URL. Keep the corresponding page, company, and connection context. Replace `<Bookmark>` in these examples with the actual value for the Customer record on page `21`; don't construct a bookmark manually. Developers can also generate a record-specific URL with `System.GetUrl`. Learn more about URL generation in [System.GetUrl method](methods-auto/system/system-geturl-clienttype-string-objecttype-integer-table-boolean-method.md).|`ms-businesscentral:///?page=21&bookmark=<Bookmark>`<br /><br />`ms-businesscentral://businesscentral.mysolution.com/?page=21&bookmark=<Bookmark>`|
|`filter`|Restricts the records displayed on a page by values in one or more fields. Use the actual field names. These examples target page `9305`, **Sales Order List**, and filter on an order number or on a customer and location. Learn more about filter syntax in [Filtering data on the page](devenv-web-client-urls.md#Filtering).|`ms-businesscentral:///?page=9305&filter='No.'%20IS%20'1001'`<br /><br />`ms-businesscentral:///?page=9305&filter='Sell-to%20Customer%20No.'%20IS%20'10000'%20AND%20'Location%20Code'%20IS%20'BLUE'`<br /><br />`ms-businesscentral://businesscentral.mysolution.com/?page=9305&filter='No.'%20IS%20'1001'`<br /><br />`ms-businesscentral://businesscentral.mysolution.com/?page=9305&filter='Sell-to%20Customer%20No.'%20IS%20'10000'%20AND%20'Location%20Code'%20IS%20'BLUE'`|
|`profile`|The profile ID to open, such as `ACCOUNTANT`, `ORDER PROCESSOR`, or `BUSINESS MANAGER`. Current profiles use tenant scope and can be user-defined or extension-based. The server resolves the profile using the available profile identity; this URL parameter supplies only the profile ID.<ol><li>If an exact profile key is available and exists, the server uses it.</li><li>Otherwise, it uses a matching user-defined tenant profile when one is available.</li><li>Otherwise, if exactly one extension-based tenant profile has the specified ID, it uses that profile.</li><li>If multiple extension-based tenant profiles have the specified ID, the error `More than one profile has the ID '<ID>' within the Tenant scope.` appears.</li></ol>For an ID-only lookup, a user-defined tenant profile can satisfy the exact-key lookup. This URL syntax doesn't let you choose an extension by its app ID. Resolve ambiguous IDs before using the parameter.<br /><br />Earlier documentation checked system profiles first. System profiles are deprecated; that older lookup order doesn't apply to current profiles in tenant scope.|`ms-businesscentral:///?profile=BUSINESS%20MANAGER`<br /><br />`ms-businesscentral://businesscentral.mysolution.com/?profile=BUSINESS%20MANAGER`|
|`customize`|For profile customization, use the web client. Go to **Profiles (Roles)**, select the profile, and select **Edit** > **Customize pages**. Business Central opens the selected profile in a new browser tab for customization. Your account needs the `D365 PROFILE MGT` permission set or equivalent permissions. Learn more about this workflow in [Customize pages for profiles](/dynamics365/business-central/ui-personalization-manage).<br /><br />The web client reference describes the `customize` parameter, including the behavior of the default profile when `profile` is omitted. Learn more about that web client syntax in [Web client URL](devenv-web-client-urls.md#Parameters). This reference doesn't establish native mobile customization support.|Use the web client workflow.|
|`company`|The company name to target explicitly. If you omit `company`, the client uses its connection and user settings to choose a company. `CRONUS International Ltd.` is an example, not a universal default.|`ms-businesscentral:///?company=CRONUS%20International%20Ltd.`<br /><br />`ms-businesscentral://businesscentral.mysolution.com/?company=CRONUS%20International%20Ltd.`|
|`mode`|Requests the page's initial mode. `view` requests viewing; `edit` requests editing. The page's editability and supported page type can restrict these modes. `create` opens a blank supported page to create a new record. These examples request a new **Customer Card**. Don't add a bookmark to an example intended to create a new record. Learn more about mode restrictions in [Web client URL parameters](devenv-web-client-urls.md#Parameters).|`ms-businesscentral:///?page=21&mode=create`<br /><br />`ms-businesscentral://businesscentral.mysolution.com/?page=21&mode=create`|


<!--
|tenant    |The ID of the tenant that you want to connect to. If not provided, the default tenant is used.|`ms-businesscentral:///?tenant=mytenant2-1`|
-->

The query parameters can be in any order. However, the first parameter must be preceded by the `?` symbol, and any additional parameters must be preceded by the `&` symbol.

<!--
> [!NOTE]
> It is not possible to specify which client/device type to open up the URL in; the last used client will open up when clicking the URL.
-->

<!-- add for onprem
The URL `ms-businesscentral:///?page=21` or `ms-dynamicsnav:///?page=21` will open the server that you last connected to on the specified page.  -->


<!-- Add this as note in onprem

[!IMPORTANT]
The *ms-businesscentral or ms-dynamicsnav * scheme only translates to a secure server connection. Therefore the [!INCLUDE[nav_tablet](includes/nav_tablet_md.md)] and [!INCLUDE[nav_phone](includes/nav_phone_md.md)] must be exposed through an https connection. For more information, see [How to: Configure SSL to Secure the Connection to Microsoft Dynamics NAV Web Client].
-->

<!--
## Adding a user name to the URL
 The *ms-businesscentral* scheme also supports sending the user name in the URL for pre-filling the user name. The user must enter the password. To send the user name, you must URL encode the value and prefix the server address by using *\<encoded username>@*. Examples are as follows:

-   *ms-businesscentral://demouser%40mycompany.com@myserver/myinstance/*

-   *ms-businesscentral://user1:@myserver/myinstance/*

*ms-businesscentral://demouser%40businesscentral.dynamics.com

*ms-businesscentral://demouser%40businesscentral.mysolution.com@myserver/myinstance/*

*ms-businesscentral://user1:@myserver/myinstance/*



-   *ms-dynamicsnav://demouser%40mycompany.com@myserver/myinstance/*

-   *ms-dynamicsnav://user1:@myserver/myinstance/*


> [!IMPORTANT]
>  Don't share a user name in the URL. Use this technique only in demonstration scenarios and other instances where the accidental sharing of a URL doesn't compromise the system.

-->

## Related information  
[Web client URL](devenv-web-client-urls.md)  
[Introducing the Business Central mobile app](devenv-introducing-business-central-mobile-app.md)
