RCS routes include the following:
* [81 - RCS UI Access](#81---RCS-UI-Access)
* [82 - RCS UI Access Assets](#82---RCS-UI-Access-Assets)
* [83 - RCS API Access](#83---RCS-API-Access)

## 81 - RCS UI Access

* Protected system: Remote Consent Server UI
* Resources protected by the route: `/rcs/ui/consent`
* Filters chain:

| Filter name                                                                                                                                           | Type       | Applies on | Description                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------|
| [SingleSignOnFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/SingleSignOnFilter.html)                                                               | OOTB       | Request    | Tests for the presence and validity of an SSO token in the cookie header of a request |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/UriPathRewriteFilter.html)                         | OOTB       | Request   | Adjusts URL for downstream resource server |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/HeaderFilter.html)                                                               | OOTB       | Request    | Sets host header for downstream request                     |


## 82 - RCS UI Access Assets

This route has message capturing turned off to reduce the size of the logs.

* Protected system: Remote Consent Server UI assets and resources (css, javascript etc)
* Resources protected by the route: `/rcs/ui/`
* Filters chain:

| Filter name                                                                                                                                           | Type       | Applies on | Description                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------|
| [SingleSignOnFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/SingleSignOnFilter.html)                                                               | OOTB       | Request    | Tests for the presence and validity of an SSO token in the cookie header of a request |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/UriPathRewriteFilter.html)                         | OOTB       | Request   | Adjusts URL for downstream resource server |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/HeaderFilter.html)                                                               | OOTB       | Request    | Sets host header for downstream request                     |


## 83 - RCS API Access

* Protected system: Remote Consent Server API
* Resources protected by the route: `/rcs/api/`
* Filters chain:

| Filter name                                                                                                                                           | Type       | Applies on | Description                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------|
| [SingleSignOnFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/SingleSignOnFilter.html)                                                               | OOTB       | Request    | Tests for the presence and validity of an SSO token in the cookie header of a request |
|[RcsApiConsentRequestJwtResolver](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#RcsApiConsentRequestJwtResolver) | Scriptable | Request    | Resolves the location of the consent request JWT and adds it to the attributes context for ConsentRequestJwtValidationFilter for validation |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/HeaderFilter.html)                                                               | OOTB       | Request    | Sets host header for downstream request                     |

