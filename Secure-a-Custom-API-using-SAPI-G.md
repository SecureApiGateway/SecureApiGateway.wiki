## How to secure a custom API using the Secure API Gateway:

For a clearer picture of `'how to secure a custom API'` using the `Secure API Gateway`, we will rely on an `"Age verification API"` to serve as an example. 

This type of `API` is an eloquent type of `API` for verifying the `identity` of an individual or business, widely known in the industry as "a quick and easy way to `validate` `credentials` or `identity proofs` on `real-time API platforms`". It basically performs several `checks` for both the `identity` and the `age` of the subject. 

The step by step process involves:

* creating a new route in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/tree/3921c74b1846b73e46d8c21b7123979ad34adc4c/config/7.1.0/securebanking/ig/routes/routes-service) repository 
* using the `template/generic layout` for an `IG` `route` which is the following:

```json
{
  "name": "routeNo. - Age verification route",
  "auditService": "...",
  "baseURI": "https://&{tenant-env-fqdn}",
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

* ### Observations:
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

## Conclusions

As has been demonstrated in this article, the `Secure API Gateway` is a modern solution for providing a high level of security to any custom `API` and which enables customers to quickly and simply build specific `APIs` complying with the `FAPI` standards.









 



 








   



