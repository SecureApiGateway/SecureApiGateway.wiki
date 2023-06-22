In this article we are going to examine how a FinTech company can sign up to use a protected API, and how the Secure API Gateway (SAPI-G) supports this process using Dynamic Client Registration (DCR).

## Overview

The following diagram shows the onboarding steps needed to use a protected API:

![ApiClient 'Onboarding Process'(1)](https://user-images.githubusercontent.com/1516395/231984380-c05b42c1-bac6-4058-9bfb-c5cfd4906148.jpeg)

### Actors

* **ApiClientOrganisation** - This is the organisation wishing to use the API.
* **ApiClient** - This is the app team within the ApiOrganisation wishing to use the API. 
* **Trusted Directory** - This is a Trusted Directory. In the UK, this is the Open Banking Directory or the Open Banking Sandbox Directory. It is trusted by both the `ApiClient` and the `ApiProvider`. In other eco-systems, the Directory will be different. In some cases, it can be a directory provided by the `ApiProvider`. For example, a bank wishing to provide innovative new custom APIs outside of a regulated system could create their own Trusted Directory.  
* **ApiProvider** - This is the system providing the protected APIs,  

## Detailed steps

### Step 1 - Register with the Trusted Directory
The `ApiClientOrganisation` will need to register with the Trusted Directory. This step typically involves the Trusted Directory asking the `ApiClientOrganisation` to prove who they are and provide levels of assurance to the Trusted Directory. In the UK Open Banking world, the Open Banking Directory registration process may involve providing details of their Financial Services Authority registration, contacts within the organisation and other relevant assurances.

### Step 2 - Create a Software Statement
This step is likely to vary according to which Trusted Directory you are using, but the purpose will be the same. A software statement must be created for each application involved in the ecosystem. For example, an `ApiClientOrganisation` that intends to offer two Open Banking applications to the market would have a Software Statement registered for each of those application's servers. They may also have other Software Statements relating to Development or Staging systems for each application. A Software Statement allows management of all of the items needed to perform Dynamic Client Registration with `ApiProviders` in the ecosystem. This includes:
- Transport Certificates
- Signing Certificates
- Software Statement Assertions (SSA). SSAs are json web tokens (JWTs) signed by the Trusted Directory. The JSON payload contains OAuth 2.0 related information required by the `ApiProvider` to perform Dynamic Client Registration. This includes items such as Roles, software redirect URIs, and critically a `jwks_uri` that holds the public key that can be used to validate either the transport key or signing key used by the `ApiClient`. Each Software Statement created has a unique `jwks_uri`.

### Step 3 - Obtain Transport and Signing Keys
Each Trusted Directory may have a different mechanism for achieving this step. For example, the Open Banking Directory allows multiple ways of creating or associating keys with a Software Statement. 

#### eIDAS Certificates
eIDAS certificates (containing the eIDAS public key) can be uploaded to the directory. eIDAS certificates typically only identify an `ApiClientOrganisation` and it is common for a single eIDAS certificate to be associated with multiple software statements. The Open Banking directory provides the ability to associate and disassociate an eIDAS certificate with Software Statements. There are two types of eIDAS certificates:
- OBWac - the transport certificate as part of the Mutual Authentication TLS that allows the `ApiProvider` to validate that the TLS connection has been made by the `ApiClient`.
- OBSeal - can be used to validate that JWTs have been signed by the `ApiClient`.
Once an eIDAS certificate has been uploaded to the Open Banking Directory, it will be added to the `jwks_uri` that contains all of the certificates associated with a specific software statement. 
#### OB Certificates
eIDAS certificates are not always available to all participants in the UK Open Banking ecosystem, so the Open Banking directory allows an `ApiClient` to create public transport and signing certificates, signed by the Trusted Directory, by uploading a Certificate Signing Request (CSR). The `ApiClient` must keep the private key created when the CSR was created safe for later use. The Directory will allow the creation of an OBWac certificate for transport and an OBSeal certificate to validate message signing.

### Step 4 - Download a Software Statement Assertion

As previously mentioned, the Software Statement Assertion is a JWT containing a JSON representation of the Software Statement signed or MACed using a JWE (JSON Web Encryption) signature. More can be read about the Software Statement in the [OAuth 2.0 Dynamic Client Registration Protocol](https://www.rfc-editor.org/rfc/rfc7591#section-2.3)

The Software Statement is signed by the issuing Trusted Directory and it must be possible to validate the Software Statement using public keys found in that trusted directory's jwks_uri. This jwks_uri holds the public keys used by the Trusted Directory and should not be confused with the jwks_uri that is created by the Trusted Directory for each Software Statement.

### Step 5 - Perform Dynamic Client Registration

Before a Client can use a protected API, it is necessary to perform Dynamic Client Registration. This is the process where the `ApiClient` registers via an API to be able to use the protected APIs. In doing so they must prove who they are and that they are trusted by a Trusted Directory. 

The Dynamic Client Registration process is specified by the following RFCs:    
* [OAuth 2.0 Dynamic Client Registration Protocol](https://www.rfc-editor.org/rfc/rfc7591)  
* [OAuth 2.0 Dynamic Client Registration Management Protocol](https://www.rfc-editor.org/rfc/rfc7592.html)  
* [OpenID Connect Dynamic Client Registration 1.0](https://openid.net/specs/openid-connect-registration-1_0.html)  

It is not enough to simply consider these specifications though, one must also consider the [Financial API Specifications (FAPI)](https://fapi.openid.net/#dev). FAPI is built upon OpenID Connect and OAuth 2.0 specs and "is an industry-led specification of JSON data schemas, security and privacy protocols to support use cases for commercial and investment banking accounts as well as insurance and credit card accounts". In reality, FAPI is a set of guidelines that dictate how to use OpenID Connect and OAuth 2.0 to achieve an implementation that is secure enough for handling sensitive or private data. 

The FAPI specs affect how Dynamic Client Registration with a FAPI-compliant API must be done; the `ApiClient` registration cannot have a non-FAPI compliant OAuth2 client specified in the Authorization Server that is protecting the API. 

There is no specific FAPI standard covering Dynamic Client Registration, but the UK Open Banking specifications have the following specifications that provide a good framework for being compliant with the OAuth 2.0 Dynamic Client Registration RFC, and result in a trusted FAPI-compliant OAuth 2.0 client registration within the Authorization Server that protects the API: [The Open Banking Dynamic Client Registration Specifications](https://openbankinguk.github.io/dcr-docs-pub/v3.3/dynamic-client-registration.html)

The `ApiClient` now has everything required in order to perform Dynamic Client Registration. The URL to which the registration request is made is found in the ApiProvider's `.well-known/openid-configuration` endpoint. The URL for this should be published in their developer guidelines. 

The form of the request is dictated by the OAuth 2.0 Dynamic Client Registration request RFC and the OpenID Connect Dynamic Client Registration 1.0 specifications. As previously mentioned, there is currently no FAPI Dynamic Client Registration specification, but there is a [UK Open Banking Dynamic Client Registration specification](https://openbankinguk.github.io/dcr-docs-pub/v3.3/dynamic-client-registration.html) that can be followed to ensure that you end up with a FAPI compliant OAuth 2.0 client registration in the ApiProvider's Authorization Server. 

Points of note:
- You must provision a software statement. 
- The token_endpoint_auth_method is mandatory, but allows values that are Non-FAPI compliant, although the enhanced definition states that "It should be noted that only tls_client_auth and private_key_jwt are FAPI compliant."
- The following fields are constrained by the FAPI specifications: `id_token_signed_response_alg`, `request_object_signing_alg`, `token_endpoint_auth_signing_alg`, `backchannel_token_delivery_mode` & `backchannel_authentication_request_signing_alg`

The following diagram shows the form of the registration request:
![DynamicClientRegistrationRequest](https://user-images.githubusercontent.com/1516395/203782180-7ea146ed-0aea-41a3-8d16-9c3ac4d8a2cf.jpeg)


## How does SAPI-G handle registration requests?

SAPI-G requires that:
- The registration request object contains the `software_statement` claim.
- The registration request object has been signed using the signing key associated with the signing certificate that is associated with the Software Statement created by the ApiClient in the Trusted Directory. 
- The Software Statement must conform to the relevant sections of the OAuth 2.0 Dynamic Client Registration specification, that is, [section 2.3](https://www.rfc-editor.org/rfc/rfc7591#section-2.3) and contain claims specified in accordance with the client metadata specification found in [section 2](https://www.rfc-editor.org/rfc/rfc7591#section-2).
- The Software Statement Assertion has been signed by a Trusted Directory, which is trusted by SAPI-G (see Note 1 below).
- The jwks_uri claim must be present in the software statement. It must point to the JWKS that was created by the Trusted Directory to hold the public keys associated with the Software Statement (see Note 2 below).

> **NOTE 1**: SAPI-G must be configured for each Trusted Directory. It must be able to:
>  - Trust the certificates used to create the HTTPS connection with any JWKS hosted by the Trusted Directory.
>  - Validate the SSAs issued by the Trusted Directory against a pre-configured JWKS holding public certificates that can validate the Trusted Directory's signing keys.  

> **NOTE 2**: Open Banking issued SSAs don't contain a jwks_uri claim. Instead, they contain a claim called `software_jwks_endpoint`. The field of the SSA that SAPI-G will use to obtain the URL of the JWKS can be configured to handle such situations. 


### Validation of the request

To validate the Dynamic Client Registration request, SAPI-G performs the following steps:

1. Obtain the SSA from the software_statement claim in the registration request JWT that is sent as the body of the POST request to the /register endpoint.
1. Validate the SSA signature using the JWKS of the Trusted Directories it has been configured to trust.
1. Obtain the JWKS for the Software Statement from the SSA claims (default is the jwks_uri claim, but this can be overridden for different Trusted Directories).
1. Validate the request JWT signature using the Software Statement JWKS obtained from the SSA.
1. Perform checks on the SSA/Request JWT as described by the relevant Dynamic Client Registration Specifications.
1. Ensure the request is FAPI compliant.
1. Create the OAuth2 Client registration and provide the response to the `ApiClient`.

## Conclusion

Hopefully, this article has given an overview of the process by which a Client (for example, a FinTech) can securely register to use a protected API. In cases such as the UK Open Banking, there is a central Trusted Directory run by a governing body, and in other cases, the provider of the API may choose to run such a Directory themselves. In all cases, there is a 'vetting process' during which the `ApiClient` needs to prove their suitability and trustworthiness to join the API ecosystem. 

SAPI-G uses certificates and software statements issued by the Trusted Directory to determine if the `ApiClient` attempting to perform Dynamic Client Registration is trustworthy enough to be given access to the secured APIs. 
