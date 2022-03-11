This section describes the customized filters implemented with the Secure Banking Access Toolkit

# ObResponseCheck
* Filter source: securebanking-openbanking-demo/config/7.0/obdemo-bank/ig/scripts/groovy/ObResponseCheck.groovy
* Process type: **RESPONSE**
* Filter processing:
    * Ensures that the response will have a FAPI interaction id header. If the response doesn't already contain the x-fapi-interaction-id header, then the filter will generate a random one.
    * Verifies the response status. If the status is in the client or server error response families and the error is not compliant with the Open Banking Specifications, the response body will be modified accordingly.

# ParseCertificate
* Filter source: securebanking-openbanking-demo/config/7.0/obdemo-bank/ig/scripts/groovy/ParseCertificate.groovy
* Process type: **REQUEST**
* Filter processing:
    * Retrieves a certificate from the configured header on the parameter "routeArgCertificateHeader". If the header is not found an error response is returned.
    * If a header was found, the value is URL decoded and then initialised as X.509 certificate. The resulting object is saved on the attributes context unde the "clientCertificate" object.

# CertificateRoleCheck
Ensures that the client certificate includes the required AISP or PISP role for the current route, configured in the "routeArgRole" parameter
* Filter source: securebanking-openbanking-demo/config/7.0/obdemo-bank/ig/scripts/groovy/CertificateroleCheck.groovy
* Process type: **REQUEST**
* Filter processing:
    * Retrieves the client certificate from the attributes context - clientCertificate.roles object
    * If the configured role matches the ones from the client certificate roles, the the processing is allowed to continue
    * If there are no roles found on the client certificate, a bad request error is thrown
    * If the configured role doesn't match the ones from the client certificate, a forbidden error is thrown

# TranslateAccountsResource
# Prepare consent audit trail