## RCSDetailsGatewayApiController - details endpoint

`/api/rcs/consent/details/* (POST)`
```
ResponseEntity details(String consentRequestJwt, String ssoToken)
```

### Intention
To retrieve a `DomesticPaymentConsentDetails` response containing the amount, accounts, username, logo, merchant name etc. Also to update the consent with the paymentId. Generates account data if it is not present.

### Steps
1. Gets claims from the signed consent request JWT (received by AM)
1. Gets the intent ID and client ID from the JWT's claims
1. Gets the profile from the `userProfileService`, using the ssoToken (cookie containing the user session)
1. Gets the username from the profile using the key set in value ${am.userprofile.id}
1. Calls internal method `getAccountOrGenerateData()` (see below)
1. Finally calls `intentTypeService.consentDetails(intentId, consentRequestJwt, accounts, username, clientId)`, (which calls `rcsDomesticPaymentDetailsApi.consentDetails()` for `PAYMENT_DOMESTIC_CONSENT` - see below)

#### RCSDetailsGatewayApiController.getAccountOrGenerateData()

1. Calls `accountsService.getAccountWithBalances()` (which calls `rsStoreRoot + "/api/accounts/search/findByUserId?userId=123&withBalance=true"`)
2. If accounts is empty:
```
psuCounterEntryKPIService.pushPsuCounterEntry(PsuCounterEntry.builder().count(1l).day(DateTime.now()).build());
userDataService.generateUserData(username);
accounts = accountsService.getAccountWithBalances(username);
```

#### RCSDomesticPaymentDetailsApi.consentDetails()

1. Gets the `FRDomesticConsent` from the "payment" service (though it's really the payment consent service): `domesticConsent = paymentService.getPayment(consentId);`
1. If the consent request includes a debit account, then it finds the matching one in the supplied list of accounts (throws error if not found).
1. Gets the TPP from the RS store (`rsStoreRoot + "/tpps/"`), using the PISP ID within the consent.
1. Verifies the TPP created the consent.
1. Updates the consent with the userId: `domesticConsent.setUserId(username);` (and calls `paymentService.updatePayment(domesticConsent);`)
1. Returns `DomesticPaymentConsentDetails`, containing the `instructedAmount` and the list of accounts (`AccountWithBalance`) objects.


## RCSConsentDecisionApiController - decisions endpoint

`/api/rcs/consent/decision/* (POST)`
```
ResponseEntity<RedirectionAction> decisionAccountSharing(String consentDecisionSerialised, String ssoToken)
```

### Intention
To authorise or reject a consent and redirect the user to the original "oauth2/openId" request with a consent response JWT. Generates and sends the RCS response to AM.

### Steps
1. The provided `consentDecisionSerialised` gets deserialised into a `ConsentDecision`, containing a signed JWT and a String value of "allow" or "deny".
1. The following items are extracted from the JWT's claims:
        - Intent ID ("openbanking_intent_id")
        - crsf
        - clientId
        - scopes
        - consentApprovalRedirectUri
1. Depending on the intent id prefix, the `IntentTypeService` uses the relevant factory to create the required `ConsentDecisionDelegate` (e.g. `DomesticPaymentConsentDecisionDelegate`).
1. The consent (retrieved via the "paymentService") is provided to the `DomesticPaymentConsentDecisionDelegate`, which gets the TPP from the consent (`getTppIdBehindConsent()`).
1. `RCSConsentDecisionApiController` then:
	- Checks the TPP is retrieved ok and its ID matches the clientId in the JWT claims.
	- Gets the user profile using the provided `ssoToken` and ensures its username matches the user of the consent.
	- Calls `consentDecisionDelegate.consentDecision()`, which calls `paymentConsentDecisionUpdater.applyUpdate()`.
1. `PaymentConsentDecisionUpdater.applyUpdate()`:
	- Retrieves the payment's account from the RS Store - `/api/accounts/search/findByUserId`
	- Sets the status of the consent to `AUTHORISED` or `REJECTED`
	- If `AUTHORISED`, it also sets the accountId on the consent (which is updated via the "paymentService")
1. Finally the `RCSConsentDecisionApiController` redirects the resource owner to the original `oauth2/openid` request but with a consent response JWT:
	- Generates a consent response JWT (`RcsService` uses the `cryptoApiClient` - i.e. jwkms).
	- Calls `RcsService.sendRCSResponseToAM()` which generates a 302 (FOUND) response (I've skipped over the complexity here).
	- Redirects the user to the location header from the response from `sendRCSResponseToAM`.


## AutodecisionsApiController

`/api/rcs/consent/auto-accept/* (POST)`
```
ResponseEntity<RedirectionAction> autoAccept(String consentRequestJwt, String ssoToken)
```

### Intention
Similar to `RCSConsentDecisionApiController`, but with the intention of authorising/declining a consent automatically, without the validation checks. Uses the first account in the list from the call to rsStore.

### Steps
1. Gets INTENT_ID ("openbanking_intent_id"), CLIENT_ID, CSRF, SCOPES and CONSENT_APPROVAL_REDIRECT_URI from JWK claims
1. Gets the user profile using the ssoToken header (URL from `amOpenBankingConfiguration.endpointUserProfile`)
1. Gets the username from the user profile using `amOpenBankingConfiguration.userProfileId`
1. Calls `getAccountOrGenerateData()`, which calls `"/api/fake-data/generate"` if no data is returned from the first call to `"/api/accounts/search/findByUserId"`.
1. Depending on the intent id prefix, it uses the relevant factory to create the required `ConsentDecisionDelegate` (e.g. `DomesticPaymentConsentDecisionDelegate`)
1. The consent (retrieved via the "paymentService") is provided to the `DomesticPaymentConsentDecisionDelegate`.
1. `DomesticPaymentConsentDecisionDelegate.autoaccept()` is called, which in turns calls `PaymentConsentDecisionUpdater.applyUpdate()` (with the first account id)
1. PaymentConsentDecisionUpdater.applyUpdate():
	- Retrieves the payment's account from the RS Store - `/api/accounts/search/findByUserId`.
	- Sets the status of the consent to `AUTHORISED` or `REJECTED`.
	- If `AUTHORISED`, it also sets the accountId on the consent (which is updated via the "paymentService").
1. As above the RCSConsentDecisionApiController redirects the resource owner to the original `oauth2/openid` request but with a consent response JWT.
	- Generates a consent response JWT (RcsService uses the cryptoApiClient - i.e. jwkms).
	- Calls RcsService.sendRCSResponseToAM() which generates a 302 (FOUND) response (I've skipped over the complexity here).
	- Redirects the user to the location header from the response from sendRCSResponseToAM.

## JwkUriApi - jwkUri

`/api/jwk/ (GET)`

Calls through to signingEncryptioneysJwkUri("CURRENT") within jwkms