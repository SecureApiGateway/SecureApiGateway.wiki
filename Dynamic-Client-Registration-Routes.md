Dynamic client registration routes include the following:
* [03 - Open Banking DCR - Dynamic Client Registration](#03---open-banking-dcr---dynamic-client-registration)

## 03 - Open Banking DCR - Dynamic Client Registration

* Protected system: Identity Cloud or AM
* Resources protected by the route: `/register`
* Filters chain:

| Filter name                                                                                                                                   | Type       | Applies on | Description                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------------|
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                       | OOTB       | Response   | Enforces response content type as application/json                                                   |
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#parsecertificate)       | Scriptable | Request    | Extracts the client certificate from the given header name (default header: `ssl-client-cert`) |
| [ProcessRegistration](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#processregistration) | Scriptable | Request    | Pre-processes the registration request                                                               |
| [CreateApiClient](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#createapiclient)         | Scriptable | Request    | Registers the TPP organisation and OAuth 2.0 client in Identity Cloud or IDM                         |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                       | OOTB       | Request    | Sets host header for downstream request                                                              |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/ClientCredentialsOAuth2ClientFilter.html)         | OOTB       | Request    | Fetches the access token for dynamic client registration                                             |
