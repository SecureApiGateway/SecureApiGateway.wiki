# Components
The Secure Banking Access Toolkit (SBAT) includes the following components:
- Identity Gateway
- Configuration for Identity Cloud or Platform
- Remote consent UI and backend
- Mock resource server
- Configuration service
- Deployment framework
## Identity Gateway
Identity Gateway acts as the enforcement point for the Open Banking security profile, both for the OAuth2 provider services and for the Open Banking APIs.
SBAT provides a set of routes and other configuration for Identity Gateway, prebuilt according to the requirements of the Open Banking specification.
## Configuration for ForgeRock platform
SBAT includes a set of configuration artifacts for ForgeRock Identity Cloud, which provide the OAuth2/OIDC settings to meet the requirements of the Open Banking specification. This configuration is a set of JSON files which may be pushed into a customer Identity Cloud tenant via REST.
This configuration may also be used with a customer deployment of the ForgeRock platform: the configuration has been qualified with the ForgeRock Platform deployment pattern, but may be adapted for any customer specific deployment.
## Remote consent UI and backend
SBAT includes a remote consent service, which provides the complex consent UI and backend for end users to consent to account access and payment requests made by Open Banking TPPs. The service comprises a backend API together with a sample UI based on the Angular framework.
## Mock resource server
This acts as a test Open Banking resource server with mock bank data, to support testing of end to end Open Banking account access and payment flows.
## Configuration service
This service holds the configuration options for the remote connector service and mock resource server.
