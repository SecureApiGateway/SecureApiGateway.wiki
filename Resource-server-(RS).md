The RS is either the [Bank simulator](#Bank-simulator) in a test system or the [Bank client](#Bank-client) in a production Open Banking system.

## Bank simulator
The [secure-api-gateway-ob-uk-rs](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs) repository contains the test RS, including the test bank data in MongoDB.

You need to build a Docker image for the test RS per the [README](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs#readme) in this repository if you are deploying a test system.

### Docker Configuration
| Environment Variable                | Description                                                                               | Example Value                          |
|-------------------------------------|-------------------------------------------------------------------------------------------|----------------------------------------|
| CONSENT_REPO_URI | <p>The base URI of the Consent Repo REST API | When deployed within a k8s cluster, the internal service address for the gateway component can be used. </p><p>For example: `http://ig:80`</p> |
| RS_DISCOVERY_FINANCIAL_ID | The Open Banking Organisation ID of the ASPSP hosting the RS | | 
| SPRING_DATA_MONGODB_* | <p>RS uses mongo as the datastore. Configure the Spring Data MongoDB properties required to connect to your instance</p><p>See https://docs.spring.io/spring-boot/docs/current/reference/html/application-properties.html#appendix.application-properties.data documentation; there are lots of options available with the spring.data.mongodb prefix.</p> | |


## Bank client

[to do]