# Why the Secure Banking Access Toolkit?

Our aim is to provide a toolkit that customers of the [ForgeRock Identity Cloud (FIdC)](https://www.forgerock.com/platform/identity-cloud) can use to quickly build a Secure Banking API that conforms to the [UK Open Banking Standard](https://standards.openbanking.org.uk/). It is currently aimed at financial institutions, who can use the toolkit as a basis for building a production open banking system. It can also be deployed as is (albeit with some configuration) to provide an out of the box Open Banking Test Facility, which clients of the Financial Institutions can use to develop their Open Banking applications against before going into production.

## What about other flavours of Open Banking?
The Secure Banking specifications have been created by the [Open Banking Implementation Entity](https://www.openbanking.org.uk/)(Open Banking Implementation Entity and is UK specific. In time we aim to develop the toolkit in such a way that they provide a core set of tools that can be used to protect any API using the security profiles adopted by the Open Banking specifications. This will allow the toolkit to be used to protect many flavours of Banking and other industry data access APIs such as the Berlin Group specifications, the Consumer Data Right (CDR) apis etc.


# What is the Secure Banking Access Toolkit?
The Secure Banking Access Toolkit (SBAT) is an Open Source project initiated by [ForgeRock](https://forgerock.com). It is currently in development. It comprises of a set of deployable components that that will use a subscription to the ForgeRock Identity Cloud to protect access to an API. The components will handle;

- Onboarding. This is the process where by a client wishing to use the API can use the API itself to register in order to be able to use the API.
- Mutual Authentication TLS (MATLS) - This is the process by which both the client and the provider of the APIs use certificates to identify themselves to the other party and to assure secure communication when using the APIs
- An API gateway - An enforcement point that uses the Identity Cloud to perform authorization for each request.
- Consent Management - Resource owners must give their consent for the API provider to share information with the API client. The toolkit handles consent management.
- A Remote Consent Server - provides a UI via which a resource owner can give consent to the API provider to share specific resources with the API client.
- A Resource Server - A 'mock bank' that can be deployed in order to provied a 'sandbox' environment that allows API clients to develop against the protected APIs in a safe environment, i.e. no need to have real acccounts with a bank with real balances!

