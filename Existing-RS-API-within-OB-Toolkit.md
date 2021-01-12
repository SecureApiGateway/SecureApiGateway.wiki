## Responsibilities of Existing RS API within the OB Toolkit
This performs the following validation:

### All Payment Controllers
- verifyIdempotencyKeyLength();
- verifyJwsDetachedSignature();

Plus these methods indirectly via the applyFilters() method in the relevant "EndpointWrapper" (e.g. `PaymentsApiEndpointWrapper`):
- verifyAccessToken
- verifyMatlsFromAccessToken
- verifyFinancialId

### Payment Consent Controllers:
The Payment consent contollers call these validation methods:
- validateBalanceTransferPayment();
- validateMoneyTransferPayment();
- validatePaymPayment();
- validateRisk();
- exchangeRateVerifier.verify() (international only)

### Payment Controllers:
The Payment consent contollers call these validation methods:
- verifyPaymentIdWithAccessToken();
- verifyPaymentStatus();
- verifyRiskAndInitiation();

Additionally, the payment controllers update the status of the consent to `ConsentStatusCode.ACCEPTEDSETTLEMENTINPROCESS`.

### RSEndpointWrapper
The `RSEndpointWrapper` class has a series of generic verification methods:

- verifyAccessToken
- verifyMatlsFromAccessToken
- verifyFinancialId
- verifyMatcherVersion (callback URLs)

### Security Concerns
Verifying the access token involves verifyAccessToken(List<String> expectedScopes, List<OIDCConstants.GrantType> expectedGrantTypes)

Each API interface method has the following annotation:
`@PreAuthorize("hasAuthority('ROLE_PISP')")`