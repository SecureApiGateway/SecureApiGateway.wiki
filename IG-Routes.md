The prebuilt routes for IG are located in the [securebanking-openbanking-demo](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-demo) repository. You can access them by navigating to config > 7.0 > obdemo-bank > ig > routes > routes-service.

These routes use a mix of Out Of The Box (OOTB) [filters](https://backstage.forgerock.com/docs/ig/7.1/reference/Filters.html) and prebuilt [ScriptableFilters](IG-ScriptableFilters). 

The prebuilt routes fall into the following categories:
* [Discovery](#Discovery)
* [Dynamic registration](#Dynamic-registration)
* [Accounts access](#Accounts-access)
* [Payments](#Payments)
* [Token endpoint](#Token-endpoint)
* [Internal repo](#Internal-repo)
* [JWKMS](#JWKMS)

## Discovery

### 01 - Open Banking RS Metadata
ToDo

### 02 - Open Banking AS Metadata
ToDo

## Dynamic registration

### 03 - Open Banking AS Register
ToDo

## Accounts access
Open Banking Specifications Reference: [Accounts Access v3.1.8](https://openbankinguk.github.io/read-write-api-site3/v3.1.8/resources-and-data-models/aisp/Accounts.html)

### 11 - Open Banking Account Access

* Protected system: Resource Server
* Resources protected by the route: /aisp/accounts

* Filters chain

| Filter name                 | Type                 | Applies on  | Description                                                                                                                                  |
| --------------------------- | -------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| [ObResponseCheck](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ObResponseCheck)             | Scriptable           | Response    | Ensures the response received from the resource server is compliant with the Open Banking specifications                               |
| [ParseCertificate](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ParseCertificate)            | Scriptable           | Request     | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                         |
| [CertificateRoleCheck](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#CertificateRoleCheck)        | Scriptable           | Request     | Ensures the client certificate includes the AISP role                                                                                                 |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/UriPathRewriteFilter.html#UriPathRewriteFilter)       | OOTB                 | Request     | Removes the /rs base path for downstream resource server                   |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/OAuth2ResourceServerFilter.html#OAuth2ResourceServerFilter)  | OOTB                 | Request     | Checks the access token |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/PolicyEnforcementFilter.html#PolicyEnforcementFilter)     | OOTB                 | Request     | Checks consent is authorised via Identity Cloud or AM authorization policy          |
| [TranslateAccountsResource](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#TranslateAccountsResource)   | Scriptable           | Request     | Check permissions and accounts in authorization response from Identity Cloud or AM                                                                                     |
| [AuditConsent](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#AuditConsent) | Scriptable           | Request     | Prepares the consent audit trail in JSON format                                                                                              |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/HeaderFilter.html#HeaderFilter)                | OOTB                 | Request     | Adds host header for downstream resource server                                           |

### 12 - Open Banking Account Access multiple routes

+ Protected system: Resource Server

+ Resources protected by the route:
    + /aisp/balances
    + /aisp/transactions
    + /aisp/beneficiaries
    + /aisp/direct-debits
    + /aisp/standing-orders
    + /aisp/products
    + /aisp/offers
    + /aisp/party
    + /aisp/scheduled-payments
    + /aisp/statements

+ Filters chain

| Filter name                 | Type                 | Applies on  | Description                                                                                                                                  |
| --------------------------- | -------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| ObResponseCheck             | Scriptable           | Response    | Ensures that the response received from the resource server is compliant with the Opena Banking specifications                               |
| ParseCertificate            | Scriptable           | Request     | Extracts the client certificate from the given header name - default ssl-client-cert                                                         |
| CertificateRoleCheck        | Scriptable           | Request     | Ensure client certificate includes AISP role                                                                                                 |
| UriPathRewriteFilter        | OOTB                 | Request     | [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7/reference/UriPathRewriteFilter.html#UriPathRewriteFilter)                   |
| OAuth2ResourceServerFilter  | OOTB                 | Request     | [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7/reference/OAuth2ResourceServerFilter.html#OAuth2ResourceServerFilter) |
| PolicyEnforcementFilter     | OOTB                 | Request     | [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7/reference/PolicyEnforcementFilter.html#PolicyEnforcementFilter)          |
| TranslateAccountsResource   | Scriptable           | Request     | Check permissions and accounts in authz response from AM                                                                                     |
| Prepare consent audit trail | Scriptable           | Request     | Prepares the consent audit trail in JSON format                                                                                              |
| HeaderFilter                | OOTB                 | Request     | [HeaderFilter](https://backstage.forgerock.com/docs/ig/7/reference/HeaderFilter.html#HeaderFilter)                                           |

## Payments

### 30 - Open Banking RS Payment Consent
+ Protected system: IDM

+ Resources protected by the route:
    + /pisp/domestic-payment-consents((?!funds-confirmation).)*$')

+ Filters chain

| Filter name                         | Type                 | Applies on  | Description                                                                                                                                  |
| ----------------------------------- | -------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| ObResponseCheck                     | Scriptable           | Response    | Ensures that the response received from the resource server is compliant with the Opena Banking specifications                               |
| ParseCertificate                    | Scriptable           | Request     | Extracts the client certificate from the given header name - default ssl-client-cert                                                         |
| CertificateRoleCheck                | Scriptable           | Request     | Ensure client certificate includes AISP role                                                                                                 |
| CertificateThumbprintFilter         | OOTB                 | Request     | [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/CertificateThumbprintFilter.html)                        |
| OAuth2ResourceServerFilter          | OOTB                 | Request     | [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7/reference/OAuth2ResourceServerFilter.html#OAuth2ResourceServerFilter) |
| ProcessPaymentConsent               | Scriptable           | Request     | Prepares the request for IDM depending on the request method. On POST will prepare the create operation and on GET te query                  |
| Prepare consent audit trail         | Scriptable           | Request     | Prepares the consent audit trail in JSON format                                                                                              |
| HeaderFilter                        | OOTB                 | Request     | [HeaderFilter](https://backstage.forgerock.com/docs/ig/7/reference/HeaderFilter.html#HeaderFilter)                                           |
| ClientCredentialsOAuth2ClientFilter | OOTB                 | Request     | [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7/reference/ClientCredentialsOAuth2ClientFilter.html#ClientCredentialsOAuth2ClientFilter) |

### 31 - Open Banking Domestic Payment Submission
+ Protected system: Resource Server

+ Resources protected by the route:
    + /pisp/domestic-payment-consents((?!funds-confirmation).)*$')

+ Filters chain

| Filter name                         | Type                 | Applies on  | Description                                                                                                                                  |
| ----------------------------------- | -------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| ObResponseCheck                     | Scriptable           | Response    | Ensures that the response received from the resource server is compliant with the Opena Banking specifications                               |
| ParseCertificate                    | Scriptable           | Request     | Extracts the client certificate from the given header name - default ssl-client-cert                                                         |
| CertificateRoleCheck                | Scriptable           | Request     | Ensure client certificate includes AISP role                                                                                                 |
| CertificateThumbprintFilter         | OOTB                 | Request     | [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/CertificateThumbprintFilter.html)                        |
| OAuth2ResourceServerFilter          | OOTB                 | Request     | [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7/reference/OAuth2ResourceServerFilter.html#OAuth2ResourceServerFilter) |
| ProcessPaymentConsent               | Scriptable           | Request     | Prepares the request for IDM depending on the request method. On POST will prepare the create operation and on GET te query                  |
| Prepare consent audit trail         | Scriptable           | Request     | Prepares the consent audit trail in JSON format                                                                                              |
| HeaderFilter                        | OOTB                 | Request     | [HeaderFilter](https://backstage.forgerock.com/docs/ig/7/reference/HeaderFilter.html#HeaderFilter)                                           |
| ClientCredentialsOAuth2ClientFilter | OOTB                 | Request     | [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7/reference/ClientCredentialsOAuth2ClientFilter.html#ClientCredentialsOAuth2ClientFilter) |

## Token endpoint

### 54 - Open Banking OAuth2 token endpoint
ToDo

## Internal repo

### 60 - Internal Repo Route for Remote Consent Service
ToDo

## JWKMS

### 70 - OB JWKMS
ToDo

### 71 - API Client Onboarding - Create Certs
ToDo

### 72 - API client onboarding - generate test SSA
ToDo

### 73 - Test TPP signing service
ToDo

### 74 - API Client Onboarding - Extract TLS Cert
ToDo

### 75 - JWK set service for test JWT issuer
ToDo

### 80 - Open Banking JWKS Proxy
ToDo