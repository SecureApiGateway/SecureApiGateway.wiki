## Deployment Architecture

The deployment architecture of an Open Banking system is shown below:

![Secure Banking Software Toolkit (1)](https://user-images.githubusercontent.com/1516395/160407288-9365e905-47f9-484d-9c21-40a42cb16ad6.jpeg)

The three main elements shown in this deployment architecture diagram are:

### The Blue box
This box represents a Kubernetes cluster running in GCP (Google Cloud Platform), where each component is deployed as containers in Kubernetes pods. This cluster contains the following:
* An instance of [Identity Gateway](https://www.forgerock.com/platform/identity-gateway), which acts as the enforcement point.
* The following components, which are created by the Secure Api Gateway:
    * Configurator
    * Bank Consent UI
    * Remote Consent Service
    * Bank Simulation (connected to MongoDB) 
* The Bank Client

Everything in the blue box is run and owned by you, the customer. You can deploy everything in this box (apart from the Bank Client) using the documentation and resources supplied in the Secure Api Gateway.

See [Components](Components) for further information about these individual components.

### The Green box
This box represents the ForgeRock Identity Platform, which provides the authentication and authorization necessary to protect the secure API.
This can either be [ForgeRock Identity Cloud](https://www.forgerock.com/platform/identity-cloud) or your own deployment of the [Identity Platform](https://www.forgerock.com/identity-and-access-management-platform) using [ForgeOps](https://backstage.forgerock.com/docs/forgeops/7.2/index.html).

The Secure Api Gateway provides the configuration necessary for the ForgeRock Identity Platform.

See [Components](Components) for further information about this configuration.
 
### The Orange box
This box represents the bank's existing backend systems, which hold real banking data. 
For testing purposes, you would not link to the bank's existing systems and instead would use the Bank Simulation component (described above).


## Object Model

The object model showing the relationships between different entities in the Open Banking system is shown below:

![Secure Banking Object Model](https://user-images.githubusercontent.com/1516395/160411459-f136002a-ce9f-49c8-9af5-c53962f5d274.jpeg)

You will notice that this model doesn't use Open Banking terms, for example, it refers to ApiClient objects not TPP objects. This was a deliberate choice because the Secure Api Gateway is about securing an API so we used terms more applicable to that purpose rather than ones specific to Open Banking. 





