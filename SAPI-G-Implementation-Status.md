This page is kept up to date with information about the functionality offered by the Secure API Gateway (SAPI-G). v1.0.0 of SAPI-G has been released but development is ongoing. As more functionality and routes are implemented, this page will be updated to reflect that. 

> ****NOTE**:** The tags can be found on the repositories and indicate only the functionality provided by the code associated with that tag. For pre-release tags, the tags do not tally with the versions found in the Java Pom files because the team used SNAPSHOT project versions during development. For example, checking out and building the Alpha1 version of the secure-api-gateway-ob-uk-rs project will produce a 1.1.1-SNAPSHOT jar file. 

## Contents

- [How Status is Reported](SAPI-G-Implementation-Status#how-status-is-reported)  
- [Supported UK Open Banking Journeys](SAPI-G-Implementation-Status#journeys)  
- [What will be in the next version?](SAPI-G-Implementation-Status#what-will-be-in-the-next-version?)
- [Releases](#releases)

## How Status is reported 

The status is reported in terms of which 'Journeys' are supported. Each sprint the team will work on a new journey that will affect many of the repositories and components. For example, support for the _Create Domestic Payment_ journey affects the following repositories:
* **secure-api-gateway-ob-uk** - contains the IG route definitions that are the entry point for the TPP. This route performs the authentication and authorization around the request.   
* **secure-api-gateway-ob-uk-fidc-initializer** - each journey requires new managed object definitions to be defined in the ForgeRock platform, along with scripted support for the routes in the Access Management policy to check that the ApiClient has sufficient roles and scopes, and that consent has been granted.
* **secure-api-gateway-ob-uk-rs** - support must be added to the mock bank to process the request and produce a Domestic Payment journey.
* **secure-api-gateway-ob-uk-rcs** - support must be added for the Remote Consent Pages, which support the Create Domestic Payment Consent journey.

As can be seen, each journey will involve most of the repositories that make up SAPI-G. This means that when we implement a new Journey, we will add a new tag to all of the repositories that comprise SAPI-G.

## Journeys
* [Dynamic Client Registration](#Dynamic-Client-Registration)
* [Open Banking APIs](#Open-Banking-APIs)
* [Security Profiles](#Security-Profiles)

### Dynamic Client Registration

| Version | Tag                       | Tag                       | Tag                       | Tag                       | Tag                       |
|---------|---------------------------|---------------------------|---------------------------|---------------------------|---------------------------|
| 3.2     | Alpha1                    | Alpha2                    | 1.0.0                     | 2.0.0                     | 2.1.0                     |
| 3.3     | Not Implemented (No CIBA) | Not Implemented (No CIBA) | Not Implemented (No CIBA) | Not Implemented (No CIBA) | Not Implemented (No CIBA) |

### Open Banking APIs 

#### Accounts and Transactions APIs

| Open Banking API   | Tag    | Tag    | Tag    | Tag    | Tag    |
|--------------------|--------|--------|--------|--------|--------|
| Account Consents   | Alpha1 | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Accounts           | Alpha1 | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Balances           | Alpha1 | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Transactions       | Alpha1 | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Beneficiaries      | Alpha1 | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Direct Debits      | Alpha1 | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Standing Orders    | Alpha1 | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Products           | Alpha1 | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Offers             | Alpha1 | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Parties            | Alpha1 | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Scheduled Payments | Alpha1 | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Statements         | Alpha1 | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |

#### Payments Initiation APIs

| Open Banking API                         | Tag             | Tag    | Tag    | Tag    | Tag    |
|------------------------------------------|-----------------|--------|--------|--------|--------|
| Domestic Payment Consents                | Alpha1          | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Domestic Payments                        | Alpha1          | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Domestic Scheduled Payment Consents      | Alpha1          | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Domestic Scheduled Payment               | Alpha1          | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Domestic Standing Order Consents         | Alpha1          | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| Domestic Standing Order                  | Alpha1          | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| International Payment Consents           | Not Implemented | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| International Payment                    | Not Implemented | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| International Scheduled Payment Consents | Not Implemented | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| International Scheduled Payment          | Not Implemented | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| International Standing Order Consents    | Not Implemented | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| International Standing Order             | Not Implemented | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| File Payment Consents                    | Not Implemented | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |
| File Payments                            | Not Implemented | Alpha2 | v1.0.0 | v2.0.0 | v2.1.0 |

#### Variable Recurring Payments

| Open Banking API               | Tag    | Tag    | Tag    |
|--------------------------------|--------|--------|--------|
| Domestic VRP Payments Consents | v1.0.0 | v2.0.0 | v2.1.0 |
| Domestic VRP Payments          | v1.0.0 | v2.0.0 | v2.1.0 |

#### Funds Confirmation API

| Open Banking API           | Tag    | Tag    |
|----------------------------|--------|--------|
| Funds Confirmation Consent | v2.0.0 | v2.1.0 |
| Funds Confirmation         | v2.0.0 | v2.1.0 |

#### Event Notification API

| Open Banking API                | Tag             | Tag             |
|---------------------------------|-----------------|-----------------|
| Event Notification Subscription | Not Implemented | Not Implemented |
| Callback URL API                | Not Implemented | Not Implemented |
| Realtime Event Notifications    | Not Implemented | Not Implemented |
| Aggregated Polling API          | Not Implemented | v2.1.0          |

### Security Profiles

| Profile | Tag             | Tag             | Tag             |
|---------|-----------------|-----------------|-----------------|
| FAPI    | v1.0.0          | v2.0.0          | v2.1.0          |
| CIBA    | Not Implemented | Not Implemented | Not Implemented |


## What will be in the next version?
The team are currently working on the next version, which is due for release in Q1 2024.
The next version work is focus to clean up the architecture to make more clear and easy extend SAPI-G platform components.
Fix reported issues.
Address identified improvements.
It will allow monitoring and metrics in accordance with Open Banking Uk specs providing a log message framework.

> Release 2.1 released October 2023 [Release 2.1.x (Dreadzone)](ChangeLog-2-1-x.md)

## Releases
| Release       | Date         | Change log                                                 |
|---------------|--------------|------------------------------------------------------------|
| Release 1.0.x | May 2023     | [Release 1.0.x (Aerosmith)](ChangeLog-1-0-x)               |
| Release 2.0.x | August 2023  | [Release 2.0.x (Blur) - Breaking changes](ChangeLog-2-0-x) |
| Release 2.1.x | October 2023 | [Release 2.1.x (Dreadzone)](ChangeLog-2-1-x)               |