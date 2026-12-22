---
title: "Using HTTPS and Certificates in Business Central Mobile App"
description: "Configure HTTPS and certificate trust for the Business Central mobile app. Learn which web endpoint to secure and when device trust needs attention."
ms.date: 12/09/2026
ms.topic: conceptual
author: SusanneWindfeldPedersen
ai-usage: ai-assisted
---

# HTTPS and certificates for the Business Central mobile app

The [!INCLUDE[nav_uni_app](includes/nav_uni_app_md.md)] requires HTTPS. For Business Central online, you don't configure the service's server certificate.

## Secure the on-premises web endpoint

For Business Central on-premises, configure HTTPS for the web endpoint that the mobile app connects to. The app uses your Business Central web client URL. For an IIS deployment, install the certificate on the web server and select it in the website's HTTPS binding. Configuring a certificate on the Business Central Server service tier alone doesn't configure this endpoint.

Use a valid TLS server certificate that covers the hostname in the URL and chains to a certification authority trusted by the device and app. When these requirements are met, users don't normally need to install a certificate manually. Learn more about HTTPS setup in [Configure SSL to secure the web client connection](../deployment/configure-ssl-web-client-connection.md).

Certificate configuration for the connection between the web server and the Business Central Server service tier is separate. Learn more about that connection in [Using security certificates with Business Central on-premises](../deployment/implement-security-certificates-production-environment.md).

## Check certificate trust on test devices

For a test environment that uses a self-signed certificate or a private certification authority, follow your device platform's certificate deployment and trust guidance. Installing a certificate alone might not establish TLS trust.

On iOS and iPadOS, manually installed root certificate profiles can require you to enable full trust. Learn more about this setting in [Trust manually installed certificate profiles](https://support.apple.com/en-us/102390).

On Android, whether an app trusts user-added certification authorities depends on its network security configuration. Learn more about platform trust settings in [Android network security configuration](https://developer.android.com/privacy-and-security/security-config). Confirm that your certificate configuration works with the Business Central app and OS versions you're testing.

> [!IMPORTANT]
> Use self-signed certificates only for testing, not in production. For production, use a valid certificate from a certification authority that the device and app trust.

## Related information

[Getting started developing for the Dynamics 365 Business Central mobile app](devenv-getting-started-developing-business-central-mobile-app.md)  
[Introducing the Dynamics 365 Business Central mobile app](devenv-Introducing-business-central-Mobile-App.md)  
