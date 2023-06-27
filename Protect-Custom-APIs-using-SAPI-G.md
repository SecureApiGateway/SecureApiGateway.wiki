## Introduction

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

## IG component

Using the `Secure API Gateway` to protect custom `APIs` can be done by creating a new `route` definitely to be deployed with the same system and utilising the `filters` and `handlers` available in order to apply `security` to the `endpoint` before allowing the request to be forwarded to the implementing component. 

In order to prevent `security breaches`, `IG` provides a solution for both `the authorization level` and `management of the access levels`.
It processes `HTTP` `requests` and `responses` by passing them through `user-defined` `chains of filters` and `handlers`. 

## IG Routes

* Routes are configuration files used to manage requests. They are flat files in `JSON` format. 
* Every `route` consists of a `chain of filters`, the one that basically dispatches a `request` and `context` to an ordered list of `filters`, and then finally to a `handler`.
* The `routes` are a blend of `out-of-the-box` and `scriptable` [filters](https://backstage.forgerock.com/docs/ig/7.2/reference/Filters.html#ScriptableFilter) and [handlers](https://backstage.forgerock.com/docs/ig/7.2/reference/Handlers.html).
* The `filters` and `handlers` provide access to both `request` and `response` at each step in the chain and make it possible to alter them and collect `contextual information` too.
* Each `route` must call a `handler` to process `requests` and produce `responses` to requests.
* When a `route` has a condition, it can `handle` only `requests` that meet the condition. In the opposite case, it can `handle` any `request`.
* Each `filter` references a `script` that does specific checks for each case. 
* The `routes` can be found in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/tree/3921c74b1846b73e46d8c21b7123979ad34adc4c/config/7.1.0/securebanking/ig/routes/routes-service) repository.

