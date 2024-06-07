# Component Versions

| Component                      | tag    | artifact | docker | helm chart | GitHub Release                                                                                                |
|--------------------------------|--------|----------|--------|------------|---------------------------------------------------------------------------------------------------------------|
| Parent                         | v3.0.0 | 3.0.0    |        |            | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-parent/releases/tag/v3.0.0)                    |
| Commons                        | v3.0.0 | 3.0.0    |        |            | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-common/releases/tag/v3.0.0)              |
| Core Gateway                   | v3.0.0 | 3.0.0    | 3.0.0  |            | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-core/releases/tag/v3.0.0)                      |
| OB Gateway                     | v3.0.0 | 3.0.0    | 3.0.0  |            | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/releases/tag/v3.0.0)                     |
| RCS                            | v3.0.0 | 3.0.0    | 3.0.0  | 3.0.0      | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rcs/releases/tag/v3.0.0)                 |
| Test Facility Bank (RS)        | v3.0.1 | 3.0.1    | 3.0.1  | 3.0.1      | [3.0.1](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs/releases/tag/v3.0.1)                  |
| RCS-UI                         | v3.0.0 | 3.0.0    | 3.0.0  | 3.0.0      | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-ui/releases/tag/v3.0.0)                  |
| Core Functional Test Framework | v3.0.0 |          | 3.0.0  |            | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-functional-test-framework/releases/tag/v3.0.0) |
| OB Functional Tests            | v3.0.0 |          | 3.0.0  |            | [3.0.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-functional-tests/releases/tag/v3.0.0)    |

# Release Themes
## Create SAPI-G core gateway component
SAPI-G gateway provides functionality to secure APIs to the FAPI standard.

The original gateway ([secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk)) is a deployment for Open Banking UK APIs, in this change we extract the core SAPI-G functionality from the OB deployment to produce the core component which can be used to secure any API to the FAPI standard.

