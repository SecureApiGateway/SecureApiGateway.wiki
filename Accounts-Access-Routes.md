Accounts access routes include the following:
* [10 - Open Banking Account Access Consent](#10---open-banking-account-access-consent)
* [11 - Open Banking Account Access](#11---open-banking-account-access)
* [12 - Open Banking Account Access Multiple Routes](#12---open-banking-account-access-multiple-routes)

## 10 - Open Banking Account Access Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/aisp/account-access-consents`
* Filters chain:

| Filter name                                                                                                                                       | Type       | Applies on | Description                                                                                    |
|---------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------|
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                         |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                        | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens          |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                               | OOTB       | Request    | Checks the access token                                                                        |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the AISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier) | Scriptable | Request | Checks the access token grant type is allowed according to the configured value |
| [ProcessAccountConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processaccountconsent) | Scriptable | Request | Prepares account consent for Identity Cloud or IDM                                             |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                           | OOTB       | Request    | Adds host header for downstream Identity Cloud or IDM                                          |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/ClientCredentialsOAuth2ClientFilter.html)             | OOTB       | Request    | Adds the access token to the Identity Cloud or IDM request                                     |

## 11 - Open Banking Account Access

* Protected system: Resource Server
* Resources protected by the route: `/aisp/accounts`
* Filters chain:

| Filter name                                                                                                                                               | Type       | Applies on | Description                                                                                    |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------|
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                     | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                         |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                     |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                       | OOTB       | Request    | Checks the access token                                                                        |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the AISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/PolicyEnforcementFilter.html)                                             | OOTB       | Request    | Checks consent is authorised via Identity Cloud or AM authorization policy                     |
| [TranslateAccountsResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#translateaccountsresource) | Scriptable | Request    | Check permissions and accounts in authorization response from Identity Cloud or AM             |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                           | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                   | OOTB       | Request    | Adds host header for downstream resource server                                                |

## 12 - Open Banking Account Access Multiple Routes

* Protected system: Resource Server
* Resources protected by the route:
    * `/aisp/balances`
    * `/aisp/transactions`
    * `/aisp/beneficiaries`
    * `/aisp/direct-debits`
    * `/aisp/standing-orders`
    * `/aisp/products`
    * `/aisp/offers`
    * `/aisp/party`
    * `/aisp/scheduled-payments`
    * `/aisp/statements`
* Filters chain:

| Filter name                                                                                                                                               | Type       | Applies on | Description                                                                                    |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------|
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                     | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                         |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                     |
| [CertificateThumbprintFilter](https://backstage.forg<br/>erock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                        | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens          |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                       | OOTB       | Request    | Checks the access token                                                                        |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the AISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/PolicyEnforcementFilter.html)                                             | OOTB       | Request    | Checks consent is authorised via Identity Cloud or AM authorization policy                     |
| [TranslateAccountsResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#translateaccountsresource) | Scriptable | Request    | Check permissions and accounts in authorization response from Identity Cloud or AM             |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                           | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                   | OOTB       | Request    | Adds host header for downstream resource server                                                |
