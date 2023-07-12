## Overview
A binary represents a Java library used as a dependency by SAPI-G components or it can be a Java Application itself.

## Binaries

| Component                                     | Type                  | Repository                                                                                             | Description                                                                                                                       |
|-----------------------------------------------|-----------------------|--------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| Maven parent                                  | Java                  | [secure-api-gateway-parent](https://github.com/SecureApiGateway/secure-api-gateway-parent)             | Maven Project Object Model (POM) file for use by all ForgeRock Java SAPI-G projects.                             |
| Common Java Library                           | Java                  | [secure-api-gateway-ob-uk-common](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-common) | Maven modules used by two or more SAPI-G projects.                                                                 |                                                                                  |
| Identity Gateway (IG)                         | Java                  | [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk)               | Identity Gateway routes, configurations and SAPI-G extensions for IG.                                                           |                                                                                  |
| Test Facility Bank (RS)                       | Java                  | [secure-api-gateway-ob-uk-rs](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs)         | A multi-module Maven project providing a UK Open Banking Resource Server, including a bank simulator, for SAPI-G. |                                                                                  |
| Remote Consent Server (RCS)                   | Java                  | [secure-api-gateway-ob-uk-rcs](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rcs)       | A multi-module Maven project providing a UK Open Banking Remote Consent Service.                                                  |                                                                                  |

## Build

**Prerequisites**
- JDK 14 or higher (The ForgeRock development team uses OpenJDK 14)
- Maven 3.6

**Build Java artifacts**
```shell
mvn clean install
```