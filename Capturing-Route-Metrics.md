# Overview

The [RouteMetricsFilter](IG-Extensions-Java-Module#routemetricsfilter)
can be used to capture metrics relating to route usage and performance. To capture metrics for a route, this filter needs to be installed as the first filter in the route's chain, see [example](IG-Extensions-Java-Module#usage-10)

A metrics event is produced each time the filter processes a request, the event is then published. 

Currently, the only publisher implementation supported is one which uses a logger. Data can then be extracted from the log file using a
third party tool such as Google Cloud Log router or Logstash.

# Metrics event schema

| Field      | Type        | Comments                                                                                                                                                                                                                                                                                                                                |
|------------|-------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| timestamp  | long        | epoch millis                                                                                                                                                                                                                                                                                                                            |
| eventType  | String      | "route-metrics" <br/> Used to identify the type of event (may support multiple in future)                                                                                                                                                                                                                                               |
| routeId | String      | IG route handling the HTTP Request                                                                                                                                                                                                                                                                                                      |
| httpMethod | String | GET/POST/... etc                                                                                                                                                                                                                                                                                                                        | 
| requestPath | String      | path portion of the request URI                                                                                                                                                                                                                                                                                                         |
| httpStatusCode | 	int	       | Status Code of the HTTP Response                                                                                                                                                                                                                                                                                                        |
| successResponse | 	boolean	   | Indicates if the httpStatusCode represents a successful response <br/> This makes querying the data easier                                                                                                                                                                                                                              |
| responseTimeMillis | 	long	      |                                                                                                                                                                                                                                                                                                                                         |
| fapiInteractionId | String | The x-fapi-interaction-id returned in the response header, which allows us to trace this request through the platform |
| apiClientId | 	String	    | The id of the ApiClient making the request                                                                                                                                                                                                                                                                                              |
| apiClientOrgId | 	String	    | The organisation that the ApiClient belongs to                                                                                                                                                                                                                                                                                          |
| softwareId | String | The id of the Software Statement that the ApiClient used to register (via DCR) |
| trustedDirectory	| String	     | The trusted directory that the ApiClient is registered with                                                                                                                                                                                                                                                                             |
| context | Json object	 | Additional contextual data can be added here <br/><br/> An example field that we will include here is "grant_type", this will be specified when the access_token endpoint is called and will indicate which grant_type has been requested (client_credentials / authorization_code) as these code paths have very different behaviours. |

Example:
```json
{
  "httpStatusCode": 201,
  "requestPath": "/open-banking/v3.1.10/aisp/account-access-consents",
  "routeId": "10-ob-account-consent",
  "httpMethod": "POST",
  "eventType": "route-metrics",
  "fapiInteractionId":"3298f823-e804-4fba-bdb7-c13649091f1a",
  "trustedDirectory": "OpenBankingUK",
  "context": {},
  "timestamp": 1697459580700,
  "successResponse": true,
  "apiClientOrgId": "0015800001041REAAY",
  "responseTimeMillis": 78,
  "apiClientId": "dba9c124-6a02-4108-9f7f-16653f5f486f"
}
```

## Metrics Context information
The data contained in the `context` field of the event can be customised.

The following example is from a route protecting the AS OAuth2.0 token endpoint (/access_token).

Custom contextual information is added to this metrics event to identify the grant_type of the token request, see
context.grant_type field.
```json
{
    "responseTimeMillis": 230,
    "apiClientId": "9ab9e6f5-7d0a-4c86-8c11-6412a22a5e75",
    "httpMethod": "POST",
    "httpStatusCode": 200,
    "eventType": "route-metrics",
    "fapiInteractionId":"3298f823-e804-4fba-bdb7-c13649091f1a",
    "routeId": "05-ob-as-token-endpoint",
    "timestamp": 1698672400918,
    "context": {
      "grant_type": "client_credentials",
      "scopes": ["payment", "openid"]
    },
    "requestPath": "/am/oauth2/realms/root/realms/alpha/access_token",
    "successResponse": true,
    "apiClientOrgId": "0015800001041REAAY",
    "trustedDirectory": "OpenBanking Ltd"
}
```

Context data is supplied using a `com.forgerock.sapi.gateway.metrics.MetricsContextSupplier` instance configured on
the RouteMetricsFilter. By default, no supplier is configured and a default implementation which returns no data is used.

OOTB [TokenEndpointMetricsContextSupplier](IG-Extensions-Java-Module#tokenendpointmetricscontextsupplier) is available
for use in token endpoint routes.

### Writing a custom MetricsContextSupplier

To provide custom context information, a new impl of `com.forgerock.sapi.gateway.metrics.MetricsContextSupplier` needs
to be created, below is the interface definition
```java
/**
 * Supplies context data to store in the RouteMetricsEvent.context field.
 * <p>
 * This data is optional, it allows routes to supply additional custom contextual information about a request.
 */
public interface MetricsContextSupplier {
    
    /**
     * Extract Metrics Context information for the given HTTP Request and Request Context.
     *
     * @param requestContext HTTP request's Context which may be used to extract metrics context information from
     * @param request        HTTP request which may be used to extract metrics context information from
     * @return Map<String, Object> the metrics context information for this request, NOTE: must be serializable to JSON using
     * the {@link org.forgerock.http.util.Json#writeJson(Object)} method. When there is no context information to report
     * then an empty Map should be returned.
     */
    Map<String, Object> getMetricsContext(Context requestContext, Request request);

}

```

The getMetricsContext method needs to be implemented to return a Map representing the context information for the
particular request. Data can be extracted from either, or both, of the HTTP Request object and the filter Context object.

As metrics are serialised to JSON, then the result must be a Map that can be serialized using the Jackson library. If
this is not the case, then the publisher will fail to publish the metrics event.

The new implementation needs to define a Heaplet so that it can be created using IG config, then it can be configured 
using the `metricsContextSupplier` configuration option for the RouteMetricsFilter that wishes to use the impl.
