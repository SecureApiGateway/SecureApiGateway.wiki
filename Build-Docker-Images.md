## Overview
A docker image is an executable package that contains all needs to run a Secure API Gateway application.

Secure API Gateway projects, where needs to build a docker image, provides a `makefile` to facilitate the build process.

Some SAPI-G maven projects takes profit of `dockerfile-maven-plugin` integrating the Docker build process with the Maven build process.

```xml
<plugin>
    <groupId>com.spotify</groupId>
    <artifactId>dockerfile-maven-plugin</artifactId>
    <version>1.4.13</version>
</plugin>
```
### Binaries

| Component                                     | Build type | Repository                                                                                       | Description                                                                                                                       |
|-----------------------------------------------|------------|--------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| Identity Gateway (IG)                         | `docker`   | [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk)         | Identity Gateway routes, configurations and SAPI-G extensions for IG                                                              |                                                                                  |
| Test Facility Bank (RS)                       | `maven`    | [secure-api-gateway-ob-uk-rs](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs)   | A multi-module maven project providing a UK Open Banking Resource Server, including a bank simulator, for the Secure API Gateway. |                                                                                  |
| Remote Consent Server (RCS)                   | `maven`    | [secure-api-gateway-ob-uk-rcs](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rcs) | A multi-module maven project providing a UK Open Banking Remote Consent Service.                                                  |                                                                                  |
| Remote Consent Server User Interface (RCS-UI) | `docker`   | [secure-api-gateway-ob-uk-ui](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-ui)   | The consent UIs for the UK Open Banking edition of the Secure API Gateway project.                                                |                                                                                  |

### Build

**Prerequisites**
- JDK 14 or higher (The ForgeRock development team use OpenJDK 14)
- Maven 3.6
- Docker commands for non maven projects such as RCS-UI
- Support to run `makefile`


### Build Images

**Maven projects**
- Test facility Bank (RS) [`secure-api-gateway-ob-uk-rs`](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs)
- Remote Consent Server (RCS) [`secure-api-gateway-ob-uk-rcs`](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rcs)

```shell
make docker [ tag=tag-value ]
```
> Internal defaults: `tag`=latest

**Docker projects**
- Identity Gateway (IG) [`secure-api-gateway-ob-uk`](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk)
```shell
make docker [ tag=tag-value env=[prod|developer] ]
```
> Internal defaults: `tag`=latest, `env`=prod

- Remote Consent Server User Interface (RCS-UI) [`secure-api-gateway-ob-uk-ui`](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-ui)
```shell
make docker shouldBePushed=false [ tag=tag-value ] 
```
> Internal defaults `tag`=latest, `shouldBePushed`=true
