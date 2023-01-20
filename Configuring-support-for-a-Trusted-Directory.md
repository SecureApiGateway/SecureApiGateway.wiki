# Overview
The article: [About Dynamic Client Registration](https://github.com/SecureApiGateway/SecureApiGateway/wiki/About-Dynamic-Client-Registration) outlines the concept of a Trusted Directory. In this document we will discuss how to configure a Trusted Directory in Secure API Gateway.

# Configure TLS Trust
## Configure IG
This is required to allow IG to make connections to the Trusted Directory, for instance to retrieve the directory's JWKS in order to validate a JWT signature.

TBC

## Configure Identity Cloud

This is required if you want to allow API clients to use `tls_client_auth` OAuth 2.0 token endpoint auth method for this Trusted Directory. To support `private_key_jwt` token endpoint auth method, no additional configuration is required.
