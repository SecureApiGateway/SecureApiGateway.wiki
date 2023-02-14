## Open Banking Certificates
The toolkit provides support for certificates that have been issued by the Open Banking Implementation Entity (OBIE) as well as certificates issued by the internal test CA, which doesn't have any external dependencies. See [Certificates and Trusted CA Certificates](https://github.com/SecureApiGateway/SecureApiGateway/wiki/Certificates-and-Trusted-CA-Certificates) for further information on Open Banking certificates.

See [Using the test CA](https://github.com/SecureApiGateway/SecureApiGateway/wiki/Using-the-test-CA) for details on how to use the test CA.

## Open Banking Flows
A Postman collection is provided for end-to-end testing of the following Open Banking flows:
- OIDC dynamic client registration
- Account access
- Domestic payment

Two versions of the collection are provided: one is for use with certificates issued by the OBIE and one is for use with certificates issued by the internal test CA.

## PSU (End User) Test Data
In order to authorise consents, a TPP needs to be able to login as a PSU (End User).
Below are the details of a test user:

Username: psu4test

Password: 0penBanking!

Valid DebtorAccount: `{"SchemeName":"UK.OBIE.SortCodeAccountNumber","Identification":"01233243245676","Name":"psu4test"}`

## VRP periodic limit Tests simulation

See [VRP periodic limits test simulation](Vrp-periodic-limits-test-simulation.md)
