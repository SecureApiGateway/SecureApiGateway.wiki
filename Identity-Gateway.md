You can use the [securebanking-openbanking-uk-gateway](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-gateway) repository to build a Docker image for IG and then deploy it to your Kubernetes cluster in GCP. This is the same GCP namespace that you will deploy the SBAT to. Once built, this Docker image will include the prebuilt [routes](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-Routes), [ScriptableFilters](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-Scripts#ScriptableFilters) and [ScriptableHandlers](https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/wiki/IG-Scripts#ScriptableHandlers).

This repository uses the same principles to deploy IG as the [ForgeOps CDK](https://backstage.forgerock.com/docs/forgeops/7.2/cdk/overview.html).

Steps involved:

1. [Clone the Open Banking uk gateway repo](Clone-the-Open-Banking-uk-gateway-repo)
2. [Build the IG Docker image](Build-the-IG-Docker-image)
3. [Deploy IG Docker Image to Kubernetes](Deploy-IG-Docker-Image-to-Kubernetes)
4. [Configure IG](Configure-IG)
5. [Define IG Environment Variables](Define-IG-Environment-Variables)
