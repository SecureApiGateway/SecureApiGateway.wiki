JWKMS routes include the following:
* [71 - API Client Onboarding - Create Certificates](#71---api-client-onboarding---create-certificates)
* [72 - API Client Onboarding - Generate Test SSA](#72---api-client-onboarding---generate-test-ssa)
* [73 - Test TPP Signing Service](#73---test-tpp-signing-service)
* [74 - API Client Onboarding - Extract TLS Certificate](#74---api-client-onboarding---extract-tls-certificate)
* [75 - API Client Onboarding - Extract Signing Certificate](#75---api-client-onboarding---extract-signing-certificate)
* [76 - JWK Set service for Test Directory JWT issuer](#76---jwk-set-service-for-test-directory-jwt-issuer)
* [80 - Open Banking JWKS Proxy](#80---open-banking-jwks-proxy)

## 71 - API Client Onboarding - Create Certificates

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/apiclient/issuecert`
* Associated handlers: 

| Handler name                                                                                                                         | Type       | Applies on | Description                                                                        |
|--------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------|
| [JwkmsIssueCert](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#jwkmsissuecert) | Scriptable | Request    | Generates test certificates (transport and signing), and returns them as a JWK set |

## 72 - API Client Onboarding - Generate Test SSA

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/apiclient/getssa`
* Filters chain:

| Filter name                                                                                                                             | Type       | Applies on | Description                                                                                                                      |
|-----------------------------------------------------------------------------------------------------------------------------------------|------------|------------|----------------------------------------------------------------------------------------------------------------------------------|
| [ParseCertificate](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#parsecertificate) | Scriptable | Request    | Extracts the certificate details for organisational claims in SSA from the given header name (default header: `ssl-client-cert`) |
| [JwkmsBuildSSA](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#jwkmsbuildssa)       | Scriptable | Request    | Creates the SSA payload                                                                                                          |
| [JwtBuilderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/JwtBuilderFilter.html)                                         | OOTB       | Request    | Signs the SSA                                                                                                                    |

* Associated handlers:

| Handler name                                                                                                                                               | Type       | Applies on | Description                                     |
|------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------|
| [SetContentTypeToPlainText](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#setcontenttypetoplaintext) | Scriptable | Request    | Sets the content type for the JWT to text/plain |

## 73 - Test TPP Signing Service

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/apiclient/signclaims`
* Associated handlers: 

| Handler name                                                                                                                                       | Type       | Applies on | Description                                                                       |
|----------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-----------------------------------------------------------------------------------|
| [JwkmsSignClientClaims](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#jwkmssignclientclaims) | Scriptable | Request    | Signs claims found in the request using the signing key from the incoming JWK set |

## 74 - API Client Onboarding - Extract TLS Certificate

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/apiclient/gettlscert`
* Associated handlers: 

| Handler name                                                                                                                           | Type       | Applies on | Description                                                                 |
|----------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-----------------------------------------------------------------------------|
| [JwkmsGetTlsCert](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#jwkmsgettlscert) | Scriptable | Request    | Converts the incoming JWK set to PEM encoded TLS client certificate and key |

## 75 - API Client Onboarding - Extract Signing Certificate

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/apiclient/getsigcert`
* Associated handlers: 

| Handler name                                                                                                                         | Type       | Applies on | Description                                                                        |
|--------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------|
| [JwkmsGetTlsCert](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#jwkmsgettlscert) | Scriptable | Request    | Converts the incoming JWK set to PEM encoded Signing client certificate and key |


## 76 - JWK Set service for Test Directory JWT issuer

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/testdirectory/jwks`
* Associated handlers: 

| Handler name                                                                              | Type | Applies on | Description                                                     |
|-------------------------------------------------------------------------------------------|------|------------|-----------------------------------------------------------------|
| [JwkSetHandler](https://backstage.forgerock.com/docs/ig/2023.6/reference/JwkSetHandler.html) | OOTB | Request    | Exposes the configured alias keys as a JWK set on the response |

## 80 - Open Banking JWKS Proxy

* Protected system: N/A (static response route)
* Resources protected by the route: `/jwkms/jwksproxy`
* Filters chain:

| Filter name                                                                                                                                           | Type       | Applies on | Description                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------|
| [JWKSProxyProcessRequest](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#jwksproxyprocessrequest) | Scriptable | Request    | Checks the jwks_uri against a list of authorised JWKS hosts |
| [ForwardedRequestFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/ForwardedRequestFilter.html)                                           | OOTB       | Request    | Rebases the request URI                                     |
| [HeaderFilter](https://backstage.forgerock.com/docs/ig/2023.6/reference/HeaderFilter.html)                                                               | OOTB       | Request    | Sets host header for downstream request                     |