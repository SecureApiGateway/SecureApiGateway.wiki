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
Using the `Secure API Gateway` to protect custom `APIs` can be done by creating a new route definitely to be deployed with the same system and utilising the `filters` and `handlers` available in order to apply `security` to the `endpoint` before allowing the request to be forwarded to the implementing component. 

In order to prevent `security breaches`, `IG` provides a solution for both `the authorization level` and `management of the access levels`.
It processes `HTTP` `requests` and `responses` by passing them through `user-defined` `chains of filters` and `handlers`. 

### `IG Routes`
* Routes are configuration files used to manage requests. They are flat files in `JSON` format. 
* Every route consists of a chain of filters, the one that basically dispatches a request and context to an ordered list of filters, and then finally to a handler.
* The routes are a blend of `out-of-the-box` and `scriptable` [filters](https://backstage.forgerock.com/docs/ig/7.2/reference/Filters.html#ScriptableFilter) and [handlers](https://backstage.forgerock.com/docs/ig/7.2/reference/Handlers.html).
* The filters and handlers provide access to both request and response at each step in the chain and make it possible to alter them and collect contextual information too.
* Each route must call a handler to process requests and produce responses to requests.
* When a route has a condition, it can handle only requests that meet the condition. In the opposite case, it can handle any request.
* Each filter references a script that does specific checks for each case. 
* The routes can be found in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/tree/3921c74b1846b73e46d8c21b7123979ad34adc4c/config/7.1.0/securebanking/ig/routes/routes-service) repository.

### `'How to add a new route' guide`

