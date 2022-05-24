The prebuilt routes for IG are located in the [securebanking-openbanking-demo](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-demo) repository. You can access them by navigating to config > 7.0 > obdemo-bank > ig > routes > routes-service.

These routes use a mix of OOTB [filters](https://backstage.forgerock.com/docs/ig/7.1/reference/Filters.html) and prebuilt [ScriptableFilters](IG-ScriptableFilters). 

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
+ Open Banking Specifications Reference: [Accounts Access v3.1.8](https://openbankinguk.github.io/read-write-api-site3/v3.1.8/resources-and-data-models/aisp/Accounts.html)

### 11 - Open Banking Account Access

+ Protected system: Resource Server

+ Resources protected by the route:
    + /aisp/accounts
    + /aisp/accounts/{{AccountId}}
    + /aisp/accounts/{{AccountId}}/balances
    + /aisp/accounts/{{AccountId}}/transactions
    + /aisp/accounts/{{AccountId}}/beneficiaries
    + /aisp/accounts/{{AccountId}}/direct-debits
    + /aisp/accounts/{{AccountId}}/standing-orders
    + /aisp/accounts/{{AccountId}}/product
    + /aisp/accounts/{{AccountId}}/offers
    + /aisp/accounts/{{AccountId}}/party
    + /aisp/accounts/{{AccountId}}/parties
    + /aisp/accounts/{{AccountId}}/scheduled-payments
    + /aisp/accounts/{{AccountId}}/statements
    + /aisp/accounts/{{AccountId}}/statements/{{StatementId}}
    + /aisp/accounts/{{AccountId}}/statements/{{StatementId}}/transactions
    + /aisp/accounts/{{AccountId}}/statements/{{StatementId}}/file

+ Filters chain

| Filter name                 | Type                 | Applies on  | Description                                                                                                                                  |
| --------------------------- | -------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| ObResponseCheck             | Scriptable           | Response    | Ensures that the response received from the resource server is compliant with the Opena Banking specifications                               |
| ParseCertificate            | Scriptable           | Request     | Extracts the client certificate from the given header name - default ssl-client-cert                                                         |
| CertificateRoleCheck        | Scriptable           | Request     | [Ensure client certificate includes AISP role](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/Filters#certificaterolecheck)                                                                                                 |
| UriPathRewriteFilter        | OOTB                 | Request     | [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7/reference/UriPathRewriteFilter.html#UriPathRewriteFilter)                   |
| OAuth2ResourceServerFilter  | OOTB                 | Request     | [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7/reference/OAuth2ResourceServerFilter.html#OAuth2ResourceServerFilter) |
| PolicyEnforcementFilter     | OOTB                 | Request     | [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7/reference/PolicyEnforcementFilter.html#PolicyEnforcementFilter)          |
| TranslateAccountsResource   | Scriptable           | Request     | Check permissions and accounts in authz response from AM                                                                                     |
| Prepare consent audit trail | Scriptable           | Request     | Prepares the consent audit trail in JSON format                                                                                              |
| HeaderFilter                | OOTB                 | Request     | [HeaderFilter](https://backstage.forgerock.com/docs/ig/7/reference/HeaderFilter.html#HeaderFilter)                                           |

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