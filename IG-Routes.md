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

* Protected system: Resource Server
* Resources protected by the route: `/discovery`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/UriPathRewriteFilter.html) | OOTB | Response | Adjusts the inbound URL to the resource server base URL |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/HeaderFilter.html) | OOTB | Request | Adds host header to downstream request |
| [FilterRSUrls](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#FilterRSUrls) | Scriptable | Request | Adjusts RS endpoints to IG protected URLs |


### 02 - Open Banking AS Metadata

* Protected system: Identity Cloud or AM
* Resources protected by the route: `.well-known/openid-configuration`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/HeaderFilter.html) | OOTB | Request | Sets host header for downstream request |
| [WellKnownFilter](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#WellKnownFilter) | Scriptable | Request | Updates well-known configuration to go via IG |


## Dynamic registration

### 03 - Open Banking Register TPP

* Protected system: Identity Cloud or AM
* Resources protected by the route: `/register`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/HeaderFilter.html) | OOTB | Response | Enforces response content type as application/json |
| [ParseCertificate](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ParseCertificate)            | Scriptable  | Request| Extracts the MTLS  client certificate from the given header name (default header: `ssl-client-cert`) |
| [ProcessRegistration](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ProcessRegistration) | Scriptable | Request| Pre-processes the registration request |
| [SSAVerifier](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#SSAVerifier) | Scriptable  | Request | Verifies the SSA signature (Identity Cloud and AM cannot process non-conformant Open Banking SSAs) |
| [CreateApiClient](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#CreateApiClient) |Scriptable  | Request | Registers the TPP organisation and OAuth 2.0 client in Identity Cloud or IDM |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/HeaderFilter.html) | OOTB | Request | Sets host header for downstream request |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/ClientCredentialsOAuth2ClientFilter.html) | OOTB | Request | Fetches the access token for dynamic client registration |

## Accounts access
Open Banking Specifications Reference: [Accounts Access v3.1.8](https://openbankinguk.github.io/read-write-api-site3/v3.1.8/resources-and-data-models/aisp/Accounts.html)

### 10 - Open Banking Account Access Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/aisp/account-access-consents`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |
| [ObResponseCheck](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ObResponseCheck)             | Scriptable | Response | Ensures the response is compliant with the Open Banking specifications |
| [ParseCertificate](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ParseCertificate)            | Scriptable  | Request| Extracts the client certificate from the given header name (default header: `ssl-client-cert`) |
| [CertificateRoleCheck](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#CertificateRoleCheck)  | Scriptable | Request | Ensures the client certificate includes the AISP role |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/CertificateThumbprintFilter.html) | OOTB | Request | Extracts the client certificate thumbprint for certificate bound access tokens |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/OAuth2ResourceServerFilter.html)  | OOTB | Request | Checks the access token |
| [ProcessAccountConsent](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ProcessAccountConsent) | Scriptable | Request | Prepares account consent for Identity Cloud or IDM |
| [AuditConsent](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#AuditConsent) | Scriptable           | Request | Prepares the consent audit trail in JSON format |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/HeaderFilter.html) | OOTB | Request | Adds host header for downstream Identity Cloud or IDM |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/ClientCredentialsOAuth2ClientFilter.html) | OOTB | Request | Adds the access token to the Identity Cloud or IDM request |

### 11 - Open Banking Account Access

* Protected system: Resource Server
* Resources protected by the route: `/aisp/accounts`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |
| [ObResponseCheck](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ObResponseCheck)             | Scriptable | Response | Ensures the response is compliant with the Open Banking specifications |
| [ParseCertificate](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ParseCertificate)            | Scriptable  | Request| Extracts the client certificate from the given header name (default header: `ssl-client-cert`) |
| [CertificateRoleCheck](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#CertificateRoleCheck)  | Scriptable | Request | Ensures the client certificate includes the AISP role |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/UriPathRewriteFilter.html) | OOTB | Request | Adjusts URL for downstream resource server |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/OAuth2ResourceServerFilter.html)  | OOTB | Request | Checks the access token |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/PolicyEnforcementFilter.html)     | OOTB | Request| Checks consent is authorised via Identity Cloud or AM authorization policy |
| [TranslateAccountsResource](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#TranslateAccountsResource) | Scriptable | Request | Check permissions and accounts in authorization response from Identity Cloud or AM |
| [AuditConsent](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#AuditConsent) | Scriptable           | Request | Prepares the consent audit trail in JSON format |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/HeaderFilter.html) | OOTB | Request | Adds host header for downstream resource server |

### 12 - Open Banking Account Access multiple routes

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

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |
| [ObResponseCheck](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ObResponseCheck)             | Scriptable | Response | Ensures the response is compliant with the Open Banking specifications |
| [ParseCertificate](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ParseCertificate)            | Scriptable  | Request| Extracts the client certificate from the given header name (default header: `ssl-client-cert`) |
| [CertificateRoleCheck](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#CertificateRoleCheck)  | Scriptable | Request | Ensures the client certificate includes the AISP role |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/UriPathRewriteFilter.html) | OOTB | Request | Adjusts URL for downstream resource server |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/OAuth2ResourceServerFilter.html)  | OOTB | Request | Checks the access token |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/PolicyEnforcementFilter.html)     | OOTB | Request| Checks consent is authorised via Identity Cloud or AM authorization policy |
| [TranslateAccountsResource](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#TranslateAccountsResource) | Scriptable | Request | Check permissions and accounts in authorization response from Identity Cloud or AM |
| [AuditConsent](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#AuditConsent) | Scriptable           | Request | Prepares the consent audit trail in JSON format |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/HeaderFilter.html) | OOTB | Request | Adds host header for downstream resource server |

## Payments

### 30 - Open Banking RS Payment Consent
* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/domestic-payment-consents((?!funds-confirmation).)*$`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |
| [AddDetachedSig](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#AddDetachedSig) | Scriptable | Response | Adds a detached signature to the response | 
| [ObResponseCheck](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ObResponseCheck)             | Scriptable | Response | Ensures the response is compliant with the Open Banking specifications |
| [ParseCertificate](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ParseCertificate)            | Scriptable  | Request| Extracts the client certificate from the given header name (default header: `ssl-client-cert`) |
| [CertificateRoleCheck](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#CertificateRoleCheck)  | Scriptable | Request | Ensures the client certificate includes the AISP role |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/CertificateThumbprintFilter.html) | OOTB | Request | Extracts the client certificate thumbprint for certificate bound access tokens |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/OAuth2ResourceServerFilter.html)  | OOTB | Request | Checks the access token |
| [ProcessDetachedSig](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ProcessDetachedSig) | Scriptable | Request | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [ProcessPaymentConsent](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ProcessPaymentConsent) | Scriptable | Request | Prepares the request for Identity Cloud or IDM depending on the request method. On POST, it will prepare the create operation and on GET, the query operation |
| [AuditConsent](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#AuditConsent) | Scriptable           | Request | Prepares the consent audit trail in JSON format |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/HeaderFilter.html) | OOTB | Request | Adds host header for downstream resource server |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/ClientCredentialsOAuth2ClientFilter.html) | OOTB | Request | Adds the access token to the Identity Cloud or IDM request |

### 31 - Open Banking Domestic Payment Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-payments$`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |
| [AddDetachedSig](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#AddDetachedSig) | Scriptable | Response | Adds a detached signature to the response | 
| [ObResponseCheck](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ObResponseCheck)             | Scriptable | Response | Ensures the response is compliant with the Open Banking specifications |
| [ParseCertificate](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ParseCertificate)            | Scriptable  | Request| Extracts the client certificate from the given header name (default header: `ssl-client-cert`) |
| [CertificateRoleCheck](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#CertificateRoleCheck)  | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/OAuth2ResourceServerFilter.html)  | OOTB | Request | Checks the access token |
| [ProcessDetachedSig](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ProcessDetachedSig) | Scriptable | Request | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/UriPathRewriteFilter.html) | OOTB | Request | Adjusts URL for downstream resource server |
| [EncodeInitiation](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#EncodeInitiation) | Scriptable | Request | Encodes the payment request for safe transmission to the policy engine |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/PolicyEnforcementFilter.html) | OOTB | Request| Checks payment request against authorised consent via Identity Cloud or AM authorization policy |
| [TranslatePaymentResource](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#TranslatePaymentResource) | Scriptable | Request | Adjusts URL for downstream resource server |
| [AuditConsent](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#AuditConsent) | Scriptable           | Request | Prepares the consent audit trail in JSON format |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/HeaderFilter.html) | OOTB | Request | Adds host header for downstream resource server |

### 32 - Open Banking Domestic Payment Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-payments`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |
| [AddDetachedSig](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#AddDetachedSig) | Scriptable | Response | Adds a detached signature to the response | 
| [ObResponseCheck](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ObResponseCheck)             | Scriptable | Response | Ensures the response is compliant with the Open Banking specifications |
| [ParseCertificate](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#ParseCertificate)            | Scriptable  | Request| Extracts the client certificate from the given header name (default header: `ssl-client-cert`) |
| [CertificateRoleCheck](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#CertificateRoleCheck)  | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/OAuth2ResourceServerFilter.html)  | OOTB | Request | Checks the access token |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/UriPathRewriteFilter.html) | OOTB | Request | Adjusts URL for downstream resource server |
| [GetResourceOwnerIdFromConsent](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#GetResourceOwnerIdFromConsent) | Scriptable | Request | Fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID |
| [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/PolicyEnforcementFilter.html) | OOTB | Request| Checks payment request against authorised consent via Identity Cloud or AM authorization policy |
| [TranslatePaymentResource](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#TranslatePaymentResource) | Scriptable | Request | Adjusts URL for downstream resource server |
| [AuditConsent](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-ScriptableFilters#AuditConsent) | Scriptable           | Request | Prepares the consent audit trail in JSON format |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.1/reference/HeaderFilter.html) | OOTB | Request | Adds host header for downstream resource server |

## Token endpoint

### 54 - Open Banking OAuth2 token endpoint

* Protected system: Resource Server
* Resources protected by the route: `/register`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |

## Internal repo

### 60 - Internal Repo Route for Remote Consent Service

* Protected system: Resource Server
* Resources protected by the route: `/register`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |

## JWKMS

### 70 - OB JWKMS

* Protected system: Resource Server
* Resources protected by the route: `/register`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |

### 71 - API Client Onboarding - Create Certs

* Protected system: Resource Server
* Resources protected by the route: `/register`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |

### 72 - API client onboarding - generate test SSA

* Protected system: Resource Server
* Resources protected by the route: `/register`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |

### 73 - Test TPP signing service

* Protected system: Resource Server
* Resources protected by the route: `/register`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |

### 74 - API Client Onboarding - Extract TLS Cert

* Protected system: Resource Server
* Resources protected by the route: `/register`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |

### 75 - JWK set service for test JWT issuer

* Protected system: Resource Server
* Resources protected by the route: `/register`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |

### 80 - Open Banking JWKS Proxy

* Protected system: Resource Server
* Resources protected by the route: `/register`
* Filters chain:

| Filter name  | Type  | Applies on | Description |
| ------------ | ---- | ----------- | ----------  |