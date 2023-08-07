## Introduction

Nowadays, all financial organisations expose both their APIs and their customers' personal and financial data to third parties.
 
Exposing sensitive data means you need to secure and protect the whole system from all kinds of possible attacks.
Financial-grade (FAPI) is an ideal solution to this because it "provides specific implementation guidelines and aims to improve the security and interoperability of your APIs" and is also extremely versatile because it can be applied to various types of business APIs.

The following example illustrates a high-level API access flow that could become FAPI compliant:

1. The Resource Owner (user) accesses the app (client/tpp) that provides the financial service.
1. The client redirects the user to the authorization endpoint (the Resource Server which belongs to the bank or business).
1. The Resource Server prompts for the user's credentials and then displays a consent screen if an authorization scope needs to be granted.
1. The user gives their consent (they can also reject it, in which case they will be redirected to the Home page).
1. An authorization code is issued.
1. The client then requests authentication to the token endpoint using the authorization code previously provided.
1. The request is validated.
1. The user can then obtain bank account information or initiate/submit a payment using the Resource Server.

Identity Gateway (IG) acts as the enforcement point for all elements of SAPI-G.  

## IG

You can use SAPI-G to protect custom APIs by creating a new route that is deployed with the same system, and use the available filters and handlers to secure the endpoint before allowing the request to be forwarded to the relevant component. 

In order to prevent security breaches, IG provides a solution for both the authorization level and management of the access levels.
It processes HTTP requests and responses by passing them through user-defined chains of filters and handlers. 

### IG Routes

* Routes are configuration files used to manage requests. They are flat files in JSON format. 
* Every route consists of a chain of filters, including one that dispatches a request and context to an ordered list of filters, and then one that passes the request to a handler.
* The SAPI-G routes utilise a mix of Out Of The Box (OOTB) and scriptable [filters](https://backstage.forgerock.com/docs/ig/2023.4/reference/Filters.html#ScriptableFilter) and [handlers](https://backstage.forgerock.com/docs/ig/2023.4/reference/Handlers.html).
* The filters and handlers provide access to both the requests and responses for each step in the chain, and also make it possible to alter them and collect contextual information.
* Each route must call a handler to process requests and produce responses to requests.
* When a route has a condition, it can only handle requests that meet that condition. If there is no condition, the route can handle any requests.
* Each filter references a script that does specific checks for each case. 
* The prebuilt routes can be found in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/tree/3921c74b1846b73e46d8c21b7123979ad34adc4c/config/7.2.0/securebanking/ig/routes/routes-service) repository.
* Details about the prebuilt routes, and scriptable filters and handlers can be found on the wiki:
    * [Routes](IG-Routes)
    * [ScriptableFilters](IG-Scripts/#scriptablefilters) 
    * [ScriptableHandlers](IG-Scripts/#scriptablehandlers) 

## Next steps
Refer to the following pages for further information:
* [Add New Routes](Add-New-Routes)
* [Example - Protecting a Custom API using SAPI-G](Example---Protecting-a-Custom-API-using-SAPI-G)