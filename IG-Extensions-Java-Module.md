# Overview
IG Extensions Java Module: [secure-api-gateway-ig-extensions]( https://github.com/SecureApiGateway/securebanking-openbanking-uk-gateway/tree/master/secure-api-gateway-ig-extensions)

This module extends IG to provide functionality required by a Secure API Gateway. The aim is to provide reusable and configurable components which allow a Secure API Gateway to be built for different use cases (rather than Open Banking specific). For example, provide functionality relating to the [FAPI (Financial Grade Api) standard](https://openid.net/wg/fapi/), provide a generic Trusted Directory implementation and so forth (as described here in this article: [About Dynamic Client Registration](About-Dynamic-Client-Registration))

Overview of functionality provided:
* Filters
  * These are reusable, configurable Filters that can be added into IG routes, example: FAPIAdvancedDCRValidationFilter can be added to a DCR route in order to validate that a request will produce an OAuth2 client that is FAPI compliant.
* Services
  * Classes which provide functionality that can be reused in Filters and Scripts, example: RsaJwtSignatureValidator (which validates a SignedJwt)
* Data model objects
  * ApiClient - models an apiClient object in IDM; this contains all of the data relating to an individual OAuth 2 client registration
  * TrustedDirectory - models Trusted Directory configuration, which allows DCR registration logic and Secure API access validation logic to be built in a generic way

Documentation for individual Filters and Services will be provided in subsequent sections.

## Filters
### FAPIAdvancedDCRValidationFilter
This Filter can be used as part of an OAuth2 filter chain to validate that the OAuth2 DCR request will produce a FAPI compliant OAuth2 client. 
Specifically, the filter is applying  validation rules as per the [FAPI1 Advanced spec](https://openid.net/specs/openid-financial-api-part-2-1_0.html)

The Filter should be configured in the chain before the filters which actually implement DCR. This means that typically the filter should go near the start of the chain.

The Filter only does validation and is agnostic of the particular API for which DCR is being done, such as Open Banking UK.
Therefore, it is the task of the filters later in the chain to implement DCR and API specific validations.

If the filter determines that the request is valid then it will pass it on to the next in the chain, otherwise it will return with a HTTP error response.

#### Config
Minimum configuration to use the Filter:
```
{
          "comment": "Validate that the request will result in an OAuth2 client that is FAPI compliant,
          "name": "FAPIAdvancedDCRValidationFilter",
          "type": "FAPIAdvancedDCRValidationFilter",
          "config": {
            "clientTlsCertHeader": "ssl-client-cert"
          }
}
```
Filter configuration for Open Banking UK:
```
{
          "comment": "Validate that the request will result in an OAuth2 client that is FAPI compliant",
          "name": "FAPIAdvancedDCRValidationFilter",
          "type": "FAPIAdvancedDCRValidationFilter",
          "config": {
            "clientTlsCertHeader": "ssl-client-cert",
            "supportedSigningAlgorithms": ["PS256"],
            "supportedTokenEndpointAuthMethods": ["tls_client_auth", "private_key_jwt"]
          }
}
```

| config option                       | type     | description                                                                                                                                                                                                                                                   | default                                                                                           | Open Banking UK                                                                                        |
|-------------------------------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| clientTlsCertHeader                 | string   | The name of the header in which the client's TLS certificate can be found.<br/>The cert should be a x509 cert which is PEM encoded then URL encoded<br/>The `ssl-client-cert` value used in our example, is the header that nginx will add the client cert to | None, this must be configured                                                                     | Must be configured                                                                                     |
| supportedSigningAlgorithms          | string[] | The JWS algorithms supported for messaging signing                                                                                                                                                                                                            | ["PS256", "ES256"]                                                                                | ["PS256"]<br/>OB is more restrictive and only permits the use of PS256                                 |
| supportedTokenEndpointAuthMethods   | string[] | The DCR token_endpoint_auth_methods supported                                                                                                                                                                                                                 | ["tls_client_auth", "self_signed_tls_client_auth", "private_key_jwt"]                             | ["tls_client_auth", "private_key_jwt"]<br/>Or just one of these methods if the ASPSP only supports one |
| registrationObjectSigningFieldNames | string[] | The fields within the registration request object to validate against the supportedSigningAlgorithms                                                                                                                                                          | ["token_endpoint_auth_signing_alg", "id_token_signed_response_alg", "request_object_signing_alg"] | As per the default                                                                                     |



### FetchApiClientFilter
TBC
### FetchTrustedDirectoryFilter
TBC
### FetchApiClientJwksFilter
TBC
### TransportCertValidationFilter
TBC

## Services
### RestJwkSetService
This service provides functionality for retrieving JWKS (JWK Sets) via a REST API call.
See detailed documentation:
[jwks-caching-support](https://github.com/SecureApiGateway/securebanking-openbanking-uk-gateway/tree/master/secure-api-gateway-ig-extensions#jwks-caching-support)
### CaffeineCachingJwkSetService
This service wraps a RestJwkSetService and provides caching support.
See detailed documentation:
[jwks-caching-support](https://github.com/SecureApiGateway/securebanking-openbanking-uk-gateway/tree/master/secure-api-gateway-ig-extensions#jwks-caching-support)
### RsaJwtSignatureValidator
TBC
### TrustedDirectoryService
TBC
### DefaultTransportCertValidator
TBC