Unlike the [Cluster Deployment](Cluster-Deployment), each version of SAPI-G needs these third-party components installed.

ForgeRock have provided an umbrella chart so that these third-party components can easily be installed via Helm. The chart and readme for this can be found [here](https://github.com/SecureApiGateway/secure-api-gateway-releases/tree/master/third-party). 

> **NOTE**: The [artifacts](Artifacts) repository or files must be set up before proceeding with this step. 

To install the third-party charts for SAPI-G, run the following command:

```
Helm upgrade [DEPLOYMENTNAME] forgerock-helm/third-party --version [PACKAGE_VERSION] --namespace [NAMESPACE] -f ./[REPOFORDEPLOYMENT]/values.yaml --install --wait
```

Where the options are:
 Key               | Description                                                                     | Example                            
-------------------|---------------------------------------------------------------------------------|------------------------------------
 DEPLOYMENTNAME    | Helm name for the deployment, must be unique                                    | secure-api-gateway-helpers-v1      
 PACKAGE_VERSION   | Version of the Charts to install                                                | 1.0.0                              
 NAMESPACE         | Namespace to deploy to                                                          | v1                                 
 REPOFORDEPLOYMENT | Location of the deployment `values.yaml` file containing the deployment overrides | ../secure-api-gateway-overrides/v1 


> **NOTE**: The `DEPLOYMENTNAME` will be prefixed onto the Charts name, and therefore cannot exceed the recommended 67 characters in length. For example, if the `DEPLOYMENTNAME` is secure-api-gateway-v1, the MongoDB deployment name will be `secure-api-gateway-v1-mongodb`.
