This page is kept up to date with information regarding the functionality offered by the Secure API Gateway. The Secure API Gateway is currently in development and has not been released yet. However, there is significant functionality that is already available and as more functionality and routes are implemented this page will be updated to reflect that. 

**Note:** The tags may be found on the repositories and indicate only the functionality provided by the code associated with that tag. These are not release tags, and do not tally with the versions found in the Java Pom files. Because the Secure API Gateway is still in development the team are using SNAPSHOT project versions to speed up development. So, checking out the Alpha1 version of the securebanking-openbanking-uk-rs project and building it will produce a 1.1.1-SNAPSHOT jar file for example. 

## How Status is reported 

The status is reported in terms of which 'Journeys' are supported. Each sprint the team will work on a new journey which will affect many of the repos and components. For example, support for the _Create Domestic Payment_ journey affects the following repositories;
* securebanking-openbanking-uk-gateway - contains the IG route definitions that are the entry point for the TPP. This route performs the authentication and authorization around the request. It will do;
    - MTLS certificate checking, 
    - Validation of the provided OAuth2 access token (with the FR Platform) 
    - Ensure that the access_token was granted to the ApiClient associated with the MTLS certificate
    - call the ForgeRock Platform to see if the ApiClient roles, access_token scopes and user consent are all sufficient to authorize access to the API.
    - The route will also do validation of headers, interaction ids, idempotency check etc.   
* securebanking-openbanking-uk-fidc-initialiser - Each journey will require new managed object definitions to be defined in the ForgeRock platform, along with scripted support for the routes in the access management policy to check that the ApiClient has sufficient roles and scopes and that consent has been granted.
* securebanking-openbanking-uk-rs - Support must be added in the mock bank to process the request and produce a Domestic Payment Journey
* securebanking-openbanking-uk-rcs - Support for the Remote Consent Pages to support Create Domestic Payment Consent journey that is necessary to allow the creation of the consent necessary for the successful authorization of the TPP request in this Create Payment Consent journey.

And so it can be seen that each journey will involve most of the repositories that make up the Secure API Gateway. This means that when we implement a new Journey we will add a new tag to all of the repositories that comprise the Secure API Gateway.

* [Dynamic Client Registration](#Dynamic-Client-Registration)

# Dynamic Client Registration

| Version | Tag                       | Tag                       |
|---------|---------------------------|---------------------------|
| 3.2     | Alpha1                    | Alpha2                    |
| 3.3     | Not Implemented (No CIBA) | Not Implemented (No CIBA) |

# Open Banking APIs 

## Accounts and Transactions APIs

| Open Banking API   | Tag    | Tag    | Tag  |
|--------------------|--------|--------|------|
| Account Consents   | Alpha1 | Alpha2 |v1.0.0|
| Accounts           | Alpha1 | Alpha2 |v1.0.0|
| Balances           | Alpha1 | Alpha2 |v1.0.0|
| Transactions       | Alpha1 | Alpha2 |v1.0.0|
| Beneficiaries      | Alpha1 | Alpha2 |v1.0.0|
| Direct Debits      | Alpha1 | Alpha2 |v1.0.0|
| Standing Orders    | Alpha1 | Alpha2 |v1.0.0|
| Products           | Alpha1 | Alpha2 |v1.0.0|
| Offers             | Alpha1 | Alpha2 |v1.0.0|
| Parties            | Alpha1 | Alpha2 |v1.0.0|
| Scheduled Payments | Alpha1 | Alpha2 |v1.0.0|
| Statements         | Alpha1 | Alpha2 |v1.0.0|

## Payments Initiation APIs

| Open Banking API                         | Tag             | Tag    | Tag  |
|------------------------------------------|-----------------|--------|------|
| Domestic Payment Consents                | Alpha1          | Alpha2 |v1.0.0|
| Domestic Payments                        | Alpha1          | Alpha2 |v1.0.0|
| Domestic Scheduled Payment Consents      | Alpha1          | Alpha2 |v1.0.0|
| Domestic Scheduled Payment               | Alpha1          | Alpha2 |v1.0.0|
| Domestic Standing Order Consents         | Alpha1          | Alpha2 |v1.0.0|
| Domestic Standing Order                  | Alpha1          | Alpha2 |v1.0.0|
| International Payment Consents           | Not Implemented | Alpha2 |v1.0.0|
| International Payment                    | Not Implemented | Alpha2 |v1.0.0|
| International Scheduled Payment Consents | Not Implemented | Alpha2 |v1.0.0|
| International Scheduled Payment          | Not Implemented | Alpha2 |v1.0.0|
| International Standing Order Consents    | Not Implemented | Alpha2 |v1.0.0|
| International Standing Order             | Not Implemented | Alpha2 |v1.0.0|
| File Payment Consents                    | Not Implemented | Alpha2 |v1.0.0|
| File Payments                            | Not Implemented | Alpha2 |v1.0.0|

## Variable Recurring Payments

| Open Banking API               | Tag             | Tag            |  Tag   |
|--------------------------------|-----------------|----------------|--------|
| Domestic VRP Payments Consents | Not Implemented |Not Implemented |V.1.0.0 |
| Domestic VRP Payments          | Not Implemented |Not Implemented |V.1.0.0 |

## Funds Conformation API

| Open Banking API           | Tag             |
|----------------------------|-----------------|
| Funds Conformation Consent | Not Implemented |
| Funds Conformation         | Not Implemented |



## Event Notification API

| Open Banking API                | Tag             |
|---------------------------------|-----------------|
| Event Notification Subscription | Not Implemented |
| Callback URL API                | Not Implemented |
| Realtime Event Notifications    | Not Implemented |
| Aggregated Polling API          | Not Implemented |

# Security Profiles

| Profile | From            |
|---------|-----------------|
| FAPI    | v1.0.0          |
| CIBA    | Not Implemented |