#### `Remarks`
As previously stated, the `Secure Gateway API` meets the `FAPI` standards, see [How does the Secure API Gateway use and enforce FAPI](https://github.com/SecureAPIGateway/SecureApiGateway/wiki/About-the-FAPI-Security-Profile(s)#how-does-the-secure-api-gateway-use-and-enforce-fapi). 

For all types of `Business API` the `Secure Gateway API` logic requires the implementation of two/three different kinds of routes: 
* the `consent` route 
* the `access` and `submission` routes which implement the `GET` operation, respectively the `POST` operation for the `payment submit`
* the `funds confirmation` route in the case of `Open Banking` `APIs` that require it

For examples of `routes` containing specific `filters` and `handlers` that can serve as a starting point in implementing a new `route`, see [Routes](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Routes) and [Scripts](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts).

#### `Steps to follow`
The process of implementing a new `route` in case of a custom `API` involves:

* creating a new route in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/tree/3921c74b1846b73e46d8c21b7123979ad34adc4c/config/7.1.0/securebanking/ig/routes/routes-service) repository
* adding the `route condition` `endpoint` defined in the specifications, in the case of `Open Baking APIs` see [OB spec](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/profiles/read-write-data-api-profile.html#overview) 
* adding `Secure API Gateway FAPI compliant` specific `chain of filters` and `handlers`

  * **Observations**: 
    * As previously stated a `route` contains both `out-of-the-box` and `custom/scriptable` `filters` and `handlers`. 

    * For all the routes, there are certain `out-of-the-box`/`custom`(`scriptable`) `filters` and `handlers` that need to be provided `in order to comply` with the `FAPI` standards and achieve a `high level of security`. (**E.g.**: `filters` that validate the `mTLS certificate` against the `Trusted Directory`  in order to ensure that the `certificate` is still associated with the `client` or filters that check if the `access_token` was issued to the same `client` as the `certificate's owner`, etc.) 

      * **For a clearer understanding, see** [Scriptable Fillters provided by the Secure API Gateway](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts).
      * Tipically, the `required filters` for most of the routes are the ones in charge of achieving a high level of security (certificate checks, signatures, etc.) in order to maintain the `FAPI` conformance.

  * #### `Required filters`:
    1. #### AddDetachedSig 

       This `filter` adds a detached signature to the `HTTP` response.
       * Filter source: [AddDetachedSig.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/AddDetachedSig.groovy)
       * Process type: **REQUEST**
       * Filter processing:
         * The detached signature is a `signed JWT` with the response entity as the payload. The `JWT` is added as a `response header` with the `payload removed`.
         * If there is an error creating the `signed JWT` or the `detached signature` has the wrong number of dots, an `Internal Server Error` is returned.

    2. #### ObResponseCheck

       This `filter` checks for an `Open Banking compliant header` and adds one if it's missing and also ensures the response is compliant. 

       * Filter source: [ObResponseCheck.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ObResponseCheck.groovy)
       * Process type: **RESPONSE**
       * Filter processing:
         * Ensures that the response has a `FAPI interaction ID header`. If the response doesn't already contain the `x-fapi-interaction-id` header, then the filter will generate a random one.
         * Verifies the response status. If the status is in the client or server error response families and the error is not compliant with the `Open Banking Specifications`, the response body is modified accordingly.

    3. #### CertificateThumbprintFilter-1

       This `filter` extracts client certificate thumbprint for cert bound access tokens.
    
       * Filter source: [CertificateThumbprintFilter-1](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ObResponseCheck.groovy)
       * Process type: **REQUEST**
       * Filter processing:
         * References the [ReturnInvalidCnfKeyError.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ReturnInvalidCnfKeyError.groovy) script.
         * If the client is valid/authorized, `continue` the filter chain.

    4. #### OAuth2ResourceServerFilter-OB

       This `filter` validates a request containing an `OAuth 2.0 access token`.
    
       * Filter source: [OAuth2ResourceServerFilter-OB](https://backstage.forgerock.com/docs/ig/7.2/reference/Filters.html#OAuth2ResourceServerFilter)
       * Process type: **REQUEST**
       * Filter processing:
         * Extracts the `access token` from the `request header`.
         * Uses the `configured access token resolver` to resolve `the access token` against an `authorization server`, and validate the `token claims`.
         * Checks that the `token` has the `scopes` required by the filter configuration.
         * Injects the `access token info` into the [OAuth2Context](https://backstage.forgerock.com/docs/ig/7.2/reference/RequestsResponsesContexts.html#OAuth2Context).

    5. #### ApiClientRoleCheck

       This `filter` checks transport `certificate` for `roles` appropriate to request. 

      * Filter source: [ApiClientRoleCheck.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ApiClientRoleCheck.groovy)
      * Process type: **REQUEST**
      * Filter processing:
        * If the `ApiClient` includes `PISP role`, `continue` the filter chain. 

    6. #### Grant Type Verifier

       This `filter` verifies that the current `access token's grant type` is allowed in the **allowedGrantType** field.

       * Filter source: [GrantTypeVerifier.groovy](https://github.com/SecureApiGateway/securebanking-openbanking-uk-gateway/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/GrantTypeVerifier.groovy)
       * Process type: **REQUEST**
       * Filter processing:
         * If the `grant type` value is `validated`, `continue` the filter chain.
         * If the `grant type` does `not correspond` to the configured one, a `401 Unauthorized` error is returned and the filter chain is `interrupted`.

     7. #### ProcessDetachedSig

        This `filter` checks the `incoming detached signature` and saves it to the route state. If the `detached signature` is for an `unencoded payload`, `validation` is also performed.
        * Filter source: [ProcessDetachedSig.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ProcessDetachedSig.groovy)
        * Process type: **REQUEST**
        * Filter processing:
          * The filter only applies if the request method is `POST`.
          * Parses `API` version from the `inbound request`.
          * If the `API` version cannot be parsed from the inbound request, a `Bad Request` response is returned.
          * Builds the `JWT` from the detached header.
          * If the `detached signature header` is `missing` from the `inbound request` or the `detached signature` has the wrong number of dots, a `Bad Request` response is returned.
        * Retrieves the `JWS header` and checks it for the b64 `claim`:
          * If the `b64 claim` exists and is set to false, and the `API` version is 3.1.3 or lower, then it is accepted and the detached signature is validated as a `non-base64 payload`.
          * If the `b64 claim` exists and the `API` version is 3.1.4 or higher, then it is rejected.
          * If the `b64 claim` does not exist and the `API` version is 3.1.4 or higher, then it is accepted and the `detached signature` is `validated` as a standard `base64 payload`.

    8. #### JwkmsBuildSSA
      
       This `filter` creates the `SSA payload`.
       * Filter source: [JwkmsBuildSSA.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/JwkmsBuildSSA.groovy)
       * Process type: **REQUEST**
       * Filter processing:
         * Checks that the `client certificate` contains all the `required` details.
         * If the `certificate` itself is missing, or does not contain a `CN` or `org identifier`, a `Bad Request` response is returned.
         * If the `org identifier` is the `wrong length`, a `Forbidden` response is returned.
         * Builds the `SSA payload`.

     9. #### JWKSProxyProcessRequest

        This filter checks the jwks_uri against a list of authorised JWKS hosts.
        * Filter source: [JWKSProxyProcessRequest.groovy](https://github.com/SecureApiGateway/securebanking-openbanking-uk-gateway/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/JWKSProxyProcessRequest.groovy)
        * Process type: **REQUEST**
        * Filter processing:
          * If the `proxy URL` is badly formatted, a `Bad Request` response is returned.
          * If the `authorised JWKS hosts` list is missing or cannot be parsed, an `Internal Server Error` is returned.
          * If one of the `authorised hosts` is not permitted, a `Forbidden` response is returned. 

    10. #### ParseCertificate

        This `filter` retrieves the certificate from the header, processes it and saves it to the **clientCertificate** object.
        * Filter source: [ParseCertificate.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ParseCertificate.groovy)
        * Process type: **REQUEST**
        * Filter processing:
          * Retrieves a `certificate` from the `configured header` on the parameter **routeArgCertificateHeader**. 
          * If the `header` is not found, an error response is returned.
          * If the `header` is found, the value is `URL decoded` and then `initialised as an X.509 certificate`. The resulting object is saved to the attributes context under the **clientCertificate** object.

* adding custom `filters` and `handlers` for `particular cases` in order to meet the `client`'s needs/requirements








   



