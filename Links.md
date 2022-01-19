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
- Bank simulation APP
  - https://rcs-ui.dev.forgerock.financial/
- AM
  - **jwk_uri**: https://iam.dev.forgerock.financial/am/oauth2/connect/jwk_uri
  - **.well-known**: https://iam.dev.forgerock.financial/am/oauth2/.well-known/openid-configuration
  - **.well-known alpha realm**: https://iam.dev.forgerock.financial/am/oauth2/realms/root/realms/alpha/.well-known/openid-configuration
- Swagger API docs
  - https://rcs.{namespace}.forgerock.financial/api-docs

## Ingress
| Name | Hosts | Paths | Backend |
| --- | --- | --- | --- |
| forgerock                          | obdemo.dev.forgerock.financial                                                    | /am, /rcs-api, /rs, /repo, /jwkms, /jwksproxy | ig |
| ig-web                             | obdemo.{namespace}.forgerock.financial                                            | /ig | ig |
| securebanking-openbanking-uk-rcs   | rcs.{namespace}.forgerock.financial                                               | / | securebanking-openbanking-uk-rcs |
| securebanking-openbanking-uk-rs    | rs.{namespace}.forgerock.financial                                                | / | securebanking-openbanking-uk-rs |
| securebanking-ui                   | rcs-ui.{namespace}.forgerock.financial, <br>swagger.{namespace}.forgerock.financial    | / |  securebanking-ui-rcs-ui |
