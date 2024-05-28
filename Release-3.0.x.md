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
#### Manage Trusted Directory configuration in IG config

TrustedDirectoriesService has been removed and replaced with StaticTrustedDirectoryService, this new implementation loads TrustedDirectory configuration from IG config. StaticTrustedDirectoryService implements the TrustedDirectoryService and can be used as a drop in replacement for the previous impl.

The following config reproduces a StaticTrustedDirectoryService that supports the same trusted directories as the previous impl:

https://github.com/SecureApiGateway/secure-api-gateway-core/blob/ace64f876667f03ff8fd478d0baf395280e13801/config/7.3.0/fapi1part2adv/ig/config/dev/config/config.json#L324-L363

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1413

#### Renaming filters and extension module classes

Filters and classes in the extension module have been renamed to either make them consistent with naming conventions used elsewhere in the module or to better capture the purpose of the class.

The following classes have been renamed, classes can be created in the IG heap and therefore may require config / route definition json to be updated:

- **FAPIAdvancedDCRValidationFilter** -> FapiAdvancedDCRValidationFilter
- **RegistrationRequestEntityValidatorFilter** -> RegistrationRequestBuilderFilter
- **FAPIUtils** -> FapiUtils

Issues:
- https://github.com/SecureApiGateway/SecureApiGateway/issues/1116
- https://github.com/SecureApiGateway/SecureApiGateway/issues/1117

#### Renaming filter chain used to do client mTLS validation

**FetchApiClientResourcesChain** renamed to: ValidateApiClientMtlsCertChain

This filter is commonly referenced in routes that require the client to provide an mTLS certificate. The chain has been renamed to make its purpose clearer.

There are no changes in behaviour, simply update references to use the new name.

#### Migrate CreateApiClient.groovy to Java

CreateApiClient.groovy has been removed, and replaced by ManageApiClientFilter Java implementation.

The following PR demonstrates the config and route definitions changes required to use the new filter (and supporting services): https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/pull/509

Notes on the config: the clientIdRequestParameterLocator parameter should always be configured as QueryParamClientIdRequestParameterLocator when SAPI-G is using AM as the authorisation server.

## Minor enhancements and bug fixes
### Gateway Component
### Test Facility Bank Changes
### Remote Consent Service