New SAPI-G core gateway: [secure-api-gateway-core](https://github.com/SecureApiGateway/secure-api-gateway-core), this repo provides the IG extensions module: `secure-api-gateway-ig-extensions` which adds FAPI support to IG, it also provides some example routes which can be used to do FAPI conformance testing. The routes include a sample protected API endpoint which demonstrates how FAPI protection can be added to a route. The OB gateway pulls in the extensions module and makes use of it in the OB routes.

### Core Gateway Component

First release of the new SAPI-G core gateway: `secure-api-gateway-core`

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
- **RegistrationRequestEntityValidatorFilter** -> RegistrationRequestBuilderFilter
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

Notes on the config: `clientIdRequestParameterLocator` parameter should always be configured as `QueryParamClientIdRequestParameterLocator` when SAPI-G is using AM as the authorisation server.

## Minor enhancements and bug fixes
### Gateway Component
#### Migrate FapiTransactionIdFilter groovy script to Java

FapiTransactionIdFilter.groovy implements core FAPI functionality, mapping the `x-fapi-interactiond-id` on to the TransactionIdContext so that the same id is passed upstream FR products allowing tracing of requests.

This has been re-written in Java and moved into the secure-api-gateway-ig-extensions module so that it can be reused by any deployment wanting FAPI functionality.

The filter has been renamed to: `FapiInteractionIdTracingFilter`

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1279

#### Validate RegistrationRequest object in FapiAdvancedDCRValidationFilter

Refactored FapiAdvancedDCRValidationFilter to apply validation logic to the RegistrationRequest data model object found in the attributes context.

This requires the `RegistrationRequestBuilderFilter` is installed prior to `FapiAdvancedDCRValidationFilter` in the chain so that the object is added to the context. The core and ob DCR routes are both already set up in this way.

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1400

#### IG 2024.3.0 upgrade

Upgrading to use the latest version of IG: 2024.3.0

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1159

#### Validating client MTLS certificate when calling PAR endpoint

The PAR (Pushed Authorisation Request) endpoint route now validates the client's MTLS transport certificate against the Trusted Directory. This validation is only applied if the client is configured to use tls_client_auth as the authentication method.

New filter: `ParEndpointTransportCertValidationFilter` has been added to the /par route for this purpose.

https://github.com/SecureApiGateway/SecureApiGateway/issues/1305

#### Automate fetching 3rd party libraries to include in the docker image

Created a new module: `secure-api-gateway-ob-uk-docker`

This module is responsible for building the docker image, its pom.xml captures the dependencies which need to be included in the docker image, these include dependencies required by the Groovy scripts and the `secure-api-gateway-ig-extensions` jar.

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1227

#### Use ResourceOwnerOAuth2ClientFilter to get IDM access_token

Replaced custom code to get an IDM access_token for use by IG with the built-in `ResourceOwnerOAuth2ClientFilter`.

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1289

#### Use parent pom in gateway component

Update `secure-api-gateway-ob-uk` pom.xml to use [secure-api-gateway-parent](https://github.com/SecureApiGateway/secure-api-gateway-parent) as its parent

The parent pom.xml contains common maven configuration that we want to reuse across our projects.

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1255

#### Tolerate clock skew when validating jwt iat claim

New config: `jwtValidation.clockSkewAllowanceDuration` (type [duration](https://backstage.forgerock.com/docs/ig/2024.3/reference/preface.html#definition-duration)) can be used to control the allowed clock skew, currently set as 5s

Configuring IdTokenValidationFilter's skewAllowance (used in RCS routes) to allow for a clock skew.

Updated ProcessDetachedSig.groovy to validate `http://openbanking.org.uk/iat` claim using the clock skew allowance supplied from config.

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1358

### Test Facility Bank Changes
#### Use Spring UriComponentBuilder when creating URIs with parameters

Replacing custom code for creating URIs from templates with the built-in Spring UriComponentBuilder

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1265
### Remote Consent Service
#### Use Spring UriComponentBuilder when creating URIs with parameters

Replacing custom code for creating URIs from templates with the built-in Spring UriComponentBuilder

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1265

### Platform Config Changes
#### Configure AM Authorize JWT response (JARM) signing alg as PS256

AM UI option: Authorization Response JWT Signing Algorithm

As per the FAPI spec this must be restricted to PS256, previously the default of RS256 was being used.

Note: this requirement is in the FAPI Advanced spec (rather than the JARM spec): https://openid.net/specs/openid-financial-api-part-2-1_0.html#algorithm-considerations

https://github.com/SecureApiGateway/SecureApiGateway/issues/1275

#### Configure AM truststore to enable AM to connect to OB directory jwks_uri

This change allows AM to talk directly to the Open Banking directory by adding the tls certs for the directory to the AM truststore.

This enables AM to access jwks_uris hosted by the directory which are used to validate SSAs are signed by the directory and to validate JWTs signed by the client.

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1345

# Patch Releases
This section contains details for patch releases made containing minor enhancements and bug fixes for v3.0.0 components.
## Test Facility Bank (RS) v3.0.1
### Bug Fix: Permissions priority incorrect for accounts access consents 

Prior to this release, if the user provided the following permissions for the account management consent:
`ReadAccountsBasic` and `ReadAccountsDetail` then the response to an account request was incorrect.

The Open Banking Specification states:

> The resource differs depending on the permissions (ReadAccountsBasic and ReadAccountsDetail) used to access the resource. In the event that the resource is accessed with both ReadAccountsBasic and ReadAccountsDetail, the most detailed level (ReadAccountsDetail) must be used.
> 
> These objects must not be returned without the ReadAccountsDetail permission:
> OBReadAccount6/Data/Account/Account
> OBReadAccount6/Data/Account/Servicer
> If the ReadAccountsDetail is granted by the PSU:
> OBReadAccount6/Data/Account/Account must be returned (1..n)
> OBReadAccount6/Data/Account/Servicer may be returned if applicable to the account and ASPSP (0..1)
> If the ReadPAN permission is granted by the PSU, the ASPSP may choose to populate the OBReadAccount6/Data/Account/Account/Identification with the unmasked PAN (if the PAN is being populated in the response).

Now, if both permissions are requested, then ReadAccountsDetail takes precedence.

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1431

### Bug Fix: Data Management API unable to update user data

Data Management API is an internal admin API used by the ASPSP to manage their test facility user data. The data includes
user accounts, transactions, direct debits etc.

A bug in the API was causing data updates to fail due to ids not matching up as expected.

With this fix in place, the following workflow can be used to update a user's data:
1. Export the user's data by calling GET /admin/data/user?userId=$userId
2. Edit the exported JSON
3. Import the data by calling PUT /admin/data/user , providing the data as a json body

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1430