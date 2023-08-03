Token endpoint routes include the following:
* [54 - Open Banking OAuth 2.0 Token Endpoint](#54---open-banking-oauth-2.0-token-endpoint)

## 54 - Open Banking OAuth 2.0 Token Endpoint

* Protected system: Identity Cloud or AM
* Resources protected by the route: `/access_token`
* Filters chain:

| Filter name                                                                                                                                           | Type       | Applies on | Description                                                                                                              |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|--------------------------------------------------------------------------------------------------------------------------|
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                               | OOTB       | Request    | Adds host header to downstream request                                                                                   |
| [ClientCredentialsOAuth2ClientFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/ClientCredentialsOAuth2ClientFilter.html)                 | OOTB       | Request    | Adds the gateway access token to the request (custom AT modification script checks access token to enforce route via IG) |
| [AddGatewayAuthorization](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#addgatewayauthorization) | Scriptable | Request    | Adds gateway access token to downstream request        