---
title: Supported Cipher Suites for Outgoing HTTPS Calls
description: Learn which TLS cipher suites Business Central online documents for outgoing HTTPS calls and how server certificates differ from client certificates.
ms.date: 12/10/2026
ms.topic: reference
author: jswymer
ms.author: jswymer
ms.reviewer: jswymer
ai-usage: ai-assisted
---

# Supported cipher suites in outgoing calls

The documented TLS configuration for outgoing HTTPS calls from [!INCLUDE[prod_short](includes/prod_short.md)] online includes TLS 1.2 and TLS 1.3. The tables in this article list the cipher suites specified by that configuration. Effective negotiation depends on the service and external endpoint configurations.

## HTTPS certificates and TLS negotiation

For an outgoing HTTPS call, the external endpoint presents its server certificate during the TLS handshake. You don't add that server certificate to the [HttpClient](methods-auto/httpclient/httpclient-data-type.md) instance. Use `HttpClient.AddCertificate` only when the external service requires certificate-based client authentication.

The client and external endpoint must negotiate a mutually supported TLS version and cipher suite. The server certificate must be compatible with the negotiated authentication method. If the peers can't negotiate compatible TLS parameters, the TLS handshake fails and the HTTP request can't complete. A compatible cipher suite alone doesn't establish trust in the server certificate.

## TLS 1.2 cipher suites

A TLS 1.2 cipher suite identifies the key exchange, authentication, encryption, and record-protection algorithms. The authentication column identifies the server-authentication algorithm, not the certificate issuer's signature algorithm or a requirement for client authentication.

The GCM suites use authenticated encryption with associated data (AEAD), without a separate record message authentication code (MAC). Their SHA256 or SHA384 suffix identifies the pseudorandom function (PRF) hash. The CBC suites use HMAC-SHA256 or HMAC-SHA384 for record authentication.

|Suite|Protocol|Key exchange algorithm|Authentication algorithm|Encryption algorithm|Record authentication and PRF hash|
|----|--------|----------------------|------------------------|--------------------|----------------------------------|
|TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384|TLS 1.2|ECDHE|ECDSA|AES_256_GCM|AEAD (GCM); PRF: SHA384|
|TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256|TLS 1.2|ECDHE|ECDSA|AES_128_GCM|AEAD (GCM); PRF: SHA256|
|TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384|TLS 1.2|ECDHE|RSA|AES_256_GCM|AEAD (GCM); PRF: SHA384|
|TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256|TLS 1.2|ECDHE|RSA|AES_128_GCM|AEAD (GCM); PRF: SHA256|
|TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384|TLS 1.2|ECDHE|ECDSA|AES_256_CBC|HMAC-SHA384; PRF: SHA384|
|TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256|TLS 1.2|ECDHE|ECDSA|AES_128_CBC|HMAC-SHA256; PRF: SHA256|
|TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384|TLS 1.2|ECDHE|RSA|AES_256_CBC|HMAC-SHA384; PRF: SHA384|
|TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256|TLS 1.2|ECDHE|RSA|AES_128_CBC|HMAC-SHA256; PRF: SHA256|

In the encryption column, the values identify the cipher, key size in bits, and mode. For example, `AES_256_GCM` means AES with a 256-bit key in GCM mode.

## TLS 1.3 cipher suites

TLS 1.3 cipher suites specify the AEAD algorithm and the hash used by the HMAC-based key derivation function (HKDF). They don't specify the key exchange or authentication algorithm. Those parameters are negotiated separately. GCM provides record authentication without a separate record HMAC.

|Suite|Protocol|Key exchange algorithm|Authentication algorithm|Encryption algorithm|Record authentication and HKDF hash|
|----|--------|----------------------|------------------------|--------------------|-----------------------------------|
|TLS_AES_256_GCM_SHA384|TLS 1.3|Not specified by the suite|Not specified by the suite|AES_256_GCM|AEAD (GCM); HKDF: SHA384|
|TLS_AES_128_GCM_SHA256|TLS 1.3|Not specified by the suite|Not specified by the suite|AES_128_GCM|AEAD (GCM); HKDF: SHA256|

## Related information

[Call external services with the HttpClient data type](devenv-httpclient.md)  
[HttpClient data type](methods-auto/httpclient/httpclient-data-type.md)  
[Programming in AL](devenv-programming-in-al.md)  
[Directives in AL](directives/devenv-directives-in-al.md)  
[AL essential methods](devenv-essential-al-methods.md)  
