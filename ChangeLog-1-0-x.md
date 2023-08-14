## Release 1.0.x
- Aerosmith

### Components

**Last versions**

| component        | Helm chart version | Full changelog                                                                                                          |
|------------------|--------------------|-------------------------------------------------------------------------------------------------------------------------|
| Common           | `1.0.5`            | [compare v1.0.4 vs v1.0.5](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-common/compare/v1.0.4...v1.0.5) |
| IG               | `1.0.3`            | [compare v1.0.2 vs v1.0.3](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk/compare/v1.0.2...v1.0.3)        |
| RS               | `1.0.3`            | [compare v1.0.2 vs v1.0.3](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs/compare/v1.0.2...v1.0.3)     |
| RCS              | `1.0.3`            | [compare v1.0.2 vs v1.0.3](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rcs/compare/v1.0.2...v1.0.3)    |
| RCS-UI           | `1.0.4`            | [compare v1.0.3 vs v1.0.4](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-ui/compare/v1.0.3...v1.0.4)     |
| Functional Tests | `1.0.4`            | N/A                                                                                                                     |  

### Change log
<details>
<summary>Release 1.0.0</summary>

- First Release [Implementation status](SAPI-G-Implementation-Status.md)

</details>
<details>
<summary>Release 1.0.1</summary>

---
#### New Features

---

| Trusted Directory |
|-------------------|

There was an API to obtain the pem and key file for the TLS certs, but not for the Signing certs.

Added new method to allow clients to obtain the tls key/pem pair from the `JWKS` issued by IG and one for the sig key/pem pair too, 
so that the clients can easily obtain the key to use for signing, rather than relying on requests to IG to sign payloads using the supplied jwks.

Now the same set of tests could be used for either the IG Test Trusted Directory or the OB Test Directory issued certs.

This helps to have one Postman collection, with two different sections for creating the registration request.
One that uses OB Certs and one that uses IG issues certs, and the rest of the collection would work which ever type of certs you were using.|

| Payment initiation |
|--------------------|

In the payment initiation, the debtor account is optional as the `PISP` may not know the account
identification details for the PSU.

When the `PISP` knows the account identification, the debtor account is provided in the consent.

Now the Resource Consent Service user App, displays the consent details with a preselected
account that match with the debtor account provided in the consent, otherwise the app will display the
user accounts to be selected.

---
The `Initiation` and `Risk sections` of the `domestic-payment` request must match the `Initiation` and `Risk` sections of the corresponding `domestic-payment-consent` request.

This version fix a Deserialization and Serialization problem with the date times when the system verify the payment submission against the payment consent.

To compare date times between different objects using the date time must have the same chronology, instant and Time zone, now the system deserialize and serialize the date times to UTC `YYYY-MM-DD'T'HH:mm:ssZ` to store it and for equality checks

---
#### Bug Fixes

---

| Payment initiation |
|--------------------|

All elements in the Initiation payload that are specified by the `PISP` must not be changed via the ASPSP as this is part of formal consent from the PSU.

In the payment initiation, the debtor account is optional as the `PISP` may not know the account
identification details for the PSU.

When the `PISP` knows the account identification, the debtor account is provided in the consent.

In the last version `1.0.0` the system updated the debtor account submitted in the consent with the account selected by the user,
when the user approved the consent, therefore and consequently the consent was modified.

As the initiation payload consent should not be changed, but the system needs to know the accountId from the account
selected by the user, or the debtor account provided in the consent, to process properly the payment to simulate a bank payment process.
The system now store the accountId (could be the selected by the user or the debtor account provided in the consent)
in an external field without modify the payment consent that will remain exactly the same data provided in the initiation payload.

| FAPI |
|------|

The OB spec, since version v3.1.2 are aligned with FAPI Implementer's Draft 2.

Changes for alignment with FAPI Implementer's Draft 2:
- Replace references of `x-fapi-customer-last-logged-time` to `x-fapi-auth-date`
- Make references of `x-fapi-financial-id` no mandatory

</details>

<details>
<summary>Release 1.0.2</summary>

---
#### Issue List

---

- https://github.com/secureapigateway/secureapigateway/issues/979
- https://github.com/secureapigateway/secureapigateway/issues/981
- https://github.com/secureapigateway/secureapigateway/issues/939
- https://github.com/secureapigateway/secureapigateway/issues/980
- https://github.com/secureapigateway/secureapigateway/issues/983

