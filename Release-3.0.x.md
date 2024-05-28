# Component Versions

| Component                      | tag    | artifact | docker | helm chart | GitHub Release                                                                                                |
|--------------------------------|--------|----------|--------|------------|---------------------------------------------------------------------------------------------------------------|
| Parent                         | v3.0.0 | 3.0.0    |        |            | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-parent/releases/tag/v3.0.0)                    |
| Commons                        | v3.0.0 | 3.0.0    |        |            | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-common/releases/tag/v3.0.0)              |
| Core Gateway                   | v3.0.0 | 3.0.0    | 3.0.0  |            | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-core/releases/tag/v3.0.0)                      |
| OB Gateway                     | v3.0.0 | 3.0.0    | 3.0.0  |            | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/releases/tag/v3.0.0)                     |
| RCS                            | v3.0.0 | 3.0.0    | 3.0.0  | 3.0.0      | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rcs/releases/tag/v3.0.0)                 |
| RS                             | v3.0.0 | 3.0.0    | 3.0.0  | 3.0.0      | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs/releases/tag/v3.0.0)                  |
| RCS-UI                         | v3.0.0 | 3.0.0    | 3.0.0  | 3.0.0      | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-ui/releases/tag/v3.0.0)                  |
| Core Functional Test Framework | v3.0.0 |          | 3.0.0  |            | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-functional-test-framework/releases/tag/v3.0.0) |
| OB Functional Tests            | v3.0.0 |          | 3.0.0  |            | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-functional-tests/releases/tag/v3.0.0)    |

# Release Themes
## Create SAPI-G core gateway component
SAPI-G gateway provides functionality to secure APIs to the FAPI standard.

The original gateway ([secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk)) is a deployment for Open Banking UK APIs, in this change we extract the core SAPI-G functionality from the OB deployment to produce the core component which can be used to secure any API to the FAPI standard.

New SAPI-G core gateway: [secure-api-gateway-core](https://github.com/SecureApiGateway/secure-api-gateway-core), this repo provides the IG extensions module: secure-api-gateway-ig-extensions which adds FAPI support to IG, it also provides some example routes which can be used to do FAPI conformance testing. The routes include a sample protected API endpoint which demonstrates how FAPI protection can be added to a route. The OB gateway pulls in the extensions module and makes use of it in the OB routes.

### Core Gateway Component

First release of the new SAPI-G core gateway: secure-api-gateway-core

Epic: https://github.com/SecureApiGateway/SecureApiGateway/issues/1230

### Core Functional Test Framework

First release of the new SAPI-G core functional test framework: https://github.com/SecureApiGateway/secure-api-gateway-functional-test-framework

## Breaking Changes
### Gateway Component


## Minor enhancements and bug fixes
### Gateway Component
### Test Facility Bank Changes
### Remote Consent Service

