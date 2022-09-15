The prebuilt ScriptableHandlers for IG are located in the [securebanking-openbanking-uk-gateway](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-gateway) repository. You can access them by navigating to config > 7.1.0 > securebanking > ig > scripts > groovy.

These ScriptableHandlers are used in the prebuilt [routes](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-Routes) alongside OOTB handlers.

The prebuilt ScriptableHandlers fall into the following categories:

* [Accounts access](#Accounts-access)
* [Payments](#Payments)
* [Token endpoint](#Token-endpoint)
* [Internal repo](#Internal-repo)
* [JWKMS](#JWKMS)

## Accounts access

### ReturnTeapotError

This handler returns an error if the CertificateThumbprintFilter fails to extract the client certificate thumbprint during processing.  

* Handler source: [ReturnTeapotError.groovy](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-gateway/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/ReturnTeapotError.groovy)
* Process type: **REQUEST**

## Payments

The following handler is also used for Payments but is defined elsewhere on this page:

* [ReturnTeapotError](#ReturnTeapotError)

## Token endpoint

The following handler is also used for the Token endpoint but is defined elsewhere on this page:

* [ReturnTeapotError](#ReturnTeapotError)

## Internal repo

### RepoApiClient

This handler fetches OAuth 2.0 client details from Identity Cloud or IDM.

* Handler source: [RepoApiClient.groovy](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-gateway/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/RepoApiClient.groovy)
* Process type: **REQUEST**

### RepoConsent

This handler fetches Open Banking consent from Identity Cloud or IDM. 

* Handler source: [RepoConsent.groovy](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-gateway/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/RepoConsent.groovy)
* Process type: **REQUEST**

### RepoUser

This handler fetches user information from Identity Cloud or IDM.

* Handler source: [RepoUser.groovy](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-gateway/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/RepoUser.groovy)
* Process type: **REQUEST**

## JWKMS

### JwkmsGetTlsCert

This handler converts the incoming JWK set to PEM encoded TLS client certificate and key.

* Handler source: [JwkmsGetTlsCert.groovy](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-gateway/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/JwkmsGetTlsCert.groovy)
* Process type: **REQUEST**

### JwkmsIssueCert

This handler generates certificates and keys, and returns them as a JWK set.

* Handler source: [JwkmsIssueCert.groovy](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-gateway/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/JwkmsIssueCert.groovy)
* Process type: **REQUEST**

### JwkmsSignClientClaims

This handler signs claims using the signing key from the incoming JWK set.

* Handler source: [JwkmsSignClientClaims.groovy](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-gateway/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/JwkmsSignClientClaims.groovy)
* Process type: **REQUEST**

### SetContentTypeToPlainText

This handler sets the content type for the JWT to text/plain.

* Handler source: [SetContentTypeToPlainText.groovy](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-gateway/blob/master/config/7.1.0/securebanking/ig/scripts/groovy/SetContentTypeToPlainText.groovy)
* Process type: **REQUEST**
