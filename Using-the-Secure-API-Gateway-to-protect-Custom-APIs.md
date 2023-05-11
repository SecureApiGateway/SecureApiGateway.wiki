### `Introduction`

Nowadays, all the `financial organisations` are exposing both their `APIs` and `customers' personal and financial data` to `third-parties`.
 
Obviously, having `sensitive data` exposed it means that there is a strong need to `secure` and `protect` the whole system from all kinds of possible attacks.
In this case `Financial-grade (FAPI)` proves to be an ideal solution because it "provides specific implementation `guidelines` and aims to improve the `security` and `interoperability` of your `APIs`" also being extremely versatile since it can be applied to various types of business `APIs`.

An example of high-level `API access flow` that can become `FAPI` compliant involves the next steps:

* the `Resource Owner` (`user`) accesses the app (`client/tpp`) that provides the `financial service` 
* the `client` redirects the `user` to the `authorization endpoint`, basically the `Authorization/Resource Server` (belonging to the Bank/Business)
* the `Resource Server` asks for the `user's credentials` and then displays a `consent UI/screen` if there is an `authorization scope` to be granted
* the `user` gives his `consent` (can also `reject` it and in which case he will be redirected to the `Home` screen)
* an `authorization code` is issued
* the `client` then requests `authentication` to the `token endpoint` using the `authorization code` previously provided
* the request is `validated`
* with the previous request being `validated`, the `user` can obtain `bank account information` or `initiate/submit a payment` using the `Resource Server`(Bank/Business) that is in charge of all the suitable `validations`

For all the components comprised in the `Secure API Gateway` the `Identity Gateway (IG)` platform acts as the `enforcement point`.  

### `IG component`

Using the `Secure API Gateway` to protect custom `APIs` can be done by creating a new `route` definitely to be deployed with the same system and utilising the `filters` and `handlers` available in order to apply `security` to the `endpoint` before allowing the request to be forwarded to the implementing component. 

In order to prevent `security breaches`, `IG` provides a solution for both `the authorization level` and `management of the access levels`.
It processes `HTTP` `requests` and `responses` by passing them through `user-defined` `chains of filters` and `handlers`. 

### `IG Routes`

* Routes are configuration files used to manage requests. They are flat files in `JSON` format. 
* Every `route` consists of a `chain of filters`, the one that basically dispatches a `request` and `context` to an ordered list of `filters`, and then finally to a `handler`.
* The `routes` are a blend of `out-of-the-box` and `scriptable` [filters](https://backstage.forgerock.com/docs/ig/7.2/reference/Filters.html#ScriptableFilter) and [handlers](https://backstage.forgerock.com/docs/ig/7.2/reference/Handlers.html).
* The `filters` and `handlers` provide access to both `request` and `response` at each step in the chain and make it possible to alter them and collect `contextual information` too.
* Each `route` must call a `handler` to process `requests` and produce `responses` to requests.
* When a `route` has a condition, it can `handle` only `requests` that meet the condition. In the opposite case, it can `handle` any `request`.
* Each `filter` references a `script` that does specific checks for each case. 
* The `routes` can be found in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/tree/3921c74b1846b73e46d8c21b7123979ad34adc4c/config/7.1.0/securebanking/ig/routes/routes-service) repository.

### `'How to add a new route' guide`

#### `Remarks`

