The [secure-api-gateway-ob-uk-rcs](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rcs) repository contains the RCS backend and the [secure-api-gateway-ob-uk-ui](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-ui) repository contains the RCS UI.

You need to build Docker images for the RCS backend and UI per the READMEs in each of these repositories:

* [RCS backend README](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rcs#readme)
* [RCS UI README](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-ui#readme)


## Configuring the RCS backend
### Docker configuration

| Environment Variable                | Description                                                                               | Example Value                          |
|-------------------------------------|-------------------------------------------------------------------------------------------|----------------------------------------|
| CONSENT_REPO_URI | <p>The base URI of the Consent Repo REST API | When deployed within a k8s cluster, the internal service address for the gateway component can be used. </p><p>For example: `http://ig:80` </p>|
| RS_API_URI | <p>The base URI of the RS REST API | When deployed within a k8s cluster, the internal service address for the RS component can be used. </p><p>For example: `http://securebanking-openbanking-uk-rs:8080` </p>|
| RCS_CONSENT_RESPONSE_JWT_SIGNINGKEYID | `kid` value to set in the consent response JWTs signed by the RCS | |
| RCS_CONSENT_RESPONSE_JWT_PRIVATEKEYPATH | Path to the RSA Private Key PEM file used to compute the JWT signature | |
| RCS_CONSENT_RESPONSE_JWT_ISSUER | The `iss` claim to set in the consent response JWTs signed by the RCS | |
| RCS_CONSENT_RESPONSE_JWT_SIGNINGALGORITHM | The JWT signing algorithm to use | Default: PS256 |

