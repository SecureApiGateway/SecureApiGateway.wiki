Unlike the [Cluster Deployment](Cluster-Deployment), each version of SAPI-G needs the following software installed.

ForgeRock have provided an [umbrella chart](https://helm.sh/docs/howto/charts_tips_and_tricks/#complex-charts-with-many-dependencies) so that the software can easily be installed via [Helm](https://helm.sh/). The chart for this can be found [here](https://github.com/SecureApiGateway/secure-api-gateway-releases/tree/master/third-party). 

**NOTE**: The [artifacts](Artifacts) repository or files must be set up before proceeding with this step. 

To install the third-party charts for SAPI-G, run the following command:

```
Helm upgrade [DEPLOYMENTNAME] forgerock-helm/third-party --version [PACKAGE_VERSION] --namespace [NAMESPACE] -f ./[REPOFORDEPLOYMENT]/values.yaml --install --wait
```

Where the values are:

<table>
  <tr>
   <td>

<strong>Key</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>DEPLOYMENTNAME
   </td>
   <td>Helm name for the deployment, must be unique
   </td>
   <td>secure-api-gateway-helpers-v1
   </td>
  </tr>
  <tr>
   <td>PACKAGE_VERSION
   </td>
   <td>Version of the Charts to install
   </td>
   <td>1.0.0
   </td>
  </tr>
  <tr>
   <td>NAMESPACE
   </td>
   <td>Namespace to deploy to
   </td>
   <td>v1
   </td>
  </tr>
  <tr>
   <td>REPOFORDEPLOYMENT
   </td>
   <td>Location of the deployment `values.yaml` file containing the deployment overrides
   </td>
   <td>../secure-api-gateway-overrides/v1
   </td>
  </tr>
</table>


**NOTE**: The `DEPLOYMENTNAME` will be prefixed onto the Charts name, and therefore cannot exceed the recommended 67 characters in length. For example, if the `DEPLOYMENTNAME` is secure-api-gateway-v1, the MongoDB deployment name will be `secure-api-gateway-v1-mongodb`.
