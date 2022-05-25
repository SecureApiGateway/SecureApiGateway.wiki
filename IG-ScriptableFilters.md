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

This filter ensures the client certificate includes the required AISP or PISP role for the current route, configured in the `routeArgRole` parameter.
* Filter source: [CertificateRoleCheck.groovy](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-demo/blob/master/config/7.0/obdemo-bank/ig/scripts/groovy/CertificateRoleCheck.groovy)
* Process type: **REQUEST**
* Filter processing:
    * Retrieves the client certificate from the attributes context - clientCertificate.roles object
    * If the configured role matches the ones from the client certificate roles, the processing is allowed to continue
    * If there are no roles found on the client certificate, a bad request error is thrown
    * If the configured role doesn't match the ones from the client certificate, a forbidden error is thrown

## CreateApiClient

[to do]

## EncodeInitiation

[to do]

## FilterRSUrls

This filter converts the RS endpoints to IG protected URLs. 
* Filter source: [ProcessRs.groovy](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-demo/blob/master/config/7.0/obdemo-bank/ig/scripts/groovy/ProcessRs.groovy)
* Process type: **REQUEST**
* Filter processing:
    * ??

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

This filter checks for an Open Banking compliant header and adds one if it's missing, and also ensures the response is compliant. 

* Filter source: [ObResponseCheck.groovy](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-demo/blob/master/config/7.0/obdemo-bank/ig/scripts/groovy/ObResponseCheck.groovy)
* Process type: **RESPONSE**
* Filter processing:
    * Ensures that the response has a FAPI interaction ID header. If the response doesn't already contain the `x-fapi-interaction-id` header, then the filter will generate a random one.
    * Verifies the response status. If the status is in the client or server error response families and the error is not compliant with the Open Banking Specifications, the response body will be modified accordingly.

## ParseCertificate

This filter retrieves the certificate from the header, processes it and saves it to the `clientCertificate` object.

* Filter source: [ParseCertificate.groovy](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-demo/blob/master/config/7.0/obdemo-bank/ig/scripts/groovy/ParseCertificate.groovy)
* Process type: **REQUEST**
* Filter processing:
    * Retrieves a certificate from the configured header on the parameter `routeArgCertificateHeader`. 
        * If the header is not found, an error response is returned.
        * If the header is found, the value is URL decoded and then initialised as an X.509 certificate. The resulting object is saved to the attributes context under the `clientCertificate` object.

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

This filter checks permissions and accounts in the authorization response from Identity Cloud or AM.
* Filter source: [TranslateAccountsResource.groovy](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-demo/blob/master/config/7.0/obdemo-bank/ig/scripts/groovy/TranslateAccountsResource.groovy)
* Process type: **REQUEST**
* Filter processing - As a prerequisite, a successful policy validation must happen before the policyDecision context can be populated:
    * Reads the list of granted accounts from the policyDecision context.
    * Reads the list of granted permissions from the policyDecision context:
        * If granted accounts or granted permissions are not found, an internal server error is thrown.
        * If granted accounts and permissions are found, the filter creates two lists:
            * grantedAccounts - all the accounts separated by a comma.
            * grantedPermissions - all the permissions separated by a comma.
    * The two resulting lists are added to the headers configured in the filter configuration. By default, the accounts are added to the `x-ob-account-ids` header and the permissions are added to the `x-ob-permissions` header.

## TranslatePaymentResource

[to do]

## WellKnownFilter

[to do]

