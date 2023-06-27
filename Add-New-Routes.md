## How to add a new route' guide

### Remarks

As previously stated, the `Secure Gateway API` meets the `FAPI` standards, see [How does the Secure API Gateway use and enforce FAPI](https://github.com/SecureAPIGateway/SecureApiGateway/wiki/About-the-FAPI-Security-Profile(s)#how-does-the-secure-api-gateway-use-and-enforce-fapi). 

For all types of `Business API` the `Secure Gateway API` logic requires the implementation of two/three different kinds of routes:
 
* the `consent` route 
* the `access` and `submission` routes which implement the `GET` operation, respectively the `POST` operation for the `payment submit`
* the `funds confirmation` route in the case of `Open Banking` `APIs` that require it

For examples of `routes` containing specific `Open Banking` `filters` and `handlers` that can serve as a starting point in implementing a new `route`, see [Routes](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Routes) and [Scripts](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts).

### Steps to follow:

The process of implementing a new `route` in case of a custom `API` involves:

* creating a new route in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/tree/3921c74b1846b73e46d8c21b7123979ad34adc4c/config/7.1.0/securebanking/ig/routes/routes-service) repository
* adding the `route condition` `endpoint` defined in the specifications, in the case of `Open Baking APIs` see [OB spec](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/profiles/read-write-data-api-profile.html#overview) 
* adding `Secure API Gateway FAPI compliant` specific `chain of filters` and `handlers`

  * **Observations**: 

    * As previously stated a `route` contains both `out-of-the-box` and `custom/scriptable` `filters` and `handlers`. 

    * For all the routes, there are certain `out-of-the-box`/`custom`(`scriptable`) `filters` and `handlers` that need to be provided `in order to comply` with the `FAPI` standards and achieve a `high level of security`. (**E.g.**: `filters` that validate the `mTLS certificate` against the `Trusted Directory`  in order to ensure that the `certificate` is still associated with the `client` or `filters` that check if the `access_token` was issued to the same `client` as the `certificate's owner`, etc.) 

      * **For a clearer understanding, see the Open Banking conformant routes already implemented:** [Scriptable Fillters provided by the Secure API Gateway](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts).
      * Tipically, the `required filters` for the routes are the ones in charge of achieving a high level of security in order to maintain the `FAPI` compliance.

  * #### SBAT Fapi Interaction Filter Chain:

    This `filter chain` will set the `x-fapi-interaction-id` (if not provided in the request) and also set the `transaction context` to the `x-fapi-interaction-id` value. This means that if the `'TransactionIdOutboundFilter'` is specified on any `handlers` used by the `chain` the `x-fapi-interaction-id` value will be passed onward in the `X-ForgeRock-TransactionId` header.

    * Filter chain source: [SBAT Fapi Interaction Filter Chain](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/3921c74b1846b73e46d8c21b7123979ad34adc4c/config/7.1.0/securebanking/ig/config/dev/config/config.json#L147)

    #### 1. FapiInteractionIdFilter

    This `filter` adds the `x-fapi-interaction-id` header if one was not present in the request.
    * Filter source: `openig-core-7.1.0.jar`

    #### 2. FapiTransactionIdFilter

    This `filter` copies the `x-fapi-interaction-id` header to the `TransactionIdContext`.
    * Filter source: [FapiTransactionIdFilter](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/FapiTransactionIdFilter.groovy)
    * Filter processing:
      * The `script` sets the `TransactionIdContext` to be the same value as the `x-fapi-interaction-id` if it is set. This means that the `X-ForgeRock-TransactionID` header sent to the `ForgeRock platform` will be set to the same value as the `x-fapi-interaction-id` header. This will allow searching for all related log entries when a `TPP` provides a `customer` with the `x-fapi-interaction-id` value returned in a failing request's response headers.

    #### 3. SapiLogAttachedExceptionFilter

    This `filter` logs any `unhandled exceptions`, installed after the `FapiTransactionIdFilter` so that the `txId` being logged is set to the `x-fapi-interaction-id`.
    * Filter source: [SapiLogAttachedExceptionFilterHeaplet.java](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/secure-api-gateway-ig-extensions/src/main/java/com/forgerock/sapi/gateway/common/exception/SapiLogAttachedExceptionFilterHeaplet.java)
    * Filter processing:
      * Heaplet which creates a `LogAttachedExceptionFilter`
      * For `Secure API Gateway` we are aliasing this `filter` as `SapiLogAttachedExceptionFilter`. We want to control where the `filter` gets installed in a `filter chain`.
        The default installation in the `Router` causes us to have output which includes an invalid `transactionId` due to it being before the `filter` that sets the `transactionId` for the `Secure API Gateway`.
        The default installation is still being kept and this will `handle` any `exceptions` that are raised in between the two `filters`.

    #### 4. FapiCompliantAuthorizeRequestFilter

    This `filter` checks that the call to the `/authorize endpoint` has a proper and valid `format`.
    * Filter source: [FapiCompliantAuthorizeRequestFilter.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/FapiCompliantAuthorizeRequestFilter.groovy)
    * Filter processing:
      * This `script` ensures that the `API` is both `OAuth 2.0` and `FAPI` compliant. See details inside the [script implementation](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/FapiCompliantAuthorizeRequestFilter.groovy).  

* adding custom `filters` and `handlers` for `particular cases` in order to meet the `client`'s needs/requirements

