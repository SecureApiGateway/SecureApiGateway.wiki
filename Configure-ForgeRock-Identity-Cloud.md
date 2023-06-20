[ForgeRock Identity Cloud](https://www.forgerock.com/platform/identity-cloud) provides Identity and Access Management services to SAPI-G that enables it to support the UK Open Banking Security Profile.

**NOTE**: This guide assumes you already have a working Identity Cloud tenant or you have deployed the Identity Platform using [ForgeOps](https://backstage.forgerock.com/docs/forgeops/7.3/index.html). 

**NOTE**: All configuration is in the Alpha realm in the Secure API Gateway team’s deployments.

In order to configure Identity Cloud (or Identity Platform) for use with SAPI-G, you need to: 
* [Add support for tls_client_auth (mTLS Authentication)](Add-support-for-tls_client_auth-(mTLS-Authentication))
* [Apply the SAPI-G configuration](Apply-the-SAPI-G-configuration)
* [Add a custom domain](Add-a-custom-domain)