As previously stated, the `Secure Gateway API` meets the `FAPI` standards, see [How does the Secure API Gateway use and enforce FAPI](https://github.com/SecureAPIGateway/SecureApiGateway/wiki/About-the-FAPI-Security-Profile(s)#how-does-the-secure-api-gateway-use-and-enforce-fapi). 

For all types of `Business API` the `Secure Gateway API` logic requires the implementation of two/three different kinds of routes:
 
* the `consent` route 
* the `access` and `submission` routes which implement the `GET` operation, respectively the `POST` operation for the `payment submit`
* the `funds confirmation` route in the case of `Open Banking` `APIs` that require it

For examples of `routes` containing specific `Open Banking` `filters` and `handlers` that can serve as a starting point in implementing a new `route`, see [Routes](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Routes) and [Scripts](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts).

#### `Steps to follow`:

The process of implementing a new `route` in case of a custom `API` involves:

* creating a new route in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/tree/3921c74b1846b73e46d8c21b7123979ad34adc4c/config/7.1.0/securebanking/ig/routes/routes-service) repository
* adding the `route condition` `endpoint` defined in the specifications, in the case of `Open Baking APIs` see [OB spec](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/profiles/read-write-data-api-profile.html#overview) 
* adding `Secure API Gateway FAPI compliant` specific `chain of filters` and `handlers`

  * **Observations**: 

    * As previously stated a `route` contains both `out-of-the-box` and `custom/scriptable` `filters` and `handlers`. 

    * For all the routes, there are certain `out-of-the-box`/`custom`(`scriptable`) `filters` and `handlers` that need to be provided `in order to comply` with the `FAPI` standards and achieve a `high level of security`. (**E.g.**: `filters` that validate the `mTLS certificate` against the `Trusted Directory`  in order to ensure that the `certificate` is still associated with the `client` or `filters` that check if the `access_token` was issued to the same `client` as the `certificate's owner`, etc.) 

      * **For a clearer understanding, see the Open Banking conformant routes already implemented:** [Scriptable Fillters provided by the Secure API Gateway](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts).
      * Tipically, the `required filters` for the routes are the ones in charge of achieving a high level of security in order to maintain the `FAPI` compliance.

  * #### `SBAT Fapi Interaction Filter Chain`:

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

### `How to secure a custom API using the Secure API Gateway`:

For a clearer picture of `'how to secure a custom API'` using the `Secure API Gateway`, we will rely on an `"Age verification API"` to serve as an example. 

This type of `API` is an eloquent type of `API` for verifying the `identity` of an individual or business, widely known in the industry as "a quick and easy way to `validate` `credentials` or `identity proofs` on `real-time API platforms`". It basically performs several `checks` for both the `identity` and the `age` of the subject. 

The `'step by step'` process involves:

* creating a new route in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/tree/3921c74b1846b73e46d8c21b7123979ad34adc4c/config/7.1.0/securebanking/ig/routes/routes-service) repository 
* using the `template/generic layout` for an `IG` `route` which is the following:

```json
{
  "name": "routeNo. - Age verification route",
  "auditService": "...",
  "baseURI": "https://&{identity.platform.fqdn}",
  "condition": "${matches(request.uri.path, '...*$')}",
  "handler": {
    "type": "Chain",
    "config": {
      "filters": [
        "SBATFapiInteractionFilterChain",
        {
          "comment": "FilterPurpose",
          "name": "Filter1Name",
          "type": "E.g.: ScriptableFilter",
          "config": {
            "type": "application/x-groovy",
            "file": "ScriptName.groovy"
          },
        ".................................."
        "{FilterN}"
        }
      ],
      "handler": "XReverseProxyHandlerIdentityPlatform"
    }
  }
}
```

* #### Observations:
  * The `route condition`, which is an `endpoint` represents the trigger point for the whole logic of the `route`. It is always defined in the specifications, allowing the access to specific resources. 

    In this case:

  ```json 
  "condition": "${matches(request.uri.path, '/customer-age/v3/attributes*$')}"
  ```

  * adding `multiple custom filters` (`out-of-the-box`, `scriptable`) and `validations` on the `request/response` inside the `route` in order to meet the client's/system's requirements and then dispatching the `request` to a `handler`. See [Filters](https://backstage.forgerock.com/docs/ig/7.2/reference/Filters.html).

    * "`Filters` process the incoming `request` and `context`, pass it on to the next `filter`, and then to a `handler`. After the `handler` produces a `response`, the `filters` process the outgoing `response` and `context` as it makes its way to the client. Note that the same `filter` can process both the incoming `request` and the outgoing `response` but most `filters` do one or the other."

    * Besides `filters`, each route also has a `handler` that processes the `request` and `context` in order to return a `response`. 
      For a better understanding of `'how a handler works'`, see [Handlers](https://backstage.forgerock.com/docs/ig/7.2/reference/Handlers.html).

      In the end, the `handler` forwards the `request` to a `custom service` that implements the required logic.

### `Conclusions`

As has been demonstrated in this article, the `Secure API Gateway` is a modern solution for providing a high level of security to any custom `API` and which enables customers to quickly and simply build specific `APIs` complying with the `FAPI` standards.









 



 








   



