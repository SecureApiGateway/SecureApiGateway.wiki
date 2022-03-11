# Accounts Access Flow
+ Open Banking Specifications Reference: [Accounts Access v3.1.8](https://openbankinguk.github.io/read-write-api-site3/v3.1.8/resources-and-data-models/aisp/Accounts.html)

## 11 - Open Banking Account Access

+ Protected system: Resource Server

+ Resources protected by the route:
    + /aisp/accounts
    + /aisp/accounts/{{AccountId}}
    + /aisp/accounts/{{AccountId}}/balances
    + /aisp/accounts/{{AccountId}}/transactions
    + /aisp/accounts/{{AccountId}}/beneficiaries
    + /aisp/accounts/{{AccountId}}/direct-debits
    + /aisp/accounts/{{AccountId}}/standing-orders
    + /aisp/accounts/{{AccountId}}/product
    + /aisp/accounts/{{AccountId}}/offers
    + /aisp/accounts/{{AccountId}}/party
    + /aisp/accounts/{{AccountId}}/parties
    + /aisp/accounts/{{AccountId}}/scheduled-payments
    + /aisp/accounts/{{AccountId}}/statements
    + /aisp/accounts/{{AccountId}}/statements/{{StatementId}}
    + /aisp/accounts/{{AccountId}}/statements/{{StatementId}}/transactions
    + /aisp/accounts/{{AccountId}}/statements/{{StatementId}}/file

+ Filters chain

| Filter name                 | Type                 | Applies on  | Description                                                                                                                                  |
| --------------------------- | -------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| ObResponseCheck             | Scriptable           | Response    | Ensures that the response received from the resource server is compliant with the Opena Banking specifications                               |
| ParseCertificate            | Scriptable           | Request     | Extracts the client certificate from the given header name - default ssl-client-cert                                                         |
| CertificateRoleCheck        | Scriptable           | Request     | [Ensure client certificate includes AISP role](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/Filters#certificaterolecheck)                                                                                                 |
| UriPathRewriteFilter        | OOTB                 | Request     | [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7/reference/UriPathRewriteFilter.html#UriPathRewriteFilter)                   |
| OAuth2ResourceServerFilter  | OOTB                 | Request     | [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7/reference/OAuth2ResourceServerFilter.html#OAuth2ResourceServerFilter) |
| PolicyEnforcementFilter     | OOTB                 | Request     | [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7/reference/PolicyEnforcementFilter.html#PolicyEnforcementFilter)          |
| TranslateAccountsResource   | Scriptable           | Request     | Check permissions and accounts in authz response from AM                                                                                     |
| Prepare consent audit trail | Scriptable           | Request     | Prepares the consent audit trail in JSON format                                                                                              |
| HeaderFilter                | OOTB                 | Request     | [HeaderFilter](https://backstage.forgerock.com/docs/ig/7/reference/HeaderFilter.html#HeaderFilter)                                           |

## 12 - Open Banking Account Access multiple routes

+ Protected system: Resource Server

+ Resources protected by the route:
    + /aisp/balances
    + /aisp/transactions
    + /aisp/beneficiaries
    + /aisp/direct-debits
    + /aisp/standing-orders
    + /aisp/products
    + /aisp/offers
    + /aisp/party
    + /aisp/scheduled-payments
    + /aisp/statements

+ Filters chain

| Filter name                 | Type                 | Applies on  | Description                                                                                                                                  |
| --------------------------- | -------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| ObResponseCheck             | Scriptable           | Response    | Ensures that the response received from the resource server is compliant with the Opena Banking specifications                               |
| ParseCertificate            | Scriptable           | Request     | Extracts the client certificate from the given header name - default ssl-client-cert                                                         |
| CertificateRoleCheck        | Scriptable           | Request     | Ensure client certificate includes AISP role                                                                                                 |
| UriPathRewriteFilter        | OOTB                 | Request     | [UriPathRewriteFilter](https://backstage.forgerock.com/docs/ig/7/reference/UriPathRewriteFilter.html#UriPathRewriteFilter)                   |
| OAuth2ResourceServerFilter  | OOTB                 | Request     | [OAuth2ResourceServerFilter](https://backstage.forgerock.com/docs/ig/7/reference/OAuth2ResourceServerFilter.html#OAuth2ResourceServerFilter) |
| PolicyEnforcementFilter     | OOTB                 | Request     | [PolicyEnforcementFilter](https://backstage.forgerock.com/docs/ig/7/reference/PolicyEnforcementFilter.html#PolicyEnforcementFilter)          |
| TranslateAccountsResource   | Scriptable           | Request     | Check permissions and accounts in authz response from AM                                                                                     |
| Prepare consent audit trail | Scriptable           | Request     | Prepares the consent audit trail in JSON format                                                                                              |
| HeaderFilter                | OOTB                 | Request     | [HeaderFilter](https://backstage.forgerock.com/docs/ig/7/reference/HeaderFilter.html#HeaderFilter)                                           |
