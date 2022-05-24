The prebuilt ScriptableFilters for IG are located in the [securebanking-openbanking-demo](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-demo) repository. You can access them by navigating to config > 7.0 > obdemo-bank > ig > scripts > groovy.

These ScriptableFilters are used in the prebuilt [routes](IG-Routes) alongside OOTB filters.

The prebuilt ScriptableFilters fall into the following categories:

[to do]

## AddCnf

[to do]

## AddDetachedSig

[to do]

## AddGatewayAuthorization

[to do]

## AuditConsent

[to do]

## CertificateRoleCheck
Ensures that the client certificate includes the required AISP or PISP role for the current route, configured in the "routeArgRole" parameter
* Filter source: securebanking-openbanking-demo/config/7.0/obdemo-bank/ig/scripts/groovy/CertificateroleCheck.groovy
* Process type: **REQUEST**
* Filter processing:
    * Retrieves the client certificate from the attributes context - clientCertificate.roles object
    * If the configured role matches the ones from the client certificate roles, the the processing is allowed to continue
    * If there are no roles found on the client certificate, a bad request error is thrown
    * If the configured role doesn't match the ones from the client certificate, a forbidden error is thrown

## CreateApiClient

[to do]

## EncodeInitiation

[to do]

## FilterRSUrls

[to do]

## GetResourceOwnerIdFromConsent

[to do]

## JwkmsBuildSSA

[to do]

## JwkmsProcessRequest

[to do]

## JWKSProxyProcessRequest

[to do]

## ObResponseCheck
* Filter source: securebanking-openbanking-demo/config/7.0/obdemo-bank/ig/scripts/groovy/ObResponseCheck.groovy
* Process type: **RESPONSE**
* Filter processing:
    * Ensures that the response will have a FAPI interaction id header. If the response doesn't already contain the x-fapi-interaction-id header, then the filter will generate a random one.
    * Verifies the response status. If the status is in the client or server error response families and the error is not compliant with the Open Banking Specifications, the response body will be modified accordingly.

## ParseCertificate
* Filter source: securebanking-openbanking-demo/config/7.0/obdemo-bank/ig/scripts/groovy/ParseCertificate.groovy
* Process type: **REQUEST**
* Filter processing:
    * Retrieves a certificate from the configured header on the parameter "routeArgCertificateHeader". If the header is not found an error response is returned.
    * If a header was found, the value is URL decoded and then initialised as X.509 certificate. The resulting object is saved on the attributes context under the "clientCertificate" object.

## ProcessAccountConsent

[to do]

## ProcessDetachedSig

[to do]

## ProcessPaymentConsent

[to do]

## ProcessRegistration

[to do]

## SSAVerifier

[to do]

## TranslateAccountsResource
Checks permissions and accounts in authorization response from AM.
* Filter source: securebanking-openbanking-demo/config/7.0/obdemo-bank/ig/scripts/groovy/TranslateAccountsResource.groovy
* Process type: **REQUEST**
* Filter processing - As a prerequisite a successful policy validation must pass in order to have the policyDecision context populated:
    * Reads the list of granted accounts from the policyDecision context.
    * Reads the list of granted permissions from the policyDecision context.
    * If granted accounts or granted permissions are not found, an internal server error is thrown
    * If granted accounts and permissions are found, the filter creates two lists:
        * grantedAccounts - all the accounts separated by comma
        * grantedPermissions - all the permissions separated by comma
    * The two resulting lists are added as headers on the configured header names in the filter config. By default the accounts are added on the header x-ob-account-ids and the permissions on the header x-ob-permissions

## TranslatePaymentResource

[to do]

## WellKnownFilter

[to do]

