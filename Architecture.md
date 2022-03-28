# Introduction

The components and deployment locations of an Open Banking system created with the Secure Banking Application is shown in Figure 1 below;

![Secure Banking Software Toolkit (1)](https://user-images.githubusercontent.com/1516395/160407288-9365e905-47f9-484d-9c21-40a42cb16ad6.jpeg)
Figure 1: Deployment Architecture of an Open Banking system.

It can be seen from the architecture that much of the Open Banking system is already implemented by the combination of the Secure Banking Access Toolkit and the ForgeRock Identity Cloud. 

The API owner (aka the bank) will need to deploy some SBAT components into what we call a 'Secure API Cloud'. The SBAT Project team deploy and test SBAT in the Google Cloud Platform, using Google Kubernetes Engine. Each component is deployed as containers in Kubernetes pods. Section X describes these components and their function.

The SBAT is itself a client of the ForgeRock Identity Cloud and uses the cloud platform to provide the authentication and authorization necessary to protect the secure API. 

# Terminology

Because in it's essence the SBAT is about securing an API we chose not to use Open Banking terms directly for some of the entities you will be familiar with. For example we don't have TPP objects in our system, we have ApiClient objects. The names will be more recognisable to those familiar with Identity Management. Below is an object model showing the relationships between different entities in the system;

![Secure Banking Object Model](https://user-images.githubusercontent.com/1516395/160411459-f136002a-ce9f-49c8-9af5-c53962f5d274.jpeg)


# Using the Secure Access Banking Toolkit to Build Open Banking Systems

The SBAT can be used to build both production and developer sandbox Open Banking APIs. The differences in architecture is explained thus;

## Building Production Open Banking Systems
When using the SBAT and a the FIdC to protect APIs that will interact with the bank's back end systems the Bank Simulation component is not deployed, and instead the Bank must implement a Bank Client component, that will communicate securely with the bank's back end systems to implement the API requests. The API that must be implemented at this point is much simpler than the Open Banking API specifications. For example, a request might be as simple as get get the account data for a specific account ID. By the time the Bank Client gets called the SBAT will have dealt with Mutual authentication Transport Layer Security (MaTLS), issuance and checking of access_tokens as part of the OpenId Connect flows mandated by the Open Banking security layer, creation and approval of the resource owner's consent and when the resource access request is finally made, ensuring that consent been given. 






