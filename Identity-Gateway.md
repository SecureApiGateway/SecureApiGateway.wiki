You can use the [secure-api-gateway-ob-uk](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk) repository to build a Docker image for IG and then deploy it to your Kubernetes cluster in GCP. This is the same GCP namespace that you will deploy SAPI-G to. Once built, this Docker image will include the prebuilt [routes](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Routes), [ScriptableFilters](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#ScriptableFilters) and [ScriptableHandlers](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-Scripts#ScriptableHandlers).

This repository uses the same principles to deploy IG as the [ForgeOps CDK](https://backstage.forgerock.com/docs/forgeops/7.3/cdk/overview.html).

Steps involved:

1. [Configure IG](Configure-IG)
2. [Configure Open Banking ASPSP Secrets](Configuring-Open-Banking-ASPSP-secrets)
