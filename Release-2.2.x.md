## Release 2.2.x Eminem

### Components

**Last versions**

| Component          | tag    | artifact | docker | helm chart | Change log                                                                                       |
|--------------------|--------|----------|--------|------------|--------------------------------------------------------------------------------------------------|
| Parent             | v2.0.0 | 2.0.0    |        |            | [2.0.0](https://github.com/SecureApiGateway/secure-api-gateway-parent/releases/tag/v2.0.0)       |
| Commons            | v2.2.0 | 2.2.0    |        |            | [2.2.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-common/releases/tag/v2.2.0) |
| IG                 | v2.2.1 | 2.2.1    | 2.2.1  |            | [2.2.1](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/releases/tag/v2.2.1) [2.2.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/releases/tag/v2.2.0)        |
| RCS                | v2.2.0 | 2.2.0    | 2.2.0  | 2.2.0      | [2.2.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rcs/releases/tag/v2.2.0)    |
| RS                 | v2.2.0 | 2.2.0    | 2.2.0  | 2.2.0      | [2.2.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs/releases/tag/v2.2.0)     |
| RCS-UI             | v2.2.0 | 2.2.0    | 2.2.0  | 2.2.0      | [2.2.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-ui/releases/tag/v2.2.0)     |
| Functional Tests   | v2.2.0 |          | 2.2.0  |            |                                                                                                  |

### Change log
<details>
<summary>Release 2.2.0</summary>

---
#### New Features

---

| IG |
|----|

Capturing Route Metrics adding `RouteMetricsFilter` as responsible for gathering and reporting metrics each time a route processes a request.
- Documentation: https://github.com/SecureApiGateway/SecureApiGateway/wiki/Capturing-Route-Metrics

The following OB UK IG routes have been renamed:
- `54-ob-token-endpoint.json` to `05-ob-as-token-endpoint.json`
- `60-internal-repo.json` to `100-internal-repo.json`
- `99-ob-as.json` to `99-ob-as-passthrough.json`

ParseCertificate groovy script has become redundant, a filter named `AddCertificateToAttributesContextFilter` has been created which can replace 
the ParseCertificate script in routes which need to access the cert multiple times. 
- Is responsible for retrieving the certificate from the header, parsing it and adding the X509Certificate object to the attributes context for other filters/scripts 
to retrieve. This means the certificate header is only parsed once, previously the DCR route was parsing the header twice.

`ContextCertificateRetriever` has been implemented which fetches the certificate from the attribute context. 
This can be used to retrieve the certificate added to the context by the filter: `AddCertificateToAttributesContextFilter`


Cleanup IG route config to replace the deprecated matches expression with the find expression

Fix to get and store the org_name claim value in the api client organisation, retrieved from the Software Statement.

Fix IG config deprecation warnings for `ClientCredentialsOAuth2ClientFilterHeaplet`: `ClientCredentialsOAuth2ClientFilter` configuration was using deprecated options, 
the configuration has been updated to use the `endpointHandler` as per the documentation: 
- https://backstage.forgerock.com/docs/ig/2023.4/reference/Filters.html#ClientCredentialsOAuth2ClientFilter



| Resource consent service User Interface (RCS-UI) |
|--------------------------------------------------|

Consent dialog aligned with Customer experience guide version [3.1.11](https://standards.openbanking.org.uk/customer-experience-guidelines/v3-1-11/)

</details>