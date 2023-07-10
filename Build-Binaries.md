## Overview
A binary represents a Java library used as dependency by SAPI-G service components or can be a Java Application himself.

### Binaries

| Component                                     | Type                  | Repository                                                                                             | Description                                                                                                                       |
|-----------------------------------------------|-----------------------|--------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| Maven parent                                  | Java                  | [secure-api-gateway-parent](https://github.com/SecureApiGateway/secure-api-gateway-parent)             | Maven project object model file (POM file) for use by all ForgeRock Java Secure API Gateway projects.                             |
| Common Java Library                           | Java                  | [secure-api-gateway-ob-uk-common](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-common) | Maven modules used by two or more Secure API Gateway UK projects                                                                  |                                                                                  |
| Identity Gateway (IG)                         | Java                  | [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk)               | Identity Gateway routes, configurations and SAPI-G extensions for IG                                                              |                                                                                  |
| Test Facility Bank (RS)                       | Java                  | [secure-api-gateway-ob-uk-rs](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs)         | A multi-module maven project providing a UK Open Banking Resource Server, including a bank simulator, for the Secure API Gateway. |                                                                                  |
| Remote Consent Server (RCS)                   | Java                  | [secure-api-gateway-ob-uk-rcs](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rcs)       | A multi-module maven project providing a UK Open Banking Remote Consent Service.                                                  |                                                                                  |

### Build

**Prerequisites**
- JDK 14 or higher (The ForgeRock development team use OpenJDK 14)
- Maven 3.6

**Build Java artifacts**
```shell
mvn clean install
```