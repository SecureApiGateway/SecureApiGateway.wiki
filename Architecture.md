## Deployment Architecture

The deployment architecture of an Open Banking system is shown below:

![Secure Banking Software Toolkit (1)](https://user-images.githubusercontent.com/1516395/160407288-9365e905-47f9-484d-9c21-40a42cb16ad6.jpeg)

The three main elements shown in this deployment architecture diagram are:

### The Blue space
This space represents a Kubernetes cluster running in GCP (Google Cloud Platform), where each component is deployed as containers in Kubernetes pods. This cluster contains the following:
* An instance of [Identity Gateway](https://www.forgerock.com/platform/identity-gateway), which acts as the enforcement point.
* The following components, which are created by the SBAT:
    * Configurator
    * Bank Consent/Login UIs
    * Remote Consent Service
    * Bank Simulation (connected to MongoDB) - this component is for testing purposes only; MongoDB contains test data for you to use while you are developing your Open Banking applications. In a Production system, you would not deploy this component but instead would implement a Bank Client to communicate securely with your backend systems for actioning API requests.
* The Bank Client - this client is needed in Production systems to communicate with existing backend systems. The API that is implemented at this point is much simpler than the Open Banking API specifications. For example, a request might be as simple as GET the account data for a specific account ID. By the time the Bank Client gets called, the SBAT will have dealt with Mutual authentication Transport Layer Security (MaTLS); issuance and checking of access_tokens as part of the OIDC flows mandated by the Open Banking security layer; creation and approval of the resource owner's consent; ensuring that consent has been given when the resource access request is made. 

Everything in the blue space is run and owned by you, the customer. You can deploy everything in this space (apart from the Bank Client) using the documentation and resources supplied in the SBAT.

See [Components](Components) for further information about these individual components.

### The Green space
This space represents the ForgeRock Identity Platform, which provides the authentication and authorization necessary to protect the secure API.
This can either be [ForgeRock Identity Cloud](https://www.forgerock.com/platform/identity-cloud) or your own deployment of the [Identity Platform](https://www.forgerock.com/identity-and-access-management-platform) using [ForgeOps](https://backstage.forgerock.com/docs/forgeops/7.1/index.html).

The SBAT provides the configuration necessary for the ForgeRock Identity Platform.

See [Components](Components) for further information about this configuration.
 
### The Orange space
This space represents the bank's existing backend systems, which hold real banking data. 
For testing purposes, you would not link to the bank's existing systems and instead would use the Bank Simulation component (described above).


## Object Model

The object model showing the relationships between different entities in the Open Banking system is shown below:

![Secure Banking Object Model](https://user-images.githubusercontent.com/1516395/160411459-f136002a-ce9f-49c8-9af5-c53962f5d274.jpeg)

You will notice that this model doesn't use Open Banking terms, for example, it refers to ApiClient objects not TPP objects. This was a deliberate choice because the SBAT is about securing an API so we used terms more applicable to that purpose rather than ones specific to Open Banking. 





