[ForgeRock Identity Platform](https://www.forgerock.com/identity-and-access-management-platform) provides Identity and Access Management services to SAPI-G that enables it to support the UK Open Banking Security Profile.

> **NOTE**: This guide assumes you have already deployed the Identity Platform using [ForgeOps](https://backstage.forgerock.com/docs/forgeops/7.3/index.html). 

In order to configure Identity Platform for use with SAPI-G, you need to: 
* Add support for tls_client_auth (mTLS Authentication)

## Add support for tls_client_auth (mTLS Authentication)

`tls_client_auth` is one of the FAPI compliant OAuth 2.0 client authentication methods.

To support this method of authentication, AM needs to know which certificate authorities to trust for this purpose. See [Mutual TLS](https://backstage.forgerock.com/docs/am/7.3/oauth2-guide/client-auth-mtls.html) for further information on configuring AM for mutual TLS.
