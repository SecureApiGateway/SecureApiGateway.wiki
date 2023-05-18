The prebuilt routes for IG are located in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk) repository. You can access them by navigating to config > 7.1.0 > securebanking > ig > routes > routes-service.

These routes use a mix of Out Of The Box (OOTB) [filters](https://backstage.forgerock.com/docs/ig/7.3/reference/Filters.html) and prebuilt [ScriptableFilters](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts/#ScriptableFilters), and OOTB [handlers](https://backstage.forgerock.com/docs/ig/7.3/reference/Handlers.html) and prebuilt [ScriptableHandlers](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts/#ScriptableHandlers). 

These routes fall into the following categories:
* [Discovery](https://github.com/SecureApiGateway/SecureApiGateway/wiki/Discovery-Routes)
* [Dynamic client registration](https://github.com/SecureApiGateway/SecureApiGateway/wiki/Dynamic-Client-Registration-Routes)
* [Accounts access](https://github.com/SecureApiGateway/SecureApiGateway/wiki/Accounts-Access-Routes)
* [Payments](https://github.com/SecureApiGateway/SecureApiGateway/wiki/Payments-Routes)
* [Token endpoint](https://github.com/SecureApiGateway/SecureApiGateway/wiki/Token-Endpoint-Routes)
* [Internal repo](https://github.com/SecureApiGateway/SecureApiGateway/wiki/Internal-Repo-Routes)
* [JWKMS](#JWKMS)
* [RCS](#RCS)





                                                                  |



## JWKMS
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
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#ParseCertificate) | Scriptable | Request    | Extracts the certificate details for organisational claims in SSA from the given header name (default header: `ssl-client-cert`) |
| [JwkmsBuildSSA](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#JwkmsBuildSSA)       | Scriptable | Request    | Creates the SSA payload                                                                                                          |
| [JwtBuilderFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/JwtBuilderFilter.html)                                         | OOTB       | Request    | Signs the SSA                                                                                                                    |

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

### 75 - API Client Onboarding: Extract Signing Certificate

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/apiclient/getsigcert`
* Associated handlers: 

| Handler name                                                                                                                         | Type       | Applies on | Description                                                                        |
|--------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------|
| [JwkmsGetTlsCert](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#JwkmsGetTlsCert) | Scriptable | Request    | Converts the incoming JWK set to PEM encoded Signing client certificate and key |


### 76 - JWK Set service for Test Directory JWT issuer

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/testdirectory/jwks`
* Associated handlers: 

| Handler name                                                                              | Type | Applies on | Description                                                     |
|-------------------------------------------------------------------------------------------|------|------------|-----------------------------------------------------------------|
| [JwkSetHandler](https://backstage.forgerock.com/docs/ig/7.3/reference/JwkSetHandler.html) | OOTB | Request    | Exposes the configured alias keys as a JWK set on the response. |

### 80 - Open Banking JWKS Proxy

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/jwksproxy`
* Filters chain:

| Filter name                                                                                                                                           | Type       | Applies on | Description                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------|
| [JWKSProxyProcessRequest](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#JWKSProxyProcessRequest) | Scriptable | Request    | Checks the jwks_uri against a list of authorised jwks hosts |
| [ForwardedRequestFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/ForwardedRequestFilter.html)                                           | OOTB       | Request    | Rebases the request URI                                     |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/HeaderFilter.html)                                                               | OOTB       | Request    | Sets host header for downstream request                     |

## RCS
Routes for the Remote Consent Server UI and API
### 81 - RCS UI Access

* Protected system: Remote Consent Server UI
* Resources protected by the route: `/rcs/ui/consent`
* Filters chain:

| Filter name                                                                                                                                           | Type       | Applies on | Description                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------|
| [SingleSignOnFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/SingleSignOnFilter.html)                                                               | OOTB       | Request    | Tests for the presence and validity of an SSO token in the cookie header of a request |
| [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/UriPathRewriteFilter.html)                         | OOTB       | Request   | Adjusts URL for downstream resource server |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/HeaderFilter.html)                                                               | OOTB       | Request    | Sets host header for downstream request                     |


### 82 - RCS UI Access Assets

Same as the above rule, expect this matches the UI assets and resources (css, javascript etc). This route has message capturing turned off to reduce the size of the logs.

### 83 - RCS API Access

* Protected system: Remote Consent Server API
* Resources protected by the route: `/rcs/api/`
* Filters chain:

| Filter name                                                                                                                                           | Type       | Applies on | Description                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------|
| [SingleSignOnFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/SingleSignOnFilter.html)                                                               | OOTB       | Request    | Tests for the presence and validity of an SSO token in the cookie header of a request |
|[RcsApiConsentRequestJwtResolver](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#RcsApiConsentRequestJwtResolver) | Scriptable | Request    | Resolves the location of the consent request JWT and adds it to the attributes context for ConsentRequestJwtValidationFilter for validation |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/HeaderFilter.html)                                                               | OOTB       | Request    | Sets host header for downstream request                     |

