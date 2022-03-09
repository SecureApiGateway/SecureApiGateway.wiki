This section describes the customized filters implemented with the Secure Banking Access Toolkit

# ObResponseCheck
* Process type: **RESPONSE**
* Filter validations:
    * Ensures that the response will have a FAPI interaction id header. If the response doesn't already contain the x-fapi-interaction-id header, then the filter will generate a random one.
    * Verifies the response status. If the status is in the client or server error response families and the error is not compliant with the Open Banking Specifications, the response body will be modified accordingly.

# ParseCertificate
# CertificateRoleCheck
# TranslateAccountsResource
# Prepare consent audit trail