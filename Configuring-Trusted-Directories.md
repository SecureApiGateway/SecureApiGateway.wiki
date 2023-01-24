# Overview
The article: [About Dynamic Client Registration](About-Dynamic-Client-Registration) outlines the concept of a Trusted Directory. In this document we will discuss how to configure the Trusted Directories supported by the Secure API Gateway.

# Configure TLS Trust
## Configure IG
This is required to allow IG to make connections to the Trusted Directory, for instance to retrieve the directory's JWKS in order to validate that a JWT was signed by the directory.

Each trusted directory must have their CA cert installed into the IG truststore, for steps to achieve this see: [Configuring the IG truststore](Configure-IG#configure-the-truststore)

## Configure Identity Cloud

This is required if you want to allow API clients to use `tls_client_auth` OAuth 2.0 token endpoint auth method for this Trusted Directory. 

Note: to support `private_key_jwt` token endpoint auth method, no additional configuration is required.

TBC