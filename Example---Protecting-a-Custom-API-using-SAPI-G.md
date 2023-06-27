## Introduction

To demonstrate how you can secure a custom API using SAPI-G, we will use the Age Verification API as an example. 

This type of API verifies the identity of an individual and is widely known in the industry as "a quick and easy way to validate credentials or identity proofs on real-time API platforms". It performs several checks on both the identity and age of the user.

## Example

1. Navigate to config > 7.1.0 > securebanking > ig > routes > routes-service in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk) repository.
1. Create a new route in this location using the standard layout for an IG route:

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

3. Modify the route as needed, bearing in mind the following points:
    * The route `condition` is an endpoint that represents the trigger point for the whole logic of the route. It should always be defined to allow access to specific resources. For example, you might set this as follows for this use case: 
      ```json 
      "condition": "${matches(request.uri.path, '/customer-age/v3/attributes*$')}"
      ```
    * Add multiple custom `filters` (OOTB and scriptable) and validations to the request/response inside the route in order to achieve your requirements and then dispatch the request to a `handler`. 
        * Filters process the incoming request and context, pass it on to the next filter and then to a handler. After the handler produces a response, the filters process the outgoing response and context as it makes its way to the client. The same filter _can_ process both the incoming request and the outgoing response but most filters do one or the other.
        * Each route has a handler that processes the request and context in order to return a response. The handler forwards the request to a custom service that implements the required logic.

      See [Filters](https://backstage.forgerock.com/docs/ig/2023.4/reference/Filters.html) and [Handlers](https://backstage.forgerock.com/docs/ig/2023.4/reference/Handlers.html) for further information.









 



 








   



