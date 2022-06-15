The SBAT consists of the following components:
* [ForgeRock Identity Gateway configuration](#ForgeRock-Identity-Gateway-configuration)
* [ForgeRock Identity Platform configuration](#ForgeRock-Identity-Platform-configuration)
* [Remote consent service (RCS)](#Remote-consent-service-RCS)
* [Resource server (RS)](#Resource-server-RS)
* [Configuration service](#Configuration-service)

See [Architecture](Architecture) for further information on how these components interact.

## ForgeRock Identity Gateway configuration

Identity Gateway (IG) acts as the enforcement point for the Open Banking security profile; for both the OAuth 2.0 provider services and Open Banking APIs.

SBAT provides a prebuilt set of [routes](IG-Routes), [ScriptableFilters](IG-ScriptableFilters) and [ScriptableHandlers](IG-ScriptableHandlers) for IG that meet the requirements of the Open Banking specification. It also includes a [test Certificate Authority](Test-Certificate-Authority).

> You can use the [securebanking-openbanking-demo](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-demo) repository to build a Docker image for IG that includes this prebuilt configuration and then deploy it to your Kubernetes cluster.

See [Identity Gateway (IG)](Identity-Gateway) for further information on deploying and configuring this component.

## ForgeRock Identity Platform configuration

SBAT includes a set of configuration items for the ForgeRock Identity Platform (either [ForgeRock Identity Cloud](https://www.forgerock.com/platform/identity-cloud) or your own deployment of the [Identity Platform](https://www.forgerock.com/identity-and-access-management-platform) using [ForgeOps](https://backstage.forgerock.com/docs/forgeops/7.1/index.html)). These configuration items provide the OAuth 2.0/OIDC settings needed to meet the requirements of the Open Banking specification. 

This configuration corresponds to the Configurator component in the [Deployment Architecture](Architecture#Deployment-Architecture) diagram.

> The configuration for the Identity Platform is stored in the [securebanking-openbanking-uk-fidc-initializer](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-fidc-initializer) repository.

See [Configure Identity Platform](Configure-Identity-Platform) for further information on using this configuration.

## Remote consent service (RCS)

SBAT includes a RCS, which provides the complex consent UI and backend for end users to consent to account access and payment requests made by Open Banking TPPs. The RCS consists of a backend API and a sample UI based on the Angular framework.

This service corresponds to the Bank Consent UI and Remote Consent Service components in the [Deployment Architecture](Architecture#Deployment-Architecture) diagram.

> The [securebanking-openbanking-uk-rcs](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-rcs) repository contains the RCS backend source and the [securebanking-ui](https://github.com/SecureBankingAccessToolkit/securebanking-ui) repository contains the RCS UI source.

See [Remote consent service (RCS)](Remote-consent-service-RCS) for further information on deploying this component.

## Resource server (RS)

The RS component is either the [Bank simulation](#Bank-simulation) component in a test system or the [Bank client](#Bank-client) component in a production Open Banking system.

Regardless, the RS facilitates the Open Banking account access and payment flows. See [Open Banking Flows](Open-Banking-Flows) for further information.

### Bank simulation

The Bank Simulation component in the [Deployment Architecture](Architecture#Deployment-Architecture) diagram is for testing purposes only. It is a test Open Banking resource server complete with test bank data in MongoDB, which you can use while you are developing your Open Banking applications. This component supports end-to-end testing of the Open Banking account access and payment flows. See [Testing](Testing) for further information.

> The [securebanking-openbanking-uk-rs](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-rs) repository contains the RS source, including the Bank Simulator.

See [Resource server (RS)](Resource-server-RS) for further information on deploying this component.

In a Production system, you would not deploy this component but instead would implement a [Bank client](#Bank-client) to communicate securely with your backend systems for actioning API requests.

### Bank client

The Bank client component in the [Deployment Architecture](Architecture#Deployment-Architecture) diagram is the resource server used in Production systems to communicate with existing backend systems.

The API that is implemented at this point is much simpler than the Open Banking API specifications. For example, a request might be as simple as GET the account data for a specific account ID. 

By the time the Bank client is called, the SBAT will have dealt with the following:
* Mutual authentication Transport Layer Security (MaTLS).
* Issuance and checking of access_tokens as part of the OIDC flows mandated by the Open Banking security layer.
* Creation and approval of the resource owner's consent.
* Ensuring consent has been given when the resource access request is made.

See [Resource server (RS)](Resource-server-RS) for further information on configuring this component.

## Configuration service

The configuration service is a Spring Config Server that provides configuration to the RS and RCS (backend and UI).

> The [securebanking-spring-config-server](https://github.com/SecureBankingAccessToolkit/securebanking-spring-config-server) repository contains the Spring Config Server source and the [securebanking-openbanking-spring-config](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-spring-config) contains the actual configuration.

See [Spring Config Server](Spring-Config-Server) for further information on using this configuration service.