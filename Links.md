# Links
- Continuous Delivery tool for kubernetes
  - https://argo.dev.forgerock.financial
- CDK platform
  - https://iam.dev.forgerock.financial/platform/
- Cloud platform
  - https://openam-forgerock-securebankingaccelerato.forgeblocks.com/platform/#/
- openIG
  - https://obdemo.{namespace}.forgerock.financial/ig
  - https://obdemo.{namespace}.forgerock.financial/ig/openig/studio/
- Discovery (to deprecate)
  - https://obdemo.{namespace}.forgerock.financial/rs/open-banking/discovery
- AM
  - **jwk_uri**: https://iam.dev.forgerock.financial/am/oauth2/connect/jwk_uri
  - **.well-known**: https://iam.dev.forgerock.financial/am/oauth2/.well-known/openid-configuration
  - **.well-known alpha realm**: https://iam.dev.forgerock.financial/am/oauth2/realms/root/realms/alpha/.well-known/openid-configuration

## Ingress
| Name                   | Hosts                                      | Paths                                                                                                | Backend | Purpose                                                                                                                                                                                                                                |
|------------------------|--------------------------------------------|------------------------------------------------------------------------------------------------------|---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| mtls                   | mtls.sapig.{namespace}.forgerock.financial | /rs/, /am/oauth2/realms/root/realms/alpha/access_token, /am/oauth2/realms/root/realms/alpha/register | ig      | For routes requiring mTLS (Mutual TLS), such as Open Banking API calls.<p>The client must provide a TLS certificate when calling this ingress.</p><p>The ingress will do TLS with the ASPSP's Open Banking directory issued OBWac.</p> |
| forgerock              | sapig.{namespace}.forgerock.financial      | /am, /rcs/api, /rcs/ui, /jwksproxy                                                                   | ig      | For routes which do not require mTLS.<p>A regular TLS certificate issued by a CA that is trusted by the browser is used, for ForgeRock environments this is a Let's Encrypt cert.</p>                                                  |
| test-trusted-directory | sapig.{namespace}.forgerock.financial      | /jwkms/                                                                                              | ig      | (Optional) This ingress is used when a deployment wants to host their own Test Trusted Directory, to allow TPPs or developers to use certs issued by this directory instead of real Open Banking directory certs.                      |

