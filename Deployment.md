Deployment covers the following components:
* [Identity Gateway (IG)](Identity-Gateway)
* [Identity Platform](Identity-Platform)
* [Remote consent service (RCS)](Remote-consent-service-RCS)
* [Resource server (RS)](Resource-server-RS)
* [Spring Config Server](Spring-Config-Server)
* [Certificates and Trusted CA Certificates](Certificates-and-Trusted-CA-Certificates)

## Prerequisites

* You have Java 11 installed.
* You have set the JAVA_HOME environment variable to point to your Java 11 install.
* Your local environment is configured for building and deploying Docker images including software such as [Docker Desktop](https://www.docker.com/products/docker-desktop/) and [Skaffold](https://skaffold.dev/). You should follow the [Third-Party Software](https://backstage.forgerock.com/docs/forgeops/7.1/cdk/cloud/setup/gke/sw.html) requirements stated for ForgeOps to get your environment set up correctly.
* You have a Google Cloud Project ready to use for SBAT.

