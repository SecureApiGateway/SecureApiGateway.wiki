The Secure API Gateway (SAPI-G) is an Open Source project initiated by [ForgeRock](https://www.forgerock.com).

The Secure Api Gateway is a toolkit that allows users of the [ForgeRock Identity Platform](https://www.forgerock.com/identity-and-access-management-platform) to quickly build a Secure Banking API that conforms to the [UK Open Banking Standard](https://standards.openbanking.org.uk/). 

The Secure Api Gateway consists of a set of deployable components that use the ForgeRock Identity Platform to protect access to the API. See [Architecture](Architecture) for further information.

The deployable components handle the following functions:

- **Onboarding**: This is the process where an API Client registers in order to use the API. This registration process is completed via the API itself.
- **Mutual Authentication TLS (MATLS)**: This is the process by which both the API Client and API Provider use certificates to identify themselves to each other and assure secure communication when using the APIs.
- **An API Gateway**: This is the enforcement point that uses the ForgeRock Identity Platform to perform authorization for each request.
- **Consent Management**: This handles consent management when Resource Owners give their consent for the API Provider to share information with the API Client.
- **A Remote Consent Server**: This provides the UI for Resource Owners to give their consent to the API Provider to share specific resources with the API Client.
- **A Resource Server**: This is a 'mock bank' that can be deployed to provide a Sandbox environment. API Clients can use this Sandbox environment to develop against the protected APIs in a safe environment, knowing that their testing won't impact real bank accounts.
