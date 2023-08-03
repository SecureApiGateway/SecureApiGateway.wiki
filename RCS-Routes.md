RCS routes include the following:
* [81 - RCS UI Access](#81---rcs-ui-access)
* [82 - RCS UI Access Assets](#82---rcs-ui-access-assets)
* [83 - RCS API Access](#83---rcs-api-access)

## 81 - RCS UI Access

* Protected system: Remote Consent Server UI
* Resources protected by the route: `/rcs/ui/consent`
* Filters chain:

| Filter name                                                                                                                                           | Type       | Applies on | Description                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------|
| [SingleSignOnFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/SingleSignOnFilter.html)                                                               | OOTB       | Request    | Tests for the presence and validity of an SSO token in the cookie header of a request |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                         | OOTB       | Request   | Adjusts URL for downstream resource server |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                               | OOTB       | Request    | Sets host header for downstream request                     |


## 82 - RCS UI Access Assets

This route has message capturing turned off to reduce the size of the logs.

* Protected system: Remote Consent Server UI assets and resources (css, javascript etc)
* Resources protected by the route: `/rcs/ui/`
* Filters chain:

| Filter name                                                                                                                                           | Type       | Applies on | Description                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------|
| [SingleSignOnFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/SingleSignOnFilter.html)                                                               | OOTB       | Request    | Tests for the presence and validity of an SSO token in the cookie header of a request |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/UriPathRewriteFilter.html)                         | OOTB       | Request   | Adjusts URL for downstream resource server |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                               | OOTB       | Request    | Sets host header for downstream request                     |


## 83 - RCS API Access

* Protected system: Remote Consent Server API
* Resources protected by the route: `/rcs/api/`
* Filters chain:

| Filter name                                                                                                                                           | Type       | Applies on | Description                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------|
| [SingleSignOnFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/SingleSignOnFilter.html)                                                               | OOTB       | Request    | Tests for the presence and validity of an SSO token in the cookie header of a request |
|[RcsApiConsentRequestJwtResolver](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#rcsapiconsentrequestjwtresolver) | Scriptable | Request    | Resolves the location of the consent request JWT for calls to the RCS Backend (API) |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                               | OOTB       | Request    | Sets host header for downstream request                     |

