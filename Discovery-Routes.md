Discovery routes include the following:
* [01 - Open Banking RS Metadata](#01---open-banking-rs-metadata)
* [02 - Open Banking AS Metadata](#02---open-banking-as-metadata)
* [04 - Open Banking Authorize Endpoint](#04---open-banking-authorize-endpoint)
* [99 - OBIE AS General](#99---obie-as-general)

## 01 - Open Banking RS Metadata

* Protected system: Resource Server
* Resources protected by the route: `/discovery`
* Filters chain:

| Filter name                                                                                                                     | Type       | Applies on | Description                                             |
|---------------------------------------------------------------------------------------------------------------------------------|------------|------------|---------------------------------------------------------|
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                         | OOTB       | Response   | Adjusts the inbound URL to the resource server base URL |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                         | OOTB       | Request    | Adds host header to downstream request                  |
| [FilterRSUrls](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#filterrsurls) | Scriptable | Request    | Adjusts RS endpoints to IG protected URLs               |


## 02 - Open Banking AS Metadata

* Protected system: Identity Cloud or AM
* Resources protected by the route: `/.well-known/openid-configuration`
* Filters chain:

| Filter name                                                                                                                           | Type       | Applies on | Description                                   |
|---------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-----------------------------------------------|
| [ASWellKnownFilter](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#aswellknownfilter) | Scriptable | Response | Updates the AS well-known configuration returned by Identity Cloud or AM               |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                               | OOTB       | Request    | Sets host header for downstream request       |

## 04 - Open Banking Authorize Endpoint

* Protected system: Identity Cloud or AM
* Resources protected by the route: `/am/oauth2/realms/root/realms/&{am.realm}/authorize`
* Filters chain:

| Filter name                                                                                                                           | Type       | Applies on | Description                                   |
|---------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-----------------------------------------------|
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                               | OOTB       | Request    | Sets host header for downstream request       |
| [FapiAuthorizeRequestFilter](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#fapiauthorizerequestfilter)           | Scriptable | Request    | Ensures authorize request object is FAPI compliant |

## 99 - OBIE AS General

* Protected system: Identity Cloud or AM
* Resources protected by the route: `/am`
* Filters chain:

| Filter name                                                                             | Type | Applies on | Description                            |
|-----------------------------------------------------------------------------------------|------|------------|----------------------------------------|
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html) | OOTB | Request    | Adds host header to downstream request |

