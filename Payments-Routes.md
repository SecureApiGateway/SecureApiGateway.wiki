Payments routes include the following:
* [30 - Open Banking RS Payment Consent Funds Confirmation](#30---open-banking-rs-payment-consent-funds-confirmation)
* [31 - Open Banking RS Payment Consent](#31---open-banking-rs-payment-consent)
* [32 - Open Banking Domestic Payment Submission](#32---open-banking-domestic-payment-submission)
* [33 - Open Banking Domestic Payment Access](#33---open-banking-domestic-payment-access)
* [35 - Open Banking RS Scheduled Payment Consent](#35---open-banking-rs-scheduled-payment-consent)
* [36 - Open Banking Domestic Scheduled Payment Submission](#36---open-banking-domestic-scheduled-payment-submission)
* [37 - Open Banking Domestic Scheduled Payment Access](#37---open-banking-domestic-scheduled-payment-access)
* [40 - Open Banking RS Domestic Standing Order Consent](#40---open-banking-rs-domestic-standing-order-consent)
* [41 - Open Banking Domestic Standing Orders Submission](#41---open-banking-domestic-standing-orders-submission)
* [42 - Open Banking Domestic Standing Orders Access](#42---open-banking-domestic-standing-orders-access)
* [45 - Open Banking RS International Payment Consent](#45---open-banking-rs-international-payment-consent)
* [46 - Open Banking International Payment Submission](#46---open-banking-international-payment-submission)
* [47 - Open Banking International Payment Access](#47---open-banking-international-payment-access)
* [48 - Open Banking RS International Payment Funds Confirmation](#48---open-banking-rs-international-payment-funds-confirmation)
* [50 - Open Banking RS International Scheduled Payment Consent](#50---open-banking-rs-international-scheduled-payment-consent)
* [51 - Open Banking International Scheduled Payment Submission](#51---open-banking-international-scheduled-payment-submission)
* [52 - Open Banking International Scheduled Payment Access](#52---open-banking-international-scheduled-payment-access)
* [53 - Open Banking RS International Scheduled Payment Funds Confirmation](#53---open-banking-rs-international-scheduled-payment-funds-confirmation)
* [55 - Open Banking RS International Standing Order Consent](#55---open-banking-rs-international-standing-order-consent)
* [56 - Open Banking International Standing Orders Submission](#56---open-banking-international-standing-orders-submission)
* [57 - Open Banking International Standing Orders Access](#57---open-banking-international-standing-orders-access)
* [58 - Open Banking RS File Payment Consent](#58---open-banking-rs-file-payment-consent)
* [59 - Open Banking File Payment Consent File Submission](#59---open-banking-file-payment-consent-file-submission)
* [60 - Open Banking File Payments Submission](#60---open-banking-file-payments-submission)
* [61 - Open Banking File Payments Access](#61---open-banking-file-payments-access)
* [62 - Open Banking RS Domestic VRP Consent](#62---open-banking-rs-domestic-vrp-consent)
* [63 - Open Banking RS Domestic VRP Funds Confirmation](#63---open-banking-rs-domestic-vrp-funds-confirmation)
* [64 - Open Banking Domestic VRPS Submission](#64---open-banking-domestic-vrps-submission)
* [65 - Open Banking Domestic VRPS Access](#65---open-banking-domestic-vrps-access)
* [66 - Open Banking RS Funds Confirmation Consent](#66---open-banking-rs-funds-confirmation-consent)

## 30 - Open Banking RS Payment Consent Funds Confirmation
* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-payment-consents/.*/funds-confirmation$`
* Filters chain:

| Filter name                                                                                                                                                                                               | Type       | Applies on | Description                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                                                                       | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                                                                     | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [CertificateThumbprintFilter](https://backstage.forg<br/>erock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                        | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens          |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                                                                       | OOTB       | Request    | Checks the access token                                                                         |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#saveintentidonattributescontext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context    |
| [RequestPathConsentIdValidator](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#requestpathconsentidvalidator) | Scriptable | Request    | Checks the consentId in the URI path matches the access token    |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                                                           | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                                                                   | OOTB       | Request    | Adds host header for downstream resource server                                                 |


## 31 - Open Banking RS Payment Consent
* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/domestic-payment-consents((?!funds-confirmation).)*$`
* Filters chain:

| Filter name                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |

## 32 - Open Banking Domestic Payment Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-payments$`
* Filters chain:

| Filter name                                                                                                                                     | Type       | Applies on | Description                                                                                                                                          |
|-------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)             | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)           | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                             | OOTB       | Request    | Checks the access token                                                                                                                              |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#saveintentidonattributescontext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context    |
| [RequestEntityConsentIdValidator](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#requestentityconsentidvalidator) | Scriptable | Request    | Checks the consent submitted matches the consent from the access token    |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)     | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                         | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#encodeinitiation)         | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                 | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                         | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |

## 33 - Open Banking Domestic Payment Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-payments`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |

## 35 - Open Banking RS Scheduled Payment Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/domestic-scheduled-payment-consents((?!funds-confirmation).)*$`
* Filters chain:

| Filter name                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |

## 36 - Open Banking Domestic Scheduled Payment Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-scheduled-payments$`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                                                                          |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                               | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                                                                              |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#saveintentidonattributescontext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context    |
| [RequestEntityConsentIdValidator](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#requestentityconsentidvalidator) | Scriptable | Request    | Checks the consent submitted matches the consent from the access token    |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)                       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#encodeinitiation)                           | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |

## 37 - Open Banking Domestic Scheduled Payment Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-scheduled-payments`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |

## 40 - Open Banking RS Domestic Standing Order Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/domestic-standing-order-consents`
* Filters chain:

| Filter name                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |

## 41 - Open Banking Domestic Standing Orders Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-standing-orders$`
* Filters chain:

| Filter name                                                                                                                                                           | Type       | Applies on | Description                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                                   | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                                 | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                                   | OOTB       | Request    | Checks the access token                                                                                                                              |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#saveintentidonattributescontext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context    |
| [RequestEntityConsentIdValidator](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#requestentityconsentidvalidator) | Scriptable | Request    | Checks the consent submitted matches the consent from the access token    |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)                           | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                               | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#encodeinitiation)                               | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                       | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                               | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |

## 42 - Open Banking Domestic Standing Orders Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-standing-orders`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |

## 45 - Open Banking RS International Payment Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/international-payment-consents`
* Filters chain:

| Filter name                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |

## 46 - Open Banking International Payment Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/international-payments$`
* Filters chain:

| Filter name                                                                                                                                                           | Type       | Applies on | Description                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                                   | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                                 | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                                   | OOTB       | Request    | Checks the access token                                                                                                                              |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#saveintentidonattributescontext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context    |
| [RequestEntityConsentIdValidator](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#requestentityconsentidvalidator) | Scriptable | Request    | Checks the consent submitted matches the consent from the access token    |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)                           | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                               | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#encodeinitiation)                               | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                       | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                               | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |

## 47 - Open Banking International Payment Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/international-payments`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |

## 48 - Open Banking RS International Payment Funds Confirmation
* Protected system: Resource Server
* Resources protected by the route: `/pisp/international-payment-consents/.*/funds-confirmation$`
* Filters chain:

| Filter name                                                                                                                                                                                               | Type       | Applies on | Description                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                                                                       | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                                                                     | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                                                                       | OOTB       | Request    | Checks the access token                                                                         |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#saveintentidonattributescontext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context    |
| [RequestEntityConsentIdValidator](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#requestentityconsentidvalidator) | Scriptable | Request    | Checks the consent submitted matches the consent from the access token    |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                                                           | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                                                                   | OOTB       | Request    | Adds host header for downstream resource server                                                 |

## 50 - Open Banking RS International Scheduled Payment Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/international-scheduled-payment-consents`
* Filters chain:

| Filter name                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |

## 51 - Open Banking International Scheduled Payment Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/international-scheduled-payments$`
* Filters chain:

| Filter name                                                                                                                                                           | Type       | Applies on | Description                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                                   | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                                 | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                 | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                    |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                                   | OOTB       | Request    | Checks the access token                                                                                                                              |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#saveintentidonattributescontext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context    |
| [RequestEntityConsentIdValidator](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#requestentityconsentidvalidator) | Scriptable | Request    | Checks the consent submitted matches the consent from the access token    |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)                           | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                               | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#encodeinitiation)                               | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                       | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                               | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |

## 52 - Open Banking International Scheduled Payment Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/international-scheduled-payments`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                 | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                    |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |

## 53 - Open Banking RS International Scheduled Payment Funds Confirmation
* Protected system: Resource Server
* Resources protected by the route: `/pisp/international-scheduled-payment-consents/.*/funds-confirmation$`
* Filters chain:

| Filter name                                                                                                                                                                                               | Type       | Applies on | Description                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                                                                       | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                                                                     | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                 | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                    |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                                                                       | OOTB       | Request    | Checks the access token                                                                         |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#saveintentidonattributescontext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context    |
| [RequestPathConsentIdValidator](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#requestpathconsentidvalidator) | Scriptable | Request    | Checks the consentId in the URI path matches the access token    |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                                                           | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                                                                   | OOTB       | Request    | Adds host header for downstream resource server                                                 |

## 55 - Open Banking RS International Standing Order Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/international-standing-order-consents`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)                       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |

## 56 - Open Banking International Standing Orders Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/international-standing-orders$`
* Filters chain:

| Filter name                                                                                                                                                           | Type       | Applies on | Description                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                                   | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                                 | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                 | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                    |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                                   | OOTB       | Request    | Checks the access token                                                                                                                              |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#saveintentidonattributescontext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context    |
| [RequestEntityConsentIdValidator](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#requestentityconsentidvalidator) | Scriptable | Request    | Checks the consent submitted matches the consent from the access token    |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)                           | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                               | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#encodeinitiation)                               | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                       | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                               | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |


## 57 - Open Banking International Standing Orders Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/international-standing-orders`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                 | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                    |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |

## 58 - Open Banking RS File Payment Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/file-payment-consents`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)                       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |


## 59 - Open Banking File Payment Consent File Submission

This route is used to patch IDM with the content of the JSON / XML file payment content.

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/file-payment-consents`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)                       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |

## 60 - Open Banking File Payments Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/file-payments$`
* Filters chain:

| Filter name                                                                                                                                                           | Type       | Applies on | Description                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                                   | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                                 | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                                   | OOTB       | Request    | Checks the access token                                                                                                                              |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#saveintentidonattributescontext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context    |
| [RequestEntityConsentIdValidator](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#requestentityconsentidvalidator) | Scriptable | Request    | Checks the consent submitted matches the consent from the access token    |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)                           | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                               | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [EncodeInitiation](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#encodeinitiation)                               | Scriptable | Request    | Base64 encodes the payment request for safe transmission to the policy engine                                                                        |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                       | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                               | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |


## 61 - Open Banking File Payments Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/file-payments`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |


## 62 - Open Banking RS Domestic VRP Consent

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/pisp/domestic-vrp-consents`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                               | Scriptable | Response   | Adds a detached signature to the response                                                                                                                     | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)                       | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed          | 
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                               | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |

## 63 - Open Banking RS Domestic VRP Funds Confirmation
* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-vrp-consents/.*/funds-confirmation$`
* Filters chain:

| Filter name                                                                                                                                                                                               | Type       | Applies on | Description                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                                                                       | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                                                                     | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [CertificateThumbprintFilter](https://backstage.forg<br/>erock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                        | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens          |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                                                                       | OOTB       | Request    | Checks the access token                                                                         |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                                                                   | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#saveintentidonattributescontext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context    |
| [RequestEntityConsentIdValidator](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#requestentityconsentidvalidator) | Scriptable | Request    | Checks the consent submitted matches the consent from the access token    |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                                                           | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                                                                   | OOTB       | Request    | Adds host header for downstream resource server  

## 64 - Open Banking Domestic VRPS Submission
* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-vrps$`
* Filters chain:

| Filter name                                                                                                                                                           | Type       | Applies on | Description                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                                   | Scriptable | Response   | Adds a detached signature to the response                                                                                                            | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                                 | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                               |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                                   | OOTB       | Request    | Checks the access token                                                                                                                              |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [SaveIntentIdOnAttributesContext](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#saveintentidonattributescontext) | Scriptable | Request    | Gets the intent id from the access token claims and saves it on the attributes context    |
| [RequestEntityConsentIdValidator](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#requestentityconsentidvalidator) | Scriptable | Request    | Checks the consent submitted matches the consent from the access token    |
| [ProcessDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processdetachedsig)                           | Scriptable | Request    | Checks incoming detached signature and saves to the route state. If the detached signature is for an unencoded payload, validation is also performed | 
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                               | OOTB       | Request    | Adjusts URL for downstream resource server                                                                                                           |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                       | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                               | OOTB       | Request    | Adds host header for downstream resource server                                                                                                      |


## 65 - Open Banking Domestic VRPS Access

* Protected system: Resource Server
* Resources protected by the route: `/pisp/domestic-vrps`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [AddDetachedSig](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#adddetachedsig)                               | Scriptable | Response   | Adds a detached signature to the response                                                       | 
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |

## 66 - Open Banking RS Funds Confirmation Consent

* Protected system: Resource Server
* Resources protected by the route: `/cbpii/funds-confirmation-consents`
* Filters chain:

| Filter name                                                                                                                                                       | Type       | Applies on | Description                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------|
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                          |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                                               | OOTB       | Request    | Checks the access token                                                                         |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                 |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                                                           | OOTB       | Request    | Adjusts URL for downstream resource server                                                      |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                 |