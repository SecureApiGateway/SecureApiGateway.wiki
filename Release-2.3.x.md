# Component Versions

| Component          | tag    | artifact | docker | helm chart | GitHub Release                                                                                   |
|--------------------|--------|----------|--------|------------|--------------------------------------------------------------------------------------------------|
| Parent             | v2.3.0 | 2.3.0    |        |            | [2.3.0](https://github.com/SecureApiGateway/secure-api-gateway-parent/releases/tag/v2.3.0)       |
| Commons            | v2.3.0 | 2.3.0    |        |            | [2.3.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-common/releases/tag/v2.3.0) |
| IG                 | v2.3.1.1 | 2.3.1.1    | 2.3.1.1  |            | [2.3.1.1](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/releases/tag/v2.3.1.1)        |
| RCS                | v2.3.0 | 2.3.0    | 2.3.0  | 2.3.0      | [2.3.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rcs/releases/tag/v2.3.0)    |
| RS                 | v2.3.2 | 2.3.2    | 2.3.2  | 2.3.2      | [2.3.2](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs/releases/tag/v2.3.2)     |
| RCS-UI             | v2.3.0 | 2.3.0    | 2.3.0  | 2.3.0      | [2.3.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-ui/releases/tag/v2.3.0)     |
| Functional Tests   | v2.3.0 |          | 2.3.0  |            |                                                                                                  |

# Release Themes
## Technology Updates
### Java 17
Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1139

All Java components now build & run using Java 17.

### Java Dependency Updates
Dependencies have been updated across the Java components to bring them to up the latest versions, this resolves some security issues and brings our stack up to date which will make future upgrades easier.

Highlights:

* Spring Boot 3.2.1 - see below section for further details
* Bouncy Castle 1.77 (fixes security issue)
* Guava 33.0.0 (fixes security issue)
* nimbus-jose-jwt 9.37.3


### Spring Boot 3.2.1

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/992

Major version upgrade of Spring Boot used by Test Facility Bank and RCS server components.

This change is transparent to users who run the Test Facility Bank and RCS out of the box, it may require changes to code for users who have extended these components to add their own functionality.

See Spring Boot migration guide: https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide

Key changes:

* javax migrated to jakarta (change in dependency in parent pom and imports to use jakarta packages)
* Embedded Mongo version upgraded several major versions
* Upgrading to Java 17, this version is the minimum supported by Spring Boot 3
* Updating openapi-generator-maven-plugin (further details below)


### OB data model classes re-generated using lastest openapi-generator-maven-plugin version
Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1243

openapi-generator-maven-plugin needed to be upgraded in order for it to output Spring Boot 3 compatible code.

The OB data model classes (found [here](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-common/tree/master/secure-api-gateway-ob-uk-common-obie-datamodel)) were re-generated using this new version which has result in some breaking compilation changes. JSON serialization is not affected by these changes, therefore the released Postman collection and functional tests continue to work against the updated components.

The changes relate to how the generator names classes and methods.

Whilst re-generating, we took the opportunity to make use of code generator configuration to reduce manual changes that need to be applied to the generated code, as part of this work some types were moved in/out of the common package.

### Infrastructure Updates
Issues: 
* https://github.com/SecureApiGateway/SecureApiGateway/issues/1197
* https://github.com/SecureApiGateway/SecureApiGateway/issues/1196
* https://github.com/SecureApiGateway/SecureApiGateway/issues/1193

The following versions of the 3rd party software have been tested and are supported by this release:

* Kubernetes - 1.27.5-gke.200 & 1.28.3-gke.1203001
* Nginx - 4.9.0
* External Secrets Manager - 0.9.9
* Certificate Manager - 1.13.2
* MongoDB - 14.4.1

Note: Newer versions may be compatible

## FAPI Functionality
### Support for PAR
Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/964

SAPIG now supports: OAuth 2.0 Pushed Authorization Requests (PAR), as per standard: https://datatracker.ietf.org/doc/html/rfc9126

When using PAR for confidential clients, then PKCE (Proof Key for Code Exchange) must be used also. No changes in SAPIG were required to achieve this, AM will reject /par requests which do not supply the PKCE params.

PAR is an optional requirement of FAPI 1.0 Advanced security profile, the benefits of using PAR are as follows:
TIMESTAMP_TRUNC(timestamp, DAY) = TIMESTAMP("2024-02-08") LIMIT 1000
* PAR improves the security of OAuth 2.0 code flow
  * As we only support confidential clients, then PKCE must always be used
    * PKCE improves security of code flow by preventing the authorization code returned by the AS from being used without the Proof Key, which should only be known by the client
  * The end user (PSU) does not see the authorize parameters (such as the request JWT) in their browser address bar, which is the case with the default /authorize flow. The issue with this is that the end user can see potentially confidential data and attempt to modify it
* Calls to the /authorize endpoint now have much short URIs
  * The /authorize GET request containing a URI which is too long is no longer an issue, this was especially likely when using a request JWT object included in the URI (which is always the case for FAPI)


Key Changes:

* New gateway route which reverse proxies the /par AM endpoint
  * New filter: [FapiParRequestValidationFilter](https://github.com/SecureAPIGateway/SecureApiGateway/wiki/IG-Extensions-Java-Module#fapiparrequestvalidationfilter)
    * Applies validation logic to /par requests to ensure that they are FAPI compliant
* [FapiAuthorizeRequestValidationFilter](https://github.com/SecureAPIGateway/SecureApiGateway/wiki/IG-Extensions-Java-Module#fapiauthorizerequestvalidationfilter) refactored to allow /authorize requests for PAR to pass validation rules
* Postman collection updated to include authorization flows for the OB Accounts API using PAR.


### Support for JARM
Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/972

SAPIG now supports: JWT Secured Authorization Response Mode for OAuth 2.0 (JARM), as per standard:  https://bitbucket.org/openid/fapi/src/master/oauth-v2-jarm.md

When using JARM, responses from the /authorization endpoint will be sent as signed (and optionally encrypted) JWTs. This mechanism enhances the security of the authorization response. A signed response provides message integrity, sender authentication, audience restriction, and protection from mix-up attacks. Encrypting the response provides confidentiality of the response parameter values.

Note: this may be used in conjunction with PAR or on its own.

Key Changes:

* Support for jwt response_mode in /authorize and /par request validation
  * When response_type is code then JARM must be used
* Support for re-signing the jwt response to use the OB signing key (OBSeal)
  * This is a workaround for an AM bug that was initially put in place to fix the id_token signing to use the OB signing key (and correct key id).
  * [AuthorizeResponseJwtReSignFilter](https://github.com/SecureAPIGateway/SecureApiGateway/wiki/IG-Extensions-Java-Module#authorizeresponsejwtresignfilter) updated to implement this functionality
* Postman collection updated to include authorization flows for the OB Accounts API using JARM.


## Minor enhancements and bug fixes
### Gateway Component
#### Converting FapiCompliantAuthorizeRequestFilter.groovy to Java
Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1118

Adding new filter: FapiAuthorizeRequestValidationFilter, and supporting class OAuthErrorResponseFactory, both ported from groovy.

Updating /authorize route to use the new filter.

Removing groovy filter and supporting groovy classes which are no longer used.

#### Use correct base files in kustomize
Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1256

The base docker image we use is pointing at version 7.3+

However the base files used for the templates was still pointing at 7.2, these have now been updated to match the correct version

### Test Facility Bank Changes
#### Increase Tomcat max header size to 16k
Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1237

Intermittent failures were observed when running Postman and the OIDF conformance suite due to headers exceeding the previous max size of 8k.

AM running in CDK and FIDC are configured to support 16k headers, this change brings this component inline with the AM settings.

### Remote Consent Service
#### Increase Tomcat max header size to 16k
Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1237

Intermittent failures were observed when running Postman and the OIDF conformance suite due to headers exceeding the previous max size of 8k.

AM running in CDK and FIDC are configured to support 16k headers, this change brings this component inline with the AM settings.

# Patch Releases
This section contains details for patch releases made containing minor enhancements and bug fixes for v2.3.0 components.
## RS v2.3.2
### Bug Fix: UserClientService query by username URI invalid

This bug was causing issues when attempting to import user data using: DataApiController, this process was failing as it could not find the user identity due to the URI being invalid.

Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1296
## RS v2.3.1
### Bug Fix: RS failing to decode Joda DateTime used in Request Headers and Parameters
Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1271

Spring Web MVC has dropped support for Joda Time, convert Joda types used to bind HTTP request headers and query parameters to java.time types.

Note: Joda Time types are still supported in JSON sent in request / response body, as Jackson is being configured to handle these types

## IG v2.3.1
### Add x-fapi-interaction-id to metric logs
Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1273

New field RouteMetricsEvent.fapiInteractionId has been added, which is set to the value of the x-fapi-interaction-id header.

This allows requests to be traced through the system based on metrics event data. This can be useful for investigating errors or high request latencies.

# Hotfix Releases
## IG v2.3.1.1
Hotfix for v2.3.1

### Tolerate clock skew when validating jwt iat claim
Issue: https://github.com/SecureApiGateway/SecureApiGateway/issues/1358

New config added to IG deployment: jwtValidation.clockSkewAllowanceDuration (type [duration](https://backstage.forgerock.com/docs/ig/2024.3/reference/preface.html#definition-duration))

This can be used to control the amount of clock skew allowed in `iat` in JWTs processed by the system. This affects the OB validation of detached signatures for payments and the validation of consent_request JWTs used as part of the RCS (remote consent) flow.

The value has been configured as `5s` (5 seconds) by default. This means that the system will tolerate clients sending `iat` values up to 5 seconds in the future (compared to the servers clock).
