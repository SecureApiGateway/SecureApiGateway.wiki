## Release 2.0.x
- Blur
### Components

**Last versions**

| component        | Helm chart version | Full changelog                                                                                                          |
|------------------|--------------------|-------------------------------------------------------------------------------------------------------------------------|
| Common           | `2.0.0`            | [compare v1.0.5 vs v2.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-common/compare/v1.0.5...v2.0.0) |
| IG               | `2.0.0`            | [compare v1.0.3 vs v2.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/compare/v1.0.3...v2.0.0)        |
| RS               | `2.0.1`            | [compare v2.0.0 vs v2.0.1](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs/compare/v2.0.0...v2.0.1)     |
| RCS              | `2.0.1`            | [compare v2.0.0 vs v2.0.1](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rcs/compare/v2.0.0...v2.0.1)    |
| RCS-UI           | `2.0.0`            | [compare v1.0.4 vs v2.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-ui/compare/v1.0.4...v2.0.0)     |
| Functional Tests | `2.0.0`            | N/A                                                                                                                     |

| Component          | tag    | artifact | docker | helm chart | Change log                                                                                       |
|--------------------|--------|----------|--------|------------|--------------------------------------------------------------------------------------------------|
| Parent             | v2.0.0 | 2.0.0    |        |            | [2.0.0](https://github.com/SecureApiGateway/secure-api-gateway-parent/releases/tag/v2.0.0)       |
| Commons            | v2.0.0 | 2.0.0    |        |            | [2.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-common/releases/tag/v2.0.0) |
| IG                 | v2.0.0 | 2.0.0    | 2.0.0  |            | [2.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/releases/tag/v2.0.0)        |
| RCS                | v2.0.1 | 2.0.1    | 2.0.1  | 2.0.1      | [2.0.1](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rcs/releases/tag/v2.0.1)    |
| RS                 | v2.0.1 | 2.0.1    | 2.0.1  | 2.0.1      | [2.0.1](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rcs/releases/tag/v2.0.1)    |
| RCS-UI             | v2.0.0 | 2.0.0    | 2.0.0  | 2.0.0      | [2.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-ui/releases/tag/v2.0.0)     |
| Functional Tests   | v2.0.0 |          | 2.0.0  |            |                                                                                                  |

### Change log
<details>
<summary>Release 2.0.0</summary>

---
#### Breaking Changes

---

In the previous versions the business logic regarding consent flows are delegated to IG
as it is the component used to store the intents in IDM
but from the customer point of view could be tricky to understand which are the processes of filter routes,
from the current version the SAPIG will achieve the below specs

- The customer no need deep knowledge about IG
- Delegate to IG only these processes related with identity management, authorisation and authentication.
- Make Test Facility Bank (RS) more consistent for customers, they could want to build his own `Test Facility Bank (RS)`
- Make easier for customers change the intent store component
- Make easier for customers customize the validations with their own validations
- Make easier extend the platform consent flow and access resources features

---
#### New Features

---

| IG |
|----|

- Upgrade `IG` version to 7.2.0
- Upgrade routes to work with `Test Facility Bank (RS)` through a reverse proxy
- Clean up and removed OB Consent Biz logic filters and deprecated Filters
- Simplify routes and delegate to `IG` only these processes related with identity management, authorisation and authentication.
- Added new filter to validate the `intent_id` claim from `access_token` against the `consent id` from the request
- Added new routes to support [`Confirmation of funds` API](https://openbankinguk.github.io/read-write-api-site3/v3.1.11/profiles/confirmation-of-funds-api-profile.html)

| Remote Consent Service (RCS) |
|------------------------------|

- Now is responsible to managing the consent objects in a MongoDB as dedicated consent store
- Expose a `Consent Store Client API` to be used by other components to do operations on consents
    - Provides an Internal API to support the persistence operations for consents stored in mongoDB

| Remote Consent Service User Interface (RCS-UI) |
|------------------------------------------------|

- Support for `Confirmation of funds consent` PSU authorisation journey.

| Test Facility Bank (RS) |
|-------------------------|

- Implements all consents and access resources OB APIs
- Extendable validation framework [secure-api-gateway-ob-uk-rs-validation](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs/tree/master/secure-api-gateway-ob-uk-rs-validation)
- Added a register File payment service to manage file types payment processors, supported as default the OB file types defined, now the customer can register new custom file types to support different formats plugging custom file payment processors to process custom file types.

| Confirmation of Funds API |
|---------------------------|

- Confirmation of Funds API profile implementation [confirmation-of-funds-api-profile v3.1.10](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/profiles/confirmation-of-funds-api-profile.html)


</details>
<details>
<summary>Release 2.0.1</summary>

- Upgrade helm charts of `Consent Resource Service (RCS)` and `Test Facility Bank (RS)` to be aligned with pom version.

</details>