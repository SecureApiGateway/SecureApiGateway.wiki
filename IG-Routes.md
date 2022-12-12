The prebuilt routes for IG are located in the [securebanking-openbanking-uk-gateway](https://github.com/SecureApiGateway/securebanking-openbanking-uk-gateway) repository. You can access them by navigating to config > 7.1.0 > securebanking > ig > routes > routes-service.

These routes use a mix of Out Of The Box (OOTB) [filters](https://backstage.forgerock.com/docs/ig/7.2/reference/Filters.html) and prebuilt [ScriptableFilters](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts/#ScriptableFilters), and OOTB [handlers](https://backstage.forgerock.com/docs/ig/7.2/reference/Handlers.html) and prebuilt [ScriptableHandlers](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts/#ScriptableHandlers). 

The prebuilt routes fall into the following categories:
* [Discovery](#Discovery)
* [Dynamic client registration](#Dynamic-client-registration)
* [Accounts access](#Accounts-access)
* [Payments](#Payments)
* [Token endpoint](#Token-endpoint)
* [Internal repo](#Internal-repo)
* [JWKMS](#JWKMS)

## Discovery

### 01 - Open Banking RS Metadata

* Protected system: Resource Server
* Resources protected by the route: `/discovery`
* Filters chain:

| Filter name                                                                                                                     | Type       | Applies on | Description                                             |
|---------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------|
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                         | OOTB       | Response   | Adjusts the inbound URL to the resource server base URL |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                         | OOTB       | Request    | Adds host header to downstream request                  |
| [FilterRSUrls](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#FilterRSUrls) | Scriptable | Request    | Adjusts RS endpoints to IG protected URLs               |


### 02 - Open Banking AS Metadata

* Protected system: Identity Cloud or AM
* Resources protected by the route: `/.well-known/openid-configuration`
* Filters chain:

| Filter name                                                                                                                           | Type       | Applies on | Description                                   |
|---------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-----------------------------------------------|
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                               | OOTB       | Request    | Sets host header for downstream request       |

### 99 - OBIE AS General

* Protected system: Identity Cloud or AM
* Resources protected by the route: `/am`
* Filters chain:

| Filter name                                                                             | Type | Applies on | Description                            |
|-----------------------------------------------------------------------------------------|------|------------|----------------------------------------|
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html) | OOTB | Request    | Adds host header to downstream request |


## Dynamic client registration

### 03 - Open Banking DCR - Dynamic Client Registration

* Protected system: Identity Cloud or AM
* Resources protected by the route: `/register`
* Filters chain:

| Filter name                                                                                                                                   | Type       | Applies on | Description                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------|
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                       | OOTB       | Response   | Enforces response content type as application/json                                                   |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)       | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`) |
| [ProcessRegistration](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessRegistration) | Scriptable | Request    | Pre-processes the registration request                                                               |
| [SSAVerifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#SSAVerifier)                 | Scriptable | Request    | Verifies the SSA signature (Identity Cloud and AM cannot process non-conformant Open Banking SSAs)   |
| [CreateApiClient](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CreateApiClient)         | Scriptable | Request    | Registers the TPP organisation and OAuth 2.0 client in Identity Cloud or IDM                         |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                       | OOTB       | Request    | Sets host header for downstream request                                                              |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/ClientCredentialsOAuth2ClientFilter.html)         | OOTB       | Request    | Fetches the access token for dynamic client registration                                             |

## Accounts access

### 10 - Open Banking Account Access Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/aisp/account-access-consents`
* Filters chain:

| Filter name                                                                                                                                       | Type       | Applies on | Description                                                                                    |
|---------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------|
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                         |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`) |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)   | Scriptable | Request    | Ensures the client certificate includes the AISP role                                          |
| [CertificateThumbprintFilter](https://backstage.forg<br/>erock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                        | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens          |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                               | OOTB       | Request    | Checks the access token                                                                        |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier) | Scriptable | Request | Checks the access token grant type is allowed according to the configured value |
| [ProcessAccountConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessAccountConsent) | Scriptable | Request | Prepares account consent for Identity Cloud or IDM                                             |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                           | OOTB       | Request    | Adds host header for downstream Identity Cloud or IDM                                          |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/ClientCredentialsOAuth2ClientFilter.html)             | OOTB       | Request    | Adds the access token to the Identity Cloud or IDM request                                     |

### 11 - Open Banking Account Access

* Protected system: Resource Server
* Resources protected by the route: `/aisp/accounts`
* Filters chain:

| Filter name                                                                                                                                               | Type       | Applies on | Description                                                                                    |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------|
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                     | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                         |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                   | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`) |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)           | Scriptable | Request    | Ensures the client certificate includes the AISP role                                          |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                     |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                       | OOTB       | Request    | Checks the access token                                                                        |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                             | OOTB       | Request    | Checks consent is authorised via Identity Cloud or AM authorization policy                     |
| [TranslateAccountsResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#TranslateAccountsResource) | Scriptable | Request    | Check permissions and accounts in authorization response from Identity Cloud or AM             |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                           | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                   | OOTB       | Request    | Adds host header for downstream resource server                                                |

### 12 - Open Banking Account Access Multiple Routes

* Protected system: Resource Server
* Resources protected by the route:
    * /aisp/balances
    * /aisp/transactions
    * /aisp/beneficiaries
    * /aisp/direct-debits
    * /aisp/standing-orders
    * /aisp/products
    * /aisp/offers
    * /aisp/party
    * /aisp/scheduled-payments
    * /aisp/statements
* Filters chain:

| Filter name                                                                                                                                               | Type       | Applies on | Description                                                                                    |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------|
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                     | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                         |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                   | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`) |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)           | Scriptable | Request    | Ensures the client certificate includes the AISP role                                          |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                     |
| [CertificateThumbprintFilter](https://backstage.forg<br/>erock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                        | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens          |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                       | OOTB       | Request    | Checks the access token                                                                        |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                             | OOTB       | Request    | Checks consent is authorised via Identity Cloud or AM authorization policy                     |
| [TranslateAccountsResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#TranslateAccountsResource) | Scriptable | Request    | Check permissions and accounts in authorization response from Identity Cloud or AM             |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                           | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                   | OOTB       | Request    | Adds host header for downstream resource server                                                |

## Payments

### 30 - Open Banking RS Domestic Payment Consent Funds Confirmation
* Protected system: Resource Server
* Resources protected by the route: /pisp/domestic-payment-consents/.*/funds-confirmation$
* Filters chain:

| Filter name                                                                                                                                                                                               | Type       | Applies on | Description                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                                                                       | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                                                                     | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                                                                   | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)  |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                                                           | Scriptable | Request    | Ensures the client certificate includes the PISP role                                           |
| [CertificateThumbprintFilter](https://backstage.forg<br/>erock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                        | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens          |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                                                                       | OOTB       | Request    | Checks the access token                                                                         |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent)                                         | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID        |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                                                             | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy |
| [TranslateDomesticPaymentFundsConfirmationResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#TranslateDomesticPaymentFundsConfirmationResource) | Scriptable | Request    | Adjusts URL for downstream resource server                                                      |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                                                           | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                                                                   | OOTB       | Request    | Adds host header for downstream resource server                                                 |


### 31 - Open Banking RS Domestic Payment Consent
* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/domestic-payment-consents((?!funds-confirmation).)*$`
* Filters chain:

| Filter name                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                                |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)   | Scriptable | Request    | Ensures the client certificate includes the AISP role                                                                                                         |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [CalculateResponseElementsInRS](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#calculateresponseelementsinrs) | Scriptable | Request    | Makes a call to the RS CalculateElements controller to enrich the consent object with charges and/or exchange rate information                                  | 
| [ProcessPaymentConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessPaymentConsent) | Scriptable | Request    | Prepares the request for Identity Cloud or IDM depending on the request method. On POST, it will prepare the create operation and on GET, the query operation |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/ClientCredentialsOAuth2ClientFilter.html)             | OOTB       | Request    | Adds the access token to the Identity Cloud or IDM request                                                                                                    |

### 32 - Open Banking Domestic Payment Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-payments$`
* Filters chain:

| Filter name                                                                                                                                     | Type       | Applies on | Description                                                                                                                                          |
|-------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [ConsumeThePaymentIntent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters/_edit#consumethepaymentintent) | Scriptable | Response   | Changes the payment intent status to Consumed |
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)             | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)           | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)         | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                       |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck) | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                             | OOTB       | Request    | Checks the access token                                                                                                                              |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)     | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                         | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#EncodeInitiation)         | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                   | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy                                                      |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                 | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                         | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |

### 33 - Open Banking Domestic Payment Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-payments`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)  |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                           |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent) | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID        |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                     | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |

### 35 - Open Banking RS Scheduled Payment Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/domestic-scheduled-payment-consents((?!funds-confirmation).)*$`
* Filters chain:

| Filter name                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [ScheduledPaymentExecutionTimeVerification](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters/_edit#scheduledpaymentexecutiontimeverification) | Scriptable | Request    | Validates if the requestedExecutionDateTime parameter in the payload contains a valid date |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                                |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                         |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [CalculateResponseElementsInRS](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#calculateresponseelementsinrs) | Scriptable | Request    | Makes a call to the RS CalculateElements controller to enrich the consent object with charges and/or exchange rate information                                  | 
| [ProcessPaymentConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessPaymentConsent) | Scriptable | Request    | Prepares the request for Identity Cloud or IDM depending on the request method. On POST, it will prepare the create operation and on GET, the query operation |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/ClientCredentialsOAuth2ClientFilter.html)             | OOTB       | Request    | Adds the access token to the Identity Cloud or IDM request                                                                                                    |

### 36 - Open Banking Domestic Scheduled Payment Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-scheduled-payments$`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                                                                          |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [ConsumeThePaymentIntent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters/_edit#consumethepaymentintent) | Scriptable | Response   | Changes the payment intent status to Consumed |
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                               | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                       |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                                                                              |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)                       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#EncodeInitiation)                           | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                     | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent) | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID                                                             |
| [TranslatePaymentResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#TranslatePaymentResource)           | Scriptable | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |

### 37 - Open Banking Domestic Scheduled Payment Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-scheduled-payments`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)  |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                           |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent) | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID        |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                     | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |

### 40 - Open Banking RS Domestic Standing Order Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/domestic-standing-order-consents`
* Filters chain:

| Filter name                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                                |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                         |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [CalculateResponseElementsInRS](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#calculateresponseelementsinrs) | Scriptable | Request    | Makes a call to the RS CalculateElements controller to enrich the consent object with charges and/or exchange rate information                                  | 
| [CheckFrequencyValue](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CheckFrequencyValue)                         | Scriptable | Request    | Validates if the current request entity contains a valid value for the Frequency field |
| [ProcessPaymentConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessPaymentConsent) | Scriptable | Request    | Prepares the request for Identity Cloud or IDM depending on the request method. On POST, it will prepare the create operation and on GET, the query operation |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/ClientCredentialsOAuth2ClientFilter.html)             | OOTB       | Request    | Adds the access token to the Identity Cloud or IDM request                                                                                                    |

### 41 - Open Banking Domestic Standing Order Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-standing-orders$`
* Filters chain:

| Filter name                                                                                                                                                           | Type       | Applies on | Description                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [ConsumeThePaymentIntent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters/_edit#consumethepaymentintent) | Scriptable | Response   | Changes the payment intent status to Consumed |
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                                   | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                                 | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                               | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                       |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                       | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                                   | OOTB       | Request    | Checks the access token                                                                                                                              |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)                           | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [CheckFrequencyValue](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CheckFrequencyValue)                         | Scriptable | Request    | Validates if the current request entity contains a valid value for the Frequency field |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                               | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#EncodeInitiation)                               | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#SaveIntentIdOnAttributesContext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context                                                               |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                         | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent)     | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID                                                             |
| [TranslatePaymentResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#TranslatePaymentResource)               | Scriptable | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                       | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                               | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |

### 42 - Open Banking Domestic Standing Order Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-standing-orders`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)  |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                           |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent) | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID        |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                     | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |

### 45 - Open Banking International Payment Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/international-payment-consents`
* Filters chain:

| Filter name                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                                |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                         |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [CalculateResponseElementsInRS](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#calculateresponseelementsinrs) | Scriptable | Request    | Makes a call to the RS CalculateElements controller to enrich the consent object with charges and/or exchange rate information                                  | 
| [ProcessPaymentConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessPaymentConsent) | Scriptable | Request    | Prepares the request for Identity Cloud or IDM depending on the request method. On POST, it will prepare the create operation and on GET, the query operation |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/ClientCredentialsOAuth2ClientFilter.html)             | OOTB       | Request    | Adds the access token to the Identity Cloud or IDM request                                                                                                    |

### 46 - Open Banking International Payment Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/international-payments$`
* Filters chain:

| Filter name                                                                                                                                                           | Type       | Applies on | Description                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [ConsumeThePaymentIntent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters/_edit#consumethepaymentintent) | Scriptable | Response   | Changes the payment intent status to Consumed |
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                                   | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                                 | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                               | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                       |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                       | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                                   | OOTB       | Request    | Checks the access token                                                                                                                              |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)                           | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                               | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#EncodeInitiation)                               | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#SaveIntentIdOnAttributesContext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context                                                               |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                         | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent)     | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID                                                             |
| [TranslatePaymentResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#TranslatePaymentResource)               | Scriptable | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                       | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                               | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |

### 47 - Open Banking International Payment Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/international-payments`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)  |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                           |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent) | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID        |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                     | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |

### 48 - Open Banking RS International Payment Funds Confirmation
* Protected system: Resource Server
* Resources protected by the route: /pisp/international-payment-consents/.*/funds-confirmation$
* Filters chain:

| Filter name                                                                                                                                                                                               | Type       | Applies on | Description                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                                                                       | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                                                                     | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                                                                   | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)  |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                                                           | Scriptable | Request    | Ensures the client certificate includes the PISP role                                           |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                                                                       | OOTB       | Request    | Checks the access token                                                                         |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent)                                         | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID        |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                                                             | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy |
| [TranslateDomesticPaymentFundsConfirmationResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#TranslateDomesticPaymentFundsConfirmationResource) | Scriptable | Request    | Adjusts URL for downstream resource server                                                      |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                                                           | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                                                                   | OOTB       | Request    | Adds host header for downstream resource server                                                 |

### 50 - Open Banking International Scheduled Payment Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/international-scheduled-payment-consents`
* Filters chain:

| Filter name                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                                |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                         |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [CalculateResponseElementsInRS](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#calculateresponseelementsinrs) | Scriptable | Request    | Makes a call to the RS CalculateElements controller to enrich the consent object with charges and/or exchange rate informationn                                  | 
| [ScheduledPaymentExecutionTimeVerification](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters/_edit#scheduledpaymentexecutiontimeverification) | Scriptable | Request    | Validates if the requestedExecutionDateTime parameter in the payload contains a valid date |
| [ProcessPaymentConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessPaymentConsent) | Scriptable | Request    | Prepares the request for Identity Cloud or IDM depending on the request method. On POST, it will prepare the create operation and on GET, the query operation |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/ClientCredentialsOAuth2ClientFilter.html)             | OOTB       | Request    | Adds the access token to the Identity Cloud or IDM request                                                                                                    |


### 51 - Open Banking International Scheduled Payment Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/international-scheduled-payments$`
* Filters chain:

| Filter name                                                                                                                                                           | Type       | Applies on | Description                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [ConsumeThePaymentIntent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters/_edit#consumethepaymentintent) | Scriptable | Response   | Changes the payment intent status to Consumed |
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                                   | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                                 | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                               | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                       |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                       | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                 | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                    |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                                   | OOTB       | Request    | Checks the access token                                                                                                                              |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)                           | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                               | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#EncodeInitiation)                               | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#SaveIntentIdOnAttributesContext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context                                                               |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                         | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent)     | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID                                                             |
| [TranslatePaymentResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#TranslatePaymentResource)               | Scriptable | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                       | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                               | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |

### 52 - Open Banking International Scheduled Payment Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/international-scheduled-payments`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)  |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                           |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                 | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                    |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent) | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID        |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                     | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |

### 53 - Open Banking RS International Scheduled Payment Funds Confirmation
* Protected system: Resource Server
* Resources protected by the route: /pisp/international-scheduled-payment-consents/.*/funds-confirmation$
* Filters chain:

| Filter name                                                                                                                                                                                               | Type       | Applies on | Description                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                                                                       | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                                                                     | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                                                                   | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)  |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                                                           | Scriptable | Request    | Ensures the client certificate includes the PISP role                                           |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                 | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                    |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                                                                       | OOTB       | Request    | Checks the access token                                                                         |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent)                                         | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID        |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                                                             | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy |
| [TranslateDomesticPaymentFundsConfirmationResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#TranslateDomesticPaymentFundsConfirmationResource) | Scriptable | Request    | Adjusts URL for downstream resource server                                                      |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                                                           | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                                                                   | OOTB       | Request    | Adds host header for downstream resource server                                                 |

### 55 - Open Banking International Standing Order Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/international-standing-order-consents`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                                |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                         |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)                       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [CalculateResponseElementsInRS](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#calculateresponseelementsinrs) | Scriptable | Request    | Makes a call to the RS CalculateElements controller to enrich the consent object with charges and/or exchange rate information                                  | 
| [CheckFrequencyValue](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CheckFrequencyValue)                         | Scriptable | Request    | Validates if the current request entity contains a valid value for the Frequency field |
| [ProcessPaymentConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessPaymentConsent)                 | Scriptable | Request    | Prepares the request for Identity Cloud or IDM depending on the request method. On POST, it will prepare the create operation and on GET, the query operation |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/ClientCredentialsOAuth2ClientFilter.html)                             | OOTB       | Request    | Adds the access token to the Identity Cloud or IDM request                                                                                                    |

### 56 - Open Banking International Standing Orders Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/international-standing-orders$`
* Filters chain:

| Filter name                                                                                                                                                           | Type       | Applies on | Description                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [ConsumeThePaymentIntent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters/_edit#consumethepaymentintent) | Scriptable | Response   | Changes the payment intent status to Consumed |
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                                   | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                                 | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                               | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                       |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                       | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                 | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                    |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                                   | OOTB       | Request    | Checks the access token                                                                                                                              |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)                           | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [CheckFrequencyValue](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CheckFrequencyValue)                         | Scriptable | Request    | Validates if the current request entity contains a valid value for the Frequency field |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                               | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#EncodeInitiation)                               | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#SaveIntentIdOnAttributesContext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context                                                               |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                         | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent)     | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID                                                             |
| [TranslatePaymentResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#TranslatePaymentResource)               | Scriptable | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                       | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                               | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |


### 57 - Open Banking International Standing Orders Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/international-standing-orders`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)  |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                           |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                 | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                    |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent) | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID        |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                     | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |

### 58 - Open Banking File Payment Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/file-payment-consents`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                                |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                         |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)                       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [CalculateResponseElementsInRS](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#calculateresponseelementsinrs) | Scriptable | Request    | Makes a call to the RS CalculateElements controller to enrich the consent object with charges and/or exchange rate information                                  | 
| [ProcessPaymentConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessPaymentConsent)                 | Scriptable | Request    | Prepares the request for Identity Cloud or IDM depending on the request method. On POST, it will prepare the create operation and on GET, the query operation |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/ClientCredentialsOAuth2ClientFilter.html)                             | OOTB       | Request    | Adds the access token to the Identity Cloud or IDM request                                                                                                    |


### 59 - Open Banking File Payment Consent Submission

This route is used to patch IDM with the content of the JSON / XML file payment content.

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/file-payment-consents`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                                |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                         |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)                       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [Validate File](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#validatefileconsent) | Scriptable | Request    | Sends an asynchronous request to the RS backend in order to validate the XML or JSON file payment file content                                  | 
| [Patch File Consent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/patchfileconsent) | Scriptable | Request    | Sends an asynchronous request to Identity Cloud or IDM to patch a file payment consent with the status AwaitingAuthorisation                                  | 

### 60 - Open Banking File Payment Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/file-payments$`
* Filters chain:

| Filter name                                                                                                                                                           | Type       | Applies on | Description                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [ConsumeThePaymentIntent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters/_edit#consumethepaymentintent) | Scriptable | Response   | Changes the payment intent status to Consumed |
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                                   | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                                 | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                               | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                       |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                       | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                                   | OOTB       | Request    | Checks the access token                                                                                                                              |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)                           | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                               | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#EncodeInitiation)                               | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#SaveIntentIdOnAttributesContext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context                                                               |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                         | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent)     | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID                                                             |
| [TranslatePaymentResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#TranslatePaymentResource)               | Scriptable | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                       | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                               | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |


### 61 - Open Banking File Payment Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/file-payments`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)  |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                           |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent) | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID        |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                     | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |


### 62 - Open Banking Domestic VRP Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/domestic-vrp-consents`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                                |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                         |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)                       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [CalculateResponseElementsInRS](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#calculateresponseelementsinrs) | Scriptable | Request    | Makes a call to the RS CalculateElements controller to enrich the consent object with charges and/or exchange rate information                                  | 
| [ProcessPaymentConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessPaymentConsent)                 | Scriptable | Request    | Prepares the request for Identity Cloud or IDM depending on the request method. On POST, it will prepare the create operation and on GET, the query operation |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/ClientCredentialsOAuth2ClientFilter.html)                             | OOTB       | Request    | Adds the access token to the Identity Cloud or IDM request                                                                                                    |

### 63 - Open Banking RS Domestic VRP Consent Funds Confirmation
* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-vrp-consents/.*/funds-confirmation$`
* Filters chain:

| Filter name                                                                                                                                                                                               | Type       | Applies on | Description                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                                                                       | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                                                                     | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                                                                   | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)  |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                                                           | Scriptable | Request    | Ensures the client certificate includes the PISP role                                           |
| [CertificateThumbprintFilter](https://backstage.forg<br/>erock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                        | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens          |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                                                                       | OOTB       | Request    | Checks the access token                                                                         |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent)                                         | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID        |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                                                             | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy |
| [TranslateDomesticPaymentFundsConfirmationResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#TranslateDomesticPaymentFundsConfirmationResource) | Scriptable | Request    | Adjusts URL for downstream resource server                                                      |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                                                           | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                                                                   | OOTB       | Request    | Adds host header for downstream resource server  

### 64 - Open Banking VRPs Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-vrps$`
* Filters chain:

| Filter name                                                                                                                                                           | Type       | Applies on | Description                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [ConsumeThePaymentIntent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters/_edit#consumethepaymentintent) | Scriptable | Response   | Changes the payment intent status to Consumed |
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                                   | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                                 | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                               | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)                                                       |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                       | Scriptable | Request    | Ensures the client certificate includes the PISP role                                                                                                |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                                   | OOTB       | Request    | Checks the access token                                                                                                                              |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ProcessDetachedSig)                           | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                               | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#EncodeInitiation)                               | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#SaveIntentIdOnAttributesContext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context                                                               |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                         | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent)     | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID                                                             |
| [TranslatePaymentResource](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#TranslatePaymentResource)               | Scriptable | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                       | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                               | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |


### 66 - Open Banking Domestic VRPs Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-vrps`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddDetachedSig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate)                           | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`)  |
| [CertificateRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#CertificateRoleCheck)                   | Scriptable | Request    | Ensures the client certificate includes the PISP role                                           |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent) | Scriptable | Request    | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID        |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/PolicyEnforcementFilter.html)                                                     | OOTB       | Request    | Checks payment request against authorised consent via Identity Cloud or AM authorization policy |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AuditConsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |


## Token endpoint

### 54 - Open Banking OAuth 2.0 Token Endpoint

* Protected system: Identity Cloud or AM
* Resources protected by the route: `/access_token`
* Filters chain:

| Filter name                                                                                                                                           | Type       | Applies on | Description                                                                                                              |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|--------------------------------------------------------------------------------------------------------------------------|
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ObResponseCheck)                 | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                   |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                               | OOTB       | Request    | Adds host header to downstream request                                                                                   |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/CertificateThumbprintFilter.html)                                 | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                    |
| [AddCnf](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddCnf)                                   | Scriptable | Request    | Adds the extracted certificate thumbprint to the token request                                                           |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/ClientCredentialsOAuth2ClientFilter.html)                 | OOTB       | Request    | Adds the gateway access token to the request (custom AT modification script checks access token to enforce route via IG) |
| [AddGatewayAuthorization](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#AddGatewayAuthorization) | Scriptable | Request    | Adds gateway access token to downstream request                                                                          |

## Internal repo

### 60 - Internal Repository Route for Remote Consent Service

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/repo `
* Filters chain:

| Filter name                                                                             | Type | Applies on | Description                                                                           |
|-----------------------------------------------------------------------------------------|------|------------|---------------------------------------------------------------------------------------|
| [SwitchFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/SwitchFilter.html) | OOTB | Request    | Fetches the required details from Identity Cloud or IDM using the associated handlers |
* Associated handlers:

| Handler name                                                                                                                       | Type       | Applies on | Description                                                 |
|------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------|
| [RepoApiClient](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#RepoApiClient) | Scriptable | Request    | Fetches OAuth 2.0 client details from Identity Cloud or IDM |
| [RepoConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#RepoConsent)     | Scriptable | Request    | Fetches Open Banking consent from Identity Cloud or IDM     |
| [RepoUser](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#RepoUser)           | Scriptable | Request    | Fetches user information from Identity Cloud or IDM         |


## JWKMS

### 70 - Open Banking JWKMS

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/rcs/signresponse`
* Filters chain:

| Filter name                                                                                                                                   | Type       | Applies on | Description                                       |
|-----------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------|
| [JwkmsProcessRequest](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#JwkmsProcessRequest) | Scriptable | Request    | Prepares the JWT payload                          |
| [JwtBuilderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/JwtBuilderFilter.html)                                               | OOTB       | Request    | Signs the JWT with the Remote Consent Service key |

* Associated handlers:

| Handler name                                                                                                                                               | Type       | Applies on | Description                                     |
|------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------|
| [SetContentTypeToPlainText](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#SetContentTypeToPlainText) | Scriptable | Request    | Sets the content type for the JWT to text/plain |

### 71 - API Client Onboarding: Create Certificates

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/apiclient/issuecert`
* Associated handlers: 

| Handler name                                                                                                                         | Type       | Applies on | Description                                                                        |
|--------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------|
| [JwkmsIssueCert](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#JwkmsIssueCert) | Scriptable | Request    | Generates test certificates (transport and signing), and returns them as a JWK set |

### 72 - API Client Onboarding: Generate Test SSA

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/apiclient/getssa`
* Filters chain:

| Filter name                                                                                                                             | Type       | Applies on | Description                                                                                                                      |
|-----------------------------------------------------------------------------------------------------------------------------------------|------------|------------|----------------------------------------------------------------------------------------------------------------------------------|
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#ParseCertificate) | Scriptable | Request    | Extracts the certificate details for organisational claims in SSA from the given header name (default header: `ssl-client-cert`) |
| [JwkmsBuildSSA](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#JwkmsBuildSSA)       | Scriptable | Request    | Creates the SSA payload                                                                                                          |
| [JwtBuilderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/JwtBuilderFilter.html)                                         | OOTB       | Request    | Signs the SSA                                                                                                                    |

* Associated handlers:

| Handler name                                                                                                                                               | Type       | Applies on | Description                                     |
|------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------|
| [SetContentTypeToPlainText](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#SetContentTypeToPlainText) | Scriptable | Request    | Sets the content type for the JWT to text/plain |

### 73 - Test TPP Signing Service

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/apiclient/signclaims`
* Associated handlers: 

| Handler name                                                                                                                                       | Type       | Applies on | Description                                                                       |
|----------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-----------------------------------------------------------------------------------|
| [JwkmsSignClientClaims](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#JwkmsSignClientClaims) | Scriptable | Request    | Signs claims found in the request using the signing key from the incoming JWK set |

### 74 - API Client Onboarding: Extract TLS Certificate

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/apiclient/gettlscert`
* Associated handlers: 

| Handler name                                                                                                                           | Type       | Applies on | Description                                                                 |
|----------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-----------------------------------------------------------------------------|
| [JwkmsGetTlsCert](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#JwkmsGetTlsCert) | Scriptable | Request    | Converts the incoming JWK set to PEM encoded TLS client certificate and key |

### 75 - JWK Set Service for Test JWT Issuer

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/apiclient/jwks`
* Associated handlers: 

| Handler name                                                                              | Type | Applies on | Description                                                     |
|-------------------------------------------------------------------------------------------|------|------------|-----------------------------------------------------------------|
| [JwkSetHandler](https://backstage.forgerock.com/docs/ig/7.2/reference/JwkSetHandler.html) | OOTB | Request    | Exposes the configured alias keys as a JWK set on the response. |


### 80 - Open Banking JWKS Proxy

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/jwksproxy`
* Filters chain:

| Filter name                                                                                                                                           | Type       | Applies on | Description                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------|
| [JWKSProxyProcessRequest](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableFilters#JWKSProxyProcessRequest) | Scriptable | Request    | Checks the jwks_uri against a list of authorised jwks hosts |
| [ForwardedRequestFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/ForwardedRequestFilter.html)                                           | OOTB       | Request    | Rebases the request URI                                     |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.2/reference/HeaderFilter.html)                                                               | OOTB       | Request    | Sets host header for downstream request                     |


