# Overview
IG Extensions Java Module: [secure-api-gateway-ig-extensions]( https://github.com/SecureApiGateway/securebanking-openbanking-uk-gateway/tree/master/secure-api-gateway-ig-extensions)

This module extends IG to provide functionality required by a Secure API Gateway. The aim is to provide reusable and configurable components which allow a Secure API Gateway to be built for different use cases (rather than Open Banking specific). For example, provide functionality relating to the [FAPI (Financial Grade Api) standard](https://openid.net/wg/fapi/), provide a generic Trusted Directory implementation and so forth.

Overview of functionality provided:
* Filters
  * These are reusable, configurable Filters that can be added into IG routes, example: FAPIAdvancedDCRValidationFilter can be added to a DCR route in order to validate that a request will produce an OAuth2 client that is FAPI compliant.
* Services
  * Classes which provide functionality that can be reused in Filters and Scripts, example: RsaJwtSignatureValidator (which validates a SignedJwt)
* Data model objects
  * Classes which model data types used by SAPI-G to implement functionality, such as ApiClient class which models the apiClient managed object in IDM and TrustedDirectory which models the configuration of a Trusted Directory instance (such as the Open Banking Directory) to allow registration and validation functionality to be built in a generic fashion.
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