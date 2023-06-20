The Secure API Gateway (SAPI-G) consists of the following components:
* [ForgeRock Identity Gateway configuration](#ForgeRock-Identity-Gateway-configuration)
* [ForgeRock Identity Cloud configuration](#ForgeRock-Identity-Cloud-configuration)
* [Remote consent service (RCS)](#Remote-consent-service-RCS)
* [Resource server (RS)](#Resource-server-RS)

See [Architecture](Architecture) for further information on how these components interact.

## ForgeRock Identity Gateway configuration

Identity Gateway (IG) acts as the enforcement point for the Open Banking security profile; for both the OAuth 2.0 provider services and Open Banking APIs.

SAPI-G provides a prebuilt set of [routes](IG-Routes), [ScriptableFilters](IG-Scripts/#ScriptableFilters), [ScriptableHandlers](IG-Scripts/#ScriptableHandlers) and [Java Extensions](IG-Extensions-Java-Module) for IG that meet the requirements of the Open Banking specification. It also includes a [test Certificate Authority](Test-Certificate-Authority).

## ForgeRock Identity Cloud configuration

SAPI-G includes a set of configuration items for [ForgeRock Identity Cloud](https://www.forgerock.com/platform/identity-cloud) (or your own deployment of the [Identity Platform](https://www.forgerock.com/identity-and-access-management-platform) using [ForgeOps](https://backstage.forgerock.com/docs/forgeops/7.3/index.html)). These configuration items provide the OAuth 2.0/OIDC settings needed to meet the requirements of the Open Banking specification. 

This configuration corresponds to the Configurator component in the [Deployment Architecture](Architecture#Deployment-Architecture) diagram.

## Remote consent service (RCS)

SAPI-G includes a RCS, which provides the complex consent UI and backend for end users to consent to account access and payment requests made by Open Banking TPPs. The RCS consists of a backend API and a sample UI based on the Angular framework.

This service corresponds to the Bank Consent UI and Remote Consent Service components in the [Deployment Architecture](Architecture#Deployment-Architecture) diagram.

## Resource server (RS)

The RS component is either the [Bank simulation](#Bank-simulation) component in a test system or the [Bank client](#Bank-client) component in a production Open Banking system.

Regardless, the RS facilitates Open Banking account access and payment flows. See [Open Banking Flows](Open-Banking-Flows) for further information.

### Bank simulation

SAPI-G includes a test Open Banking RS complete with test bank data in MongoDB, which you can use while you are developing your Open Banking applications. This component supports end-to-end testing of the Open Banking account access and payment flows. See [Testing](Testing) for further information.

This RS is for testing purposes only. In a Production system, you would not deploy this component but instead would implement a [Bank client](#Bank-client) to communicate securely with your backend systems for actioning API requests.

This test RS corresponds to the Bank Simulation component in the [Deployment Architecture](Architecture#Deployment-Architecture) diagram. 

### Bank client

The Bank client component in the [Deployment Architecture](Architecture#Deployment-Architecture) diagram is the resource server used in Production systems to communicate with existing backend systems.

The API that is implemented at this point is much simpler than the Open Banking API specifications. For example, a request might be as simple as GET the account data for a specific account ID. 

By the time the Bank client is called, SAPI-G will have dealt with the following:
* Mutual authentication Transport Layer Security (MaTLS).
* Issuance and checking of access_tokens as part of the OIDC flows mandated by the Open Banking security layer.
* Creation and approval of the resource owner's consent.
* Ensuring consent has been given when the resource access request is made.
