Event Notifications routes include the following:
* [68 - Open Banking Aggregated polling](#68---open-banking-rs-aggregated-polling)

## 68 - Open Banking RS Aggregated Polling
* Protect system: Resource Server
* Resources protected by te route: `/events`
* Filters chain:

| Filter name                                                                                                              | Type       | Applies on | Description                                                                                                 |
|--------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------------------------------------------------------|
| [ObResponseCheck](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#obresponsecheck)                  | Scriptable | Response   | Ensures the response is compliant with the Open Banking specifications                                      |
| [CertificateThumbprintFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/CertificateThumbprintFilter.html) | OOTB       | Request    | Extracts the client certificate thumbprint for use in certificate bound access tokens                       |
| [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/OAuth2ResourceServerFilter.html)   | OOTB       | Request    | Checks the access token                                                                                     |
| [VerifyAccessTokenScopes](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#verifyaccesstokenscopes)  | Scriptable | Request    | Ensures that the access token required for accessing the API must have at last one scope of 'allowedScopes' |
| [Grant Type Verifier](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#grant-type-verifier)          | Scriptable | Request    | Checks the access token grant type is allowed according to the configured value                             |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                               | OOTB       | Request    | Adds host header for downstream resource server                                                             |
