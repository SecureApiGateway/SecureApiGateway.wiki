## Open Banking Certificates
SAPI-G provides support for certificates that have been issued by the Open Banking Implementation Entity (OBIE) as well as certificates issued by the internal test CA, which doesn't have any external dependencies. See [Certificates and Trusted CA Certificates](Certificates-and-Trusted-CA-Certificates) and [Secrets and Certificates](Secrets-and-Certificates) for further information on Open Banking certificates.

See [Use the Test CA](Use-the-test-CA) for details on how to use the test CA.

## Open Banking Flows
A Postman collection is provided for end-to-end testing of Open Banking flows, including:
- OIDC dynamic client registration
- Account access
- Domestic payment

You can find the Postman collection here: [https://postman.ob-sandbox-v1.forgerock.financial](https://postman.ob-sandbox-v1.forgerock.financial/)

## PSU (End User) Test Data
In order to authorise consents, a TPP needs to be able to log in as a PSU (End User).

Below are the details of a test user you can use:

* **Username**: psu4test
* **Password**: 0penBanking!
* **Valid DebtorAccount**: `{"SchemeName":"UK.OBIE.SortCodeAccountNumber","Identification":"01233243245676","Name":"psu4test"}`

See [Create Test Facility Bank Users and Data](Create-Test-Facility-Bank-Users-and-Data) for details on creating additional test users and data.

## VRP Periodic Limit Tests

You can simulate payment breaches as outlined in [VRP periodic limits test simulation](Vrp-periodic-limits-test-simulation).

## Event Notification messages

The [Event Notification API Profile](https://openbankinguk.github.io/read-write-api-site3/v3.1.11/profiles/event-notification-api-profile.html) describes the flows and common functionality to allow a TPP to receive event notifications.

Since SAPI-G is not allowed to simulate a real bank events to generate event messages.
SAPI-G provides support to push event messages for test purposes, so that the api Client (TPP) is able to push events
to request common functionalities provided by event notifications API.

See [Create Test Facility Bank Event Notification messages](Create-Test-Facility-Bank-Event-Notification-Messages-Data)