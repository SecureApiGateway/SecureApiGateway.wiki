## Introduction

As previously noted, SAPI-G meets the FAPI standards; see [How does SAPI-G use and enforce FAPI?](FAPI-Security-Profiles#how-does-sapi-g-use-and-enforce-fapi) for further information. 

For all types of business API, the following types of routes need to be implemented for SAPI-G:
 
* Consent route 
* Access and submission routes to implement the GET operation and the POST operation for payment submission.
* Funds confirmation route when required (for example, the Open Banking APIs do require this).

Refer to [Routes](IG-Routes) and [Scripts](IG-Scripts) for examples of prebuilt routes that contain specific Open Banking filters and handlers that you can use as the starting point for adding new routes.

### Add new routes

To add a new route for a custom API:

1. Navigate to config > 7.2.0 > securebanking > ig > routes > routes-service in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk) repository.
1. Create a new route in this location.
1. Add the route condition endpoint defined in the relevant specification. For Open Banking APIs, see the [Open Banking specification](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/profiles/read-write-data-api-profile.html#overview).
1. Add the SAPI-G FAPI compliant chain of filters and handlers: [SBAT Fapi Interaction Filter Chain](s#sbat-fapi-interaction-filter-chain).
1. Add custom filters and handlers as needed to meet your requirements for specific use cases.


#### Notes
* As previously stated, a route contains both OOTB and scriptable filters and handlers. 
* For all the routes, there are certain OOTB/scriptable filters and handlers that need to be included to comply with the FAPI standards and achieve a high level of security. For example, filters that validate the mTLS certificate against the Trusted Directory to ensure the certificate is still associated with the client, or filters that check that the access_token was issued to the same client as the certificate's owner.
* Typically, the required filters are the ones needed to achieve high levels of security and maintain FAPI compliance.

Refer to the Open Banking conformant routes that are prebuilt for more information: [Routes](IG-Routes), along with the prebuilt ScriptableFilters and ScriptableHandlers: [Scripts](IG-Scripts).

#### SBAT Fapi Interaction Filter Chain

This filter chain sets the `x-fapi-interaction-id` header (if it's not provided in the request) and also sets the transaction context to the `x-fapi-interaction-id` value. This means that if the `TransactionIdOutboundFilter` is specified on any handlers used by the chain, the `x-fapi-interaction-id` value will be passed onward in the `X-ForgeRock-TransactionId` header.
* Filter chain source: [SBAT Fapi Interaction Filter Chain](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.2.0/securebanking/ig/config/dev/config/config.json#L147)

##### FapiInteractionIdFilter

This filter adds the `x-fapi-interaction-id` header to the request if it does not already exist.
* Filter source: openig-core-x.x.x.jar

##### FapiTransactionIdFilter

This filter copies the `x-fapi-interaction-id` header to the TransactionIdContext (`X-ForgeRock-TransactionID` header).
* Filter source: [FapiTransactionIdFilter](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.2.0/securebanking/ig/scripts/groovy/FapiTransactionIdFilter.groovy)
* Filter processing:
    * The script sets the TransactionIdContext to the same value as the `x-fapi-interaction-id` header if it is set. This means that the `X-ForgeRock-TransactionID` header sent to Identity Cloud or the Identity Platform will have the same value as the `x-fapi-interaction-id` header, which allows you to find all related log entries when a TPP provides a customer with the `x-fapi-interaction-id` value returned in a failing request's response headers.

##### SapiLogAttachedExceptionFilter

This filter logs any unhandled exceptions, installed after the FapiTransactionIdFilter so that the txId being logged is set to the `x-fapi-interaction-id`.
* Filter source: [SapiLogAttachedExceptionFilterHeaplet.java](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/secure-api-gateway-ig-extensions/src/main/java/com/forgerock/sapi/gateway/common/exception/SapiLogAttachedExceptionFilterHeaplet.java)
* Filter processing:
    * Heaplet which creates a LogAttachedExceptionFilter.
    * For SAPI-G, we are aliasing this filter as SapiLogAttachedExceptionFilter because we want to control where the filter is installed in a filter chain. The default installation in the Router results in an invalid transactionId because it is before the filter that sets the transactionId for SAPI-G. The default installation is still being kept and this filter will handle any exceptions that are raised between the two filters.

##### FapiCompliantAuthorizeRequestFilter

This filter checks that calls to the /authorize endpoint are correctly formed and valid.
* Filter source: [FapiCompliantAuthorizeRequestFilter.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.2.0/securebanking/ig/scripts/groovy/FapiCompliantAuthorizeRequestFilter.groovy)
* Filter processing:
  * This filter ensures that the API is both OAuth 2.0 and FAPI compliant. See details inside the [script implementation](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.2.0/securebanking/ig/scripts/groovy/FapiCompliantAuthorizeRequestFilter.groovy).  