---
#### New Features

---
| General  |
|----------|

- Spring Jackson Mapper improvements to Serialize and Deserialize json.
- Increase test coverage
- Bumped commons version [1.0.4](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-common/releases/tag/v1.0.4)
- Helm charts improvements.

---
#### Bug Fixes

---

| Payment initiation |
|--------------------|

**Payment Initiation Validation**: To be sure that the payment initiation section and consent initiation section pass the equality verification when the payload contains big decimals.

It has been implemented a new `EqualityVerificationUtil` class to verify BigDecimal fields where the use of `Objects.equals` generated, to check the equality, is was not appropriated and caused equality verification issues.

Now for the OB objects generated, to validate BigDecimals,  it's used `EqualityVerificationUtil.BigDecimalUtil#isEqual(...)` method in the generated `equals` method.

---
**Payment submission Validation**: New validation script has been added on the payment submit routes.

This script compares the consentId from the request payload against the consentId from the provided access token.
This comparison prevents access the resources with an access token obtained from another consent.

---
**International payments**: In the case where the TPP does not specify the ExchangeRateInformation, then the ASPSP will generate an indicative exchange rate data to show in the UI.
</details>
<details>
<summary>Release 1.0.3</summary>

---
#### Issue List

---

- https://github.com/SecureApiGateway/SecureApiGateway/issues/580
- https://github.com/SecureApiGateway/SecureApiGateway/issues/984
- https://github.com/SecureApiGateway/SecureApiGateway/issues/986
- https://github.com/SecureApiGateway/SecureApiGateway/issues/1005
- https://github.com/SecureApiGateway/SecureApiGateway/issues/1010
- https://github.com/SecureApiGateway/SecureApiGateway/issues/1013
- https://github.com/SecureApiGateway/SecureApiGateway/issues/1015
- https://github.com/SecureApiGateway/SecureApiGateway/issues/1027

---
#### New Features

---

| Validation Framework |
|----------------------|

Now the Secure API Gateway provides a validation framework which can be used to validate the consents and payment actions.
This framework has been designed:
- To be plugged into any `Test facility Bank`, so that it can be leveraged in our `Test facility Bank` simulator or a custom written `Test facility Bank` provided by a client.
- To be extensible so that additional validations rules can be plugged in.
  See: https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs/blob/master/secure-api-gateway-ob-uk-rs-validation/README.md

| Test Facility |
|---------------|

Now Secure API Gateway provides an API to push `psu` (bank customers) account data, so that the customers can push to the platform his own users and accounts data for test purposes.
See: https://github.com/SecureApiGateway/SecureApiGateway/wiki/Create-test-facility-bank-users-and-data

| Architecture |
|--------------|

The current architecture is hampered by storing consents in IDM, which has forced a lot of OB biz logic to get pushed into IG.
This release has been build to make ready the switch from IDM to MongoDB to store the consents.

Preparing the Secure API Gateway platform transition to:
- Be responsible for managing consents in a MongoDB database instead of store the consents in IDM.
- Provide an Internal API to support the persistence operations for consents stored in mongoDB
> Currently, the consents still stored in IDM, the new feature is disabled and not available yet.

---
#### Bug Fixes

---

| Payment initiation |
|--------------------|

`ReadRefundAccount` optional field has been fixed for all payments to populate properly the `Refund.Account` in the payment response when the `ReadRefundAccount` is `Yes`.

| VRP payments |
|--------------|

VRP funds confirmation request must call the API using POST instead of GET.

| International Payments |
|------------------------|

Deleted wrong validation, required that the values of `CurrencyOfTransfer` and `ExchangeRateInformation/UnitCurrency` matches.

| Consent Journey |
|-----------------|

Fixed `Bad Request` error when the `psu` (bank customer) rejects a consent.

| IG |
|----|

Fixed IG groovy script that validates the consent status when a TPP call the API `Payment Funds Confirmation` before submit a payment, the consent status must be `Authorised` to accept the request, otherwise the request will be rejected with the proper error `"ErrorCode": "UK.OBIE.Resource.InvalidConsentStatus"`

</details>