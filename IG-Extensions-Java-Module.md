# Overview
IG Extensions Java Module: [secure-api-gateway-ig-extensions]( https://github.com/SecureApiGateway/securebanking-openbanking-uk-gateway/tree/master/secure-api-gateway-ig-extensions)

This module extends the functionality provided by IG to fit the Secure API Gateway use case, this includes:
* Filters
  * These are reusable, configurable Filters that can be added into IG routes, example: FAPIAdvancedDCRValidationFilter can be added to a DCR route in order to validate that a request will produce an OAuth2 client that is FAPI compliant.
* Services
  * Classes which provide functionality that can be reused in Filters and Scripts, example: RsaJwtSignatureValidator (which validates a SignedJwt)
* Data model objects
  * Classes which model data types used by SAPI-G to implement functionality, such as ApiClient class which models the apiClient managed object in IDM
* Util methods

Documentation for individual Filters and Services will be provided in subsequent sections.

## Filters
### FAPIAdvancedDCRValidationFilter
TBC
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
TBC
### CaffeineCachingJwkSetService
TBC
### RsaJwtSignatureValidator
TBC
### TrustedDirectoryService
TBC
### DefaultTransportCertValidator
TBC