This umbrella chart contains a list of third-party charts that are optional to SAPI-G. At the time of writing, only [External Secrets](https://external-secrets.io) are listed within the charts. 

We are using External Secrets to create some of the secrets within the cluster. The values of the secrets are stored in Google Secrets Manager (GSM). The umbrella chart will install a version of [secure-api-gateway-releases-helpers](https://github.com/SecureApiGateway/secure-api-gateway-releases-helpers/tree/master/external-secrets-gsm), which contains a number of templates for taking the values from GSM to the cluster with the expected naming conventions. 

To install the SAPI-G release helpers chart, run the following command:

```
helm upgrade [DEPLOYMENTNAME] forgerock-helm/secure-api-gateway-helpers --version [PACKAGE_VERSION] --namespace [NAMESPACE] -f ./[REPOFORDEPLOYMENT]/values.yaml --install --wait
```
Where the options are:

| Key               | Description                                                                       | Example                            |
|-------------------|-----------------------------------------------------------------------------------|------------------------------------|
| DEPLOYMENTNAME    | Helm name for the deployment, must be unique                                      | secure-api-gateway-helpers-v1      |
| PACKAGE_VERSION   | Version of the Charts to install                                                  | 1.0.0                              |
| NAMESPACE         | Namespace to deploy to                                                            | v1                                 |
| REPOFORDEPLOYMENT | Location of the deployment `values.yaml` file containing the deployment overrides | ../secure-api-gateway-overrides/v1 |