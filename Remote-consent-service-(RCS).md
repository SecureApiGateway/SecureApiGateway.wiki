The [securebanking-openbanking-uk-rcs](https://github.com/SecureApiGateway/securebanking-openbanking-uk-rcs) repository contains the RCS backend and the [securebanking-ui](https://github.com/SecureApiGateway/securebanking-ui) repository contains the RCS UI.

You need to build Docker images for the RCS backend and UI per the READMEs in each of these repositories:

* [RCS backend README](https://github.com/SecureApiGateway/securebanking-openbanking-uk-rcs#readme)
* [RCS UI README](https://github.com/SecureApiGateway/securebanking-ui#readme)


## Configuring RCS backend
### Docker configuration

| Environment Variable                | Description                                                                               | Example Value                          |
|-------------------------------------|-------------------------------------------------------------------------------------------|----------------------------------------|
| CONSENT_REPO_URI | The base URI of the Consent Repo REST API | When deployed within a k8s cluster, the internal service address for the gateway component can be used e.g `http://ig:80` |
| RS_API_URI | The base URI of the RS REST API | When deployed within a k8s cluster, the internal service address for the RS component can be used e.g. `http://securebanking-openbanking-uk-rs:8080` |
| RCS_CONSENT_RESPONSE_JWT_SIGNINGKEYID | `kid` value to set in the consent response JWTs signed by the RCS | |
| RCS_CONSENT_RESPONSE_JWT_PRIVATEKEYPATH | Path to the RSA Private Key PEM file used to compute the JWT signature | |
| RCS_CONSENT_RESPONSE_JWT_ISSUER | The `iss` claim to set in the consent response JWTs signed by the RCS | |
| RCS_CONSENT_RESPONSE_JWT_SIGNINGALGORITHM | The JWT signing algorithm to use | Default: PS256 |

