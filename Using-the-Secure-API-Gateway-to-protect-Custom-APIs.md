### `IG component`
Using the `Secure API Gateway` to protect custom `APIs` can be done by creating a new route definitely to be deployed with the `secure-api-gateway` and utilising the filters and handlers available with the `Secure API Gateway` to apply security to the endpoint before allowing the request to be forwarded to the implementing component. 

In order to prevent security breaches, `IG` provides a solution for both the authorization level and management of the access levels.
It processes `HTTP` requests and responses by passing them through user-defined chains of filters and handlers. 

### `IG Routes`
* Routes are configuration files used to manage requests. They are flat files in JSON format. 
* Every route consists of a chain of filters, the one that basically dispatches a request and context to an ordered list of filters, and then finally to a handler.
* The routes are a blend of `out-of-the-box` and `scriptable` [filters](https://backstage.forgerock.com/docs/ig/7.2/reference/Filters.html#ScriptableFilter) and [handlers](https://backstage.forgerock.com/docs/ig/7.2/reference/Handlers.html).
* The filters and handlers provide access to both request and response at each step in the chain and make it possible to alter them and collect contextual information too.
* Each route must call a handler to process requests and produce responses to requests.
* When a route has a condition, it can handle only requests that meet the condition. In the opposite case, it can handle any request.
* Each filter references a script that does specific checks for each case. 
* The routes can be found in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/tree/3921c74b1846b73e46d8c21b7123979ad34adc4c/config/7.1.0/securebanking/ig/routes/routes-service) repository.


### `'How to add a new route' guide`
For each type of `Open Banking API` defined in the [OB spec](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/profiles/read-write-data-api-profile.html#overview) there are two different types of routes that need to be implemented: 
* the `consent` route 
* the `access` route which implements the `GET` operation and `submission` route which is in charge of the `POST` operation for the `payment submit`

For examples of routes containing specific filters and handlers that can serve as a starting point in implementing a new route, see [Routes](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Routes) and [Scripts](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts).

The process of implementing a new route involves:

- creating a new route in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/tree/3921c74b1846b73e46d8c21b7123979ad34adc4c/config/7.1.0/securebanking/ig/routes/routes-service) repository
- adding the `route condition` endpoint defined in the [OB spec](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/profiles/read-write-data-api-profile.html#overview) 

etc.
   



