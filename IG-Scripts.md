The prebuilt ScriptableFilters and ScriptableHandlers for IG are located in the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk) repository. You can access them by navigating to config > 7.1.0 > securebanking > ig > scripts > groovy.

These [ScriptableFilters](#ScriptableFilters) and [ScriptableHandlers](#ScriptableHandlers) are used in the prebuilt [routes](IG-Routes) alongside OOTB filters and handlers. 

Additionally, there are [other scripts](#Other-Scripts) that are not used in routes; these are detailed below.

## ScriptableFilters

### AddDetachedSig

This filter adds a detached signature to the HTTP response.
* Filter source: [AddDetachedSig.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/AddDetachedSig.groovy)
* Process type: **RESPONSE**
* Filter processing:
    * The detached signature is a signed JWT with the response entity as the payload. The JWT is added as a response header with the payload removed.
    * If there is an error creating the signed JWT or the detached signature has the wrong number of dots, an `Internal Server Error` is returned.

### AddGatewayAuthorization

This filter adds the gateway access token to the downstream request.
* Filter source: [AddGatewayAuthorization.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/AddGatewayAuthorization.groovy)
* Process type: **REQUEST**
* Filter processing:
    * Copies the IG bearer token to the token request so that it is accessible from the Identity Cloud or AM token modification script.
    * If token request authorization isn't available for whatever reason, an `Internal Server Error` is returned. 

### ApiClientRoleCheck
This filter ensures the client certificate includes the required AISP or PISP role for the current route; the role type is configured in the **routeArgRole** parameter. 
* Filter source: [ApiClientRoleCheck.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ApiClientRoleCheck.groovy)
* Process type: **REQUEST**
* Filter processing:
    * Checks the transport certificate for the roles appropriate to the request.
    * Retrieves the client certificate from the attributes context - **clientCertificate.roles** object:
        * If the configured role matches the ones from the client certificate roles, the processing is allowed to continue.
        * If there are no roles found on the client certificate, a `Bad Request` response is returned.
        * If the configured role doesn't match the ones from the client certificate, a `Forbidden` response is returned.

### ASWellKnownFilter

This filter updates the AS well-known configuration returned by Identity Cloud or AM.
* Filter source: [ASWellKnownFilter.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ASWellKnownFilter.groovy)
* Process type: **RESPONSE**
* Filter processing:
    * Modifies the well-known response to restrict the supported auth methods to the ones defined in the **tokenEndpointAuthMethodsSupported**  filter arg.
    * Modifies the well-known response to replace the IG hostname with the MTLS hostname for the endpoints defined in the **mtlsEndpoints** arg.


### AuditConsent 

This filter prepares the consent audit trail in JSON format.
* Filter source: [AuditConsent.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/AuditConsent.groovy)
* Process type: **REQUEST**

### CalculateResponseElementsInRS

The script sends an asynchronous request to the RS backend (CalculateElements controller) in order to enrich the consent with charges and/or exchange rate information, depending on the API, before the request is allowed to proceed to Identity Cloud or IDM.

* Filter source: [CalculateResponseElementsInRS.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/CalculateResponseElementsInRS.groovy)
* Process type: **REQUEST**
* Filter processing:
    * For each consent API, the filter identifies the resource and accesses the right RS API in order to calculate the elements needed in the consent - charges and/or exchange rate information.

### CheckFrequencyValue

This filter validates if the current request entity contains a valid value for the **Frequency** field. The **Frequency** field should be found under this hierarchy in the request JSON payload: `Data.Initiation.Frequency`
* Filter source: [CheckFrequencyValue.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/CheckFrequencyValue.groovy)
* Process type: **REQUEST**
* Filter processing:
    * The filter only applies if the request method is POST.
    * If the frequency value is validated, continue the filter chain.
    * If the frequency value is not found or the value found doesn't match the defined pattern, the filter returns a `403 Bad Request` and interrupts the filter chain.

### ConsumeThePaymentIntent

This filter changes the payment intent status to Consumed.
* Filter source: [ConsumeThePaymentIntent.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ConsumeThePaymentIntent.groovy)
* Process type: **RESPONSE**
* Filter processing:
    * If the response status is `201 Created`, the intent status is changed to Consumed.
    * If the consent type from the inbound request cannot be parsed, a `Bad Request` response is returned.

### CreateApiClient

This filter registers the TPP organisation and OAuth 2.0 client in Identity Cloud or IDM.
* Filter source: [CreateApiClient.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/CreateApiClient.groovy)
* Process type: **REQUEST**
* Filter processing:
    * Reads the OIDC dynamic registration response and creates the **apiClientOrg** managed object in Identity Cloud or IDM.
        * If there isn't any registration data in the response, a `Bad Request` response is returned.

### EncodeInitiation

This filter base64 encodes the payment request for safe transmission to the policy engine.
* Filter source: [EncodeInitiation.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/EncodeInitiation.groovy)
* Process type: **REQUEST**

### FilterRSUrls

This filter converts the RS endpoints to IG protected URLs. 
* Filter source: [ProcessRs.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ProcessRs.groovy)
* Process type: **REQUEST**

### GetResourceOwnerIdFromConsent payments

This filter fetches the Open Banking consent from Identity Cloud or IDM to get the resource owner ID.
* Filter source: [GetResourceOwnerIdFromConsent.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/GetResourceOwnerIdFromConsent.groovy)
* Process type: **REQUEST**
* Filter processing:
    * If the consent status is invalid, it can't be parsed from the inbound request or doesn't have an associated apiClient, a `Bad Request` response is returned.

### Grant Type Verifier

The filter verifies that the current access token's grant type is allowed in the **allowedGrantType** field.

* Filter source: [GrantTypeVerifier.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/GrantTypeVerifier.groovy)
* Process type: **REQUEST**
* Filter processing:
    * If the grant type value is validated, continue the filter chain.
    * If the grant type does not correspond to the configured one, a `401 Unauthorized` error is returned and the filter chain is interrupted.

### JwkmsBuildSSA

This filter creates the SSA payload.
* Filter source: [JwkmsBuildSSA.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/JwkmsBuildSSA.groovy)
* Process type: **REQUEST**
* Filter processing:
    * Checks that the client certificate contains all the required details.
        * If the certificate itself is missing, or does not contain a CN or org identifier, a `Bad Request` response is returned.
        * If the org identifier is the wrong length, a `Forbidden` response is returned.
    * Builds the SSA payload.

### JWKSProxyProcessRequest

This filter checks the jwks_uri against a list of authorised JWKS hosts.
* Filter source: [JWKSProxyProcessRequest.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/JWKSProxyProcessRequest.groovy)
* Process type: **REQUEST**
* Filter processing:
    * If the proxy URL is badly formatted, a `Bad Request` response is returned.
    * If the authorised JWKS hosts list is missing or cannot be parsed, an `Internal Server Error` is returned.
    * If one of the authorised hosts is not permitted, a `Forbidden` response is returned.

### ObResponseCheck
This filter checks for an Open Banking compliant header and adds one if it's missing, and also ensures the response is compliant. 

* Filter source: [ObResponseCheck.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ObResponseCheck.groovy)
* Process type: **RESPONSE**
* Filter processing:
    * Ensures that the response has a FAPI interaction ID header. If the response doesn't already contain the `x-fapi-interaction-id` header, then the filter will generate a random one.
    * Verifies the response status. If the status is in the client or server error response families and the error is not compliant with the Open Banking Specifications, the response body is modified accordingly.

### ParseCertificate

This filter retrieves the certificate from the header, processes it and saves it to the **clientCertificate** object.
* Filter source: [ParseCertificate.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ParseCertificate.groovy)
* Process type: **REQUEST**
* Filter processing:
    * Retrieves a certificate from the configured header on the parameter **routeArgCertificateHeader**. 
        * If the header is not found, an error response is returned.
        * If the header is found, the value is URL decoded and then initialised as an X.509 certificate. The resulting object is saved to the attributes context under the **clientCertificate** object.

### Patch File

This filter sends an asynchronous request to Identity Cloud or IDM to patch a file payment consent with the status AwaitingAuthorisation.

* Filter source: [PatchFileConsent.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/PatchFileConsent.groovy)
* Process type: **REQUEST**
* Filter processing:
    * A request containing the current request payload (the file content) is sent to Identity Cloud or IDM, to patch the consent with the status AwaitingAuthorisation
    * If the status returned by the Identity Cloud or IDM patch request is OK, the filter chain is interrupted with a `200 OK` status.
    * If the status returned by the Identity Cloud or IDM patch request is not OK, the filter chain is interrupted with a `400 Bad Request` response.

### ProcessAccountConsent

This filter prepares account consent for Identity Cloud or IDM. 
* Filter source: [ProcessAccountConsent.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ProcessAccountConsent.groovy)
* Process type: **REQUEST**
* Filter processing:
    * Retrieves the Open Banking account access intent JSON.
    * Verifies the TPP is allowed to access the consent by ensuring the consent's oauth2ClientId matches the access_token's oauth2ClientId when doing a GET.
    * Creates a managed object in Identity Cloud or IDM.

### ProcessDetachedSig

This filter checks the incoming detached signature and saves it to the route state. If the detached signature is for an unencoded payload, validation is also performed.
* Filter source: [ProcessDetachedSig.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ProcessDetachedSig.groovy)
* Process type: **REQUEST**
* Filter processing:
    * The filter only applies if the request method is POST.
    * Parses API version from the inbound request.
        * If the API version cannot be parsed from the inbound request, a `Bad Request` response is returned.
    * Builds the JWT from the detached header.
        * If the detached signature header is missing from the inbound request or the detached signature has the wrong number of dots, a `Bad Request` response is returned.
    * Retrieves the JWS header and checks it for the b64 claim:
        * If the b64 claim exists and is set to false, and the API version is 3.1.3 or lower, then it is accepted and the detached signature is validated as a non-base64 payload.
        * If the b64 claim exists and the API version is 3.1.4 or higher, then it is rejected.
        * If the b64 claim does not exist and the API version is 3.1.4 or higher, then it is accepted and the detached signature is validated as a standard base64 payload.

### ProcessPaymentConsent

This filter prepares the request for Identity Cloud or IDM depending on the request method. On POST, it will prepare the create operation and on GET, the query operation.
* Filter source: [ProcessPaymentConsent.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ProcessPaymentConsent.groovy)
* Process type: **REQUEST**

### ProcessRegistration

This filter verifies the registration request and prepares the Identity Cloud or AM dynamic client registration JSON.
* Filter source: [ProcessRegistration.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ProcessRegistration.groovy)
* Process type: **REQUEST**
* Filter processing:
    * Checks that all the needed details are available in the client certificate for registration.
        * If the client certificate is missing or doesn't contain roles, a `Bad Request` response is returned.
    * Parses the incoming registration JWT and extracts the SSA.
        * If the registration has expired, it contains unsupported response types, there is no SSA or the issuer claim is invalid, a `Bad Request` response is returned.
    * Updates the OIDC registration request.
        * If the JWKS URI host is in the list of private JWKS hosts, then the request is proxied back through IG.
            * If the proxied JWKS host cannot be parsed, an `Internal Server Error` is returned.
            * If the JWKS URI is invalid, a `Bad Request` response is returned.
        * If the JWKS URI host is not in the list of private JWKS hosts, then a `Bad Request` response is returned because it must contain a valid JWKS endpoint.
    * The SSA and registration JWT is then stored for signature checks.

### RcsApiConsentRequestJwtResolver

This filter resolves the location of the consent request JWT for calls to the RCS Backend (API).
* Filter source: [RcsApiConsentRequestJwtResolver.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/RcsApiConsentRequestJwtResolver.groovy)
* Process type: **REQUEST**
* Filter processing:
    * For calls to the /details endpoint (which populates the UI), the JWT is included in the POST body as a raw string.
    * For calls to the /decision endpoint (which submits the consent decision), the JWT is included in the *consentJwt* field of a JSON object in the POST body. 

### SaveIntentIdOnAttributesContext

This filter gets the intent ID from the access token claims found on the OAuth2 context and saves it on the attributes context.
* Filter source: [SaveIntentIdOnAttributesContext.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/SaveIntentIdOnAttributesContext.groovy)
* Process type: **REQUEST**

### ScheduledPaymentExecutionTimeVerification

This filter validates if the **requestedExecutionDateTime** parameter in the payload contains a valid date.
* Filter source: [ScheduledPaymentExecutionTimeVerification.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ScheduledPaymentExecutionTimeVerification.groovy)
* Process type: **REQUEST**
* Filter processing:
    * The filter only applies if the request method is POST.
    * If the requestedExecutionDateTime value is valid, continue the filter chain.
    * If the requestedExecutionDateTime value is invalid, the filter will return `403 Bad Request` and interrupt the filter chain.

### TranslateAccountsResource

This filter checks permissions and accounts in the authorization response from Identity Cloud or AM.
* Filter source: [TranslateAccountsResource.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/TranslateAccountsResource.groovy)
* Process type: **REQUEST**
* Filter processing: As a prerequisite, a successful policy validation must happen before the policyDecision context can be populated:
    * Reads the list of granted accounts from the policyDecision context.
    * Reads the list of granted permissions from the policyDecision context:
        * If granted accounts or granted permissions are not found, an `Internal Server Error` is returned.
        * If granted accounts and permissions are found, the filter creates two lists:
            * grantedAccounts - all the accounts separated by a comma.
            * grantedPermissions - all the permissions separated by a comma.
    * The two resulting lists are added to the headers configured in the filter configuration. By default, the accounts are added to the `x-ob-account-ids` header and the permissions are added to the `x-ob-permissions` header.

### TranslateDomesticPaymentFundsConfirmationResource

This filter adjusts the URL for the downstream resource server.
* Filter source: [TranslatePaymentFundsConfirmationResource.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/TranslatePaymentFundsConfirmationResource.groovy)
* Process type: **REQUEST**
* Filter processing:
    * Adds amount and version query parameters to the URL. 

### TranslatePaymentResource

This filter adjusts the URL for the downstream resource server.
* Filter source: [TranslatePaymentResource.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/TranslatePaymentResource.groovy)
* Process type: **REQUEST**

### ValidateDebtorAccountInRS

This filter validates that the debtor account exists on the RS using account identifiers.
* Filter source: [ValidateDebtorAccountInRS.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ValidateDebtorAccountInRS.groovy)
* Process type: **REQUEST**
* Filter processing:
    * A request is sent to the RS /backoffice/accounts/search/findByAccountIdentifiers endpoint to check if the debtor account is valid.
        * If the status returned by the backoffice API is `OK`, the filter chain is allowed to continue.
        * If the status returned by the backoffice API is not `OK`, a `Failed to find the debtor account by account identifiers` error is thrown.
        * If the status returned by the backoffice API is `BAD_REQUEST`, an `Invalid debtor account, the debtor account provided in the consent does not exist` error is thrown.

### Validate File Consent

This filter sends an asynchronous request to the RS backend in order to validate the XML or JSON file payment file content.

* Filter source: [ValidateFileConsent.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ValidateFileConsent.groovy)
* Process type: **REQUEST**
* Filter processing:
    * A request is sent to the RS /backoffice/version/file-payment-consent endpoint to check if the file is valid:
        * If the status returned by the backoffice API is `OK`, the filter chain is allowed to continue.
        * If the status returned by the backoffice API is not `OK`, the filter chain is interrupted with a `400 Bad Request` response.

### ValidateIdempotencyKey

This filter checks the incoming `x-idempotency-key` header.

* Filter source: [CheckIdempotencyKey.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/CheckIdempotencyKey.groovy)
* Process type: **REQUEST**
* Filter processing:
    * The `x-idempotency-key` header is only checked for POST requests.
        * If the `x-idempotency-key` header is blank, a `Failed to get create the resource, 'x-idempotency-key' header / value expected' error is thrown.
    * The `x-idempotency-key` header is checked to make sure it does not exceed 40 characters in length.
    * The `x-idempotency-key` header is checked to make sure it has not expired.

### VRPTypeVerifier

This filter checks the VRPType is equal to Sweeping.

* Filter source: [VRPTypeVerifier.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/VRPTypeVerifier.groovy)
* Process type: **REQUEST**
* Filter processing:
    * The VRTType only exists if the consent has been submitted via a POST request.
    * The VRTType is checked to make sure it only exists once and has a value of **Sweeping** as only Sweeping payments are supported.

## ScriptableHandlers

### JwkmsGetTlsCert

This handler converts the incoming JWK set to PEM encoded TLS client certificate and key.

* Handler source: [JwkmsGetTlsCert.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/JwkmsGetTlsCert.groovy)
* Process type: **REQUEST**
* Handler processing:
    * If the request body cannot be parsed as a JWK set, the TLS key cannot be found in the JWK set, or the private key and/or certificate chain cannot be found in the TLS JWK, a `Bad Request` response is returned.

### JwkmsIssueCert

This handler generates certificates and keys, and returns them as a JWK set.

* Handler source: [JwkmsIssueCert.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/JwkmsIssueCert.groovy)
* Process type: **REQUEST**

### JwkmsSignClientClaims

This handler signs claims using the signing key from the incoming JWK set.

* Handler source: [JwkmsSignClientClaims.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/JwkmsSignClientClaims.groovy)
* Process type: **REQUEST**

### RepoApiClient

This handler fetches OAuth 2.0 client details from Identity Cloud or IDM.

* Handler source: [RepoApiClient.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/RepoApiClient.groovy)
* Process type: **REQUEST**
* Handler processing:
    * If the client ID cannot be parsed from the inbound request, a `Bad Request` response is returned.

### RepoConsent

This handler fetches Open Banking consent from Identity Cloud or IDM. 

* Handler source: [RepoConsent.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/RepoConsent.groovy)
* Process type: **REQUEST**

### RepoUser

This handler fetches user information from Identity Cloud or IDM.

* Handler source: [RepoUser.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/RepoUser.groovy)
* Process type: **REQUEST**
* Handler processing:
    * If the API client ID cannot be parsed from the inbound request, a `Bad Request` response is returned.

### SetContentTypeToPlainText

This handler sets the content type for the JWT to text/plain.

* Handler source: [SetContentTypeToPlainText.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/SetContentTypeToPlainText.groovy)
* Process type: **REQUEST**

## Other Scripts

### BasicAuthResourceServerFilter

This script is a simple implementation of HTTP Basic Authentication on the server side and is used by admin.json.

* Script source: [BasicAuthResourceServerFilter.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/BasicAuthResourceServerFilter.groovy)

### FapiCompliantAuthorizeRequestFilter

This script checks that calls to the /authorize endpoint are correctly formed and valid.

* Script source: [FapiCompliantAuthorizeRequestFilter.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/FapiCompliantAuthorizeRequestFilter.groovy)

### FapiTransactionIdFilter

This script sets the TransactionIdContext (`X-ForgeRock-TransactionID` header) to the same value as the `x-fapi-interaction-id` header if it is set.

* Script source: [FapiTransactionIdFilter.groovy](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/FapiTransactionIdFilter.groovy)