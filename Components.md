The SBAT consists of the following components:
* [ForgeRock Identity Gateway configuration](#ForgeRock-Identity-Gateway-configuration)
* [ForgeRock Identity Platform configuration](#ForgeRock-Identity-Platform-configuration)
* Remote consent UI and backend
* Mock resource server
* Configuration service
* Deployment framework

See [Architecture](Architecture) for further information on how these components interact.

## ForgeRock Identity Gateway configuration

Identity Gateway (IG) acts as the enforcement point for the Open Banking security profile; for both the OAuth 2.0 provider services and Open Banking APIs.

SBAT provides a prebuilt set of [routes](IG-Routes), [scripts](IG-Scripts) and [filters](IG-Filters) for IG that meet the requirements of the Open Banking specification. It also includes a [test Certificate Authority](Test-Certificate-Authority).

You can use the [securebanking-openbanking-demo](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-demo) repository to build a Docker image for IG that includes this prebuilt configuration and then deploy it to your Kubernetes cluster.

See [Deploy IG](Deploy-IG) for further information.

## ForgeRock Identity Platform configuration

SBAT includes a set of configuration items for the ForgeRock Identity Platform (either [ForgeRock Identity Cloud](https://www.forgerock.com/platform/identity-cloud) or your own deployment of the [Identity Platform](https://www.forgerock.com/identity-and-access-management-platform) using [ForgeOps](https://backstage.forgerock.com/docs/forgeops/7.1/index.html)). These configuration items provide the OAuth 2.0/OIDC settings needed to meet the requirements of the Open Banking specification. 

This configuration corresponds to the Configurator in the [Deployment Architecture](Architecture#Deployment-Architecture) diagram.

The configuration for the Identity Platform is stored in the [securebanking-openbanking-uk-fidc-initializer](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-fidc-initializer) repository.

This configuration consists of a set of JSON files that can be pushed into your environment using REST. You can either use the Docker file in this repository to build the initialiser (which will push these configuration changes to your environment) or you can manually apply the configuration yourself.

See [Configure Identity Platform](Configure-Identity-Platform) for further information.

## Remote consent UI and backend

SBAT includes a remote consent service, which provides the complex consent UI and backend for end users to consent to account access and payment requests made by Open Banking TPPs. The remote consent service consists of a backend API and a sample UI based on the Angular framework.

See [Remote consent UI and backend](Remote-consent-UI-and-backend) for further information.

## Mock resource server

The mock resource server acts as a test Open Banking resource server complete with mock bank data. This supports end-to-end testing of the Open Banking account access and payment flows.

See [Mock resource server](Mock-resource-server) for further information.

## Configuration service

The configuration service holds the configuration options for the remote connector service and mock resource server.

See [Configuration service](Configuration-service) for further information.

## Deployment framework

To do

See [Deployment framework](Deployment-framework) for further information.
