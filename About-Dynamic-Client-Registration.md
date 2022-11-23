Before a Client can use a protected API it is necessary to perform 'Dynamic Client Registration'. This is the process whereby the client of the API (the ApiClient) registers to be able to use the API. In doing so they must prove who they are, and that they can be trusted. 

The Dynamic Client Registration process is specified by the following rfc: 
[OAuth 2.0 Dynamic Client Registration Management Protocol](https://www.rfc-editor.org/rfc/rfc7592.html)

However, the Financial API specifications, themselves built upon OpenID Connect and OAuth 2.0 specs, have implications that affect how Dynamic Client Registration with a FAPI compliant API can be done. This is because it must be ensured that the ApiClient registration can't end up with a non-FAPI compliant OAuth2 client specified in the Authorization Server that is protecting the API. 
Relevant FAPI specifications can be found here:
https://fapi.openid.net/

There is no specific FAPI standard covering Dynamic Client Registration, but the UK Open Banking specifications have the following specifications, which work and provide a good framework that can be compliant with both the OAuth 2.0 Dynamic Client Registration rfc, and result in a trusted FAPI compliant OAuth 2.0 client registration within the Authorization Server that protects the API.
https://openbankinguk.github.io/dcr-docs-pub/v3.3/dynamic-client-registration.html

## How it works

![ApiClient 'Onboarding Process'](https://user-images.githubusercontent.com/1516395/203580979-6ac4dea2-972c-4315-8dda-910fb5f32a62.jpeg)

The above diagram shows the steps needed to onboard to use a protected API. 

### Actors

The ApiClientOrganisation - This is the organisation wishing to use the API
The ApiClient - This is the app team within the ApiOrganisation wishing to use the API
The Trusted Registry - This is a trusted registry. In the UK this is the Open Banking Directory, or the Open Banking Sandbox Directory. It is trust by both the ApiClient and the ApiProvider
The ApiProvider - This is the system providing the protected APIs





