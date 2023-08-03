Funds Confirmation routes include the following:
* [66 - Open Banking RS Funds confirmation Consent](#66---open-banking-rs-funds-confirmation-consent)

## 66 - Open Banking RS Funds confirmation Consent
* Protect system: Identity Cloud
* Resources protected by te route: `/cbpii/funds-confirmation-consents`
* Filters chain:

| Filter name                                                                                                                                       | Type       | Applies on | Description                                                                                                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)             | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                                                                        |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html)                             | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                                                                         |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)                               | OOTB       | Request    | Checks the access token                                                                                                                                       |
| [ApiClientRoleCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#apiclientrolecheck) | Scriptable | Request | Ensures the client certificate includes the PISP role |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)                     | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value |
| [AuditConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#auditconsent)                   | Scriptable | Request    | Prepares the consent audit trail in JSON format                                                                                                               |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                           | OOTB       | Request    | Adds host header for downstream resource server                                                                                                               |
