Within the [secure-api-gateway-releases](https://github.com/SecureApiGateway/secure-api-gateway-releases) repository, you will find the Kustomize objects and Helm umbrella charts for deploying a version of SAPI-G. However, they have purposefully been designed to be general and they contain no deployment-specific information to allow multiple customers to take these files, and apply their own individual overlays on top. 

This can be done via an additional repository or local files; an example of the directory is as follows;

```
v1
  id-cloud-config
    cloud config objects
  kustomize
    Overlay
      [VERSION] 7.2.0
        Kustomize Objects
  Values.yaml
v2
  id-cloud-config
    cloud config objects
  kustomize
    Overlay
      [VERSION] 7.2.0
        Kustomize Objects
  Values.yaml
```

## Identity Cloud Configuration

The id-cloud-config folder contains the full Identity Cloud configuration, which already has the SAPI-G configuration applied per [Apply the SAPI-G Configuration](https://github.com/SecureApiGateway/SecureApiGateway/wiki/Apply-the-SAPI-G-configuration).

## Kustomize

The Kustomize files contain the following:

* ca.crt
* configmap.yaml

<table>
  <tr>
   <td>
<strong>Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>BASE_FQDN
   </td>
   <td>The fully qualified domain name created in the DNS section
   </td>
   <td>ob.domain
   </td>
  </tr>
  <tr>
   <td>IG_FQDN
   </td>
   <td>The fully qualified domain name created to access IG
   </td>
   <td>sapig.ob.domain
   </td>
  </tr>
  <tr>
   <td>MTLS_FQDN
   </td>
   <td>The fully qualified domain name created for accessing mutual TLS authentication
   </td>
   <td>mtls.sapig.ob.domain
   </td>
  </tr>
  <tr>
   <td>IDENTITY_PLATFORM_FQDN
   </td>
   <td>The fully qualified domain name created for accessing the Identity Cloud
   </td>
   <td>openam.forgeblocks.com
   </td>
  </tr>
  <tr>
   <td>USER_OBJECT
   </td>
   <td>Identify Data Manager - format is realm in use + _user 
   </td>
   <td>alpha_user
   </td>
  </tr>
  <tr>
   <td>IG_OB_ASPSP_SIGNING_KID
   </td>
   <td>Open Banking directory ASPSP signing Key ID (OB Seal)
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>AM_REALM
   </td>
   <td>The realm being used, typically the alpha realm
   </td>
   <td>alpha
   </td>
  </tr>
  <tr>
   <td>CERT_ISSUER
   </td>
   <td>
   </td>
   <td>null-issuer
   </td>
  </tr>
  <tr>
   <td>OB_ASPSP_ORG_ID
   </td>
   <td>Open Banking directory ASPSP organisation ID
   </td>
   <td>
   </td>
  </tr>
</table>




* kustomization.yaml

<table>
  <tr>
   <td>
<strong>Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>namespace
   </td>
   <td>What namespace to deploy to within the Kubernetes cluster
   </td>
   <td>ob
   </td>
  </tr>
  <tr>
   <td>commonLabels.app.kubernetes.io/name
   </td>
   <td>What name label to apply during deployment
   </td>
   <td>forgerock
   </td>
  </tr>
  <tr>
   <td>resources
   </td>
   <td>The location of the base Kustomize files. The ref will need to be amended to reflect the version of SAPI-G being installed
   </td>
   <td>https://github.com/SecureApiGateway/secure-api-gateway-releases/kustomize/overlay/7.2.0/defaults?ref=v1.0.0
   </td>
  </tr>
  <tr>
   <td>patchesStrategicMerge
   </td>
   <td>How to apply the changes to the base files
   </td>
   <td>  - configmap.yaml
<p>
  - secret.yaml
   </td>
  </tr>
  <tr>
   <td>secretGenerator.name
   </td>
   <td>The name of the secret to create within the Kubernetes cluster
   </td>
   <td>obri-ca
   </td>
  </tr>
  <tr>
   <td>secretGenerator.files
   </td>
   <td>The file to use for the value of the secret
   </td>
   <td>ca.crt
   </td>
  </tr>
  <tr>
   <td>generatorOptions.disableNameSuffixHash
   </td>
   <td>We don’t want to add a name suffix hash to the secret being created as we want it to be called obri-ca
   </td>
   <td>true
   </td>
  </tr>
</table>


* secret.yaml

<table>
  <tr>
   <td>
<strong>Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>apiVersion
   </td>
   <td>The API version to use
   </td>
   <td>v1
   </td>
  </tr>
  <tr>
   <td>kind
   </td>
   <td>The type of object that is being created
   </td>
   <td>Secret
   </td>
  </tr>
  <tr>
   <td>metadata.name
   </td>
   <td>The name of the secret to create in the cluster, must be openig-secrets-env
   </td>
   <td>openig-secrets-env
   </td>
  </tr>
  <tr>
   <td>type
   </td>
   <td>The type of secret being created
   </td>
   <td>Opaque
   </td>
  </tr>
  <tr>
   <td>data.IG_OB_ASPSP_SIGNING_KEYSTORE_KEYPASS
   </td>
   <td>The keypass for the key in the Java keystore mounted into the IG Docker container used for Open Banking signing purposes
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>data.IG_OB_ASPSP_SIGNING_KEYSTORE_STOREPASS
   </td>
   <td>The storepass for the Java  keystore mounted into the IG Docker container used for Open Banking signing purposes
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>data.IG_METRICS_USERNAME
   </td>
   <td>Specifies the username that is allowed to access the IG metrics endpoint
<p>
Deployments should generate a strong username and password combination for this
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>data.IG_METRICS_PASSWORD
   </td>
   <td>Password for the above username
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>data.IG_TRUSTSTORE_PASSWORD
   </td>
   <td>Password for the Java keystore configured as the truststore for IG
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>data.IG_TEST_DIRECTORY_CA_KEYSTORE_STOREPASS
   </td>
   <td>Keystore store password. Matches the -storepass arg supplied to keytool
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>data.IG_TEST_DIRECTORY_CA_KEYSTORE_KEYPASS
   </td>
   <td>Keystore key password. Matches the -keypass arg supplied to keytool
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>data.IG_TEST_DIRECTORY_SIGNING_KEYSTORE_STOREPASS
   </td>
   <td>Keystore store password. Matches the -storepass arg supplied to keytool
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>data.IG_TEST_DIRECTORY_SIGNING_KEYSTORE_KEYPASS
   </td>
   <td>Keystore key password. Matches the -keypass arg supplied to keytool
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>data.IG_CLIENT_ID
   </td>
   <td>Username for the client account created 
<p>
Value must match what has been entered to the Identity Cloud environment variable
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>data.IG_CLIENT_SECRET
   </td>
   <td>ig-client OAuth2 client's password to match the account created above
<p>
Value must match what has been entered to the Identity Cloud environment variable
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>data.IG_IDM_USER
   </td>
   <td>User for ROPC with ig-client OAuth2 client

<p>
Value must match what has been entered to the Identity Cloud environment variable
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>data.IG_IDM_PASSWORD
   </td>
   <td>service_account.ig OAuth2 client's password for the account created above
<p>
Value must match what has been entered to the Identity Cloud environment variable
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>data.IG_AGENT_ID
   </td>
   <td>Username for the agent account created
<p>
Value must match what has been entered to the Identity Cloud environment variable
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>data.IG_AGENT_PASSWORD
   </td>
   <td>ig-agent Identity Gateway Agent's password for the account created above
<p>
Value must match what has been entered to the Identity Cloud environment variable
   </td>
   <td>N/A
   </td>
  </tr>
</table>

* values.yaml

This is where we provide additional values for the Helm deployment. The values within this file will override any previous values from the umbrella charts. 


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>Mongodb.auth.enabled
   </td>
   <td>Use strict MongoDB auth requirements
   </td>
   <td>false
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.serviceAccount
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>default
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.name
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>initializer-secret
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.version
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>v1
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.fr_platform.type
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>Identity Cloud
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.openBankingCert.secretName
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>obwac
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.openBankingCert.certPrefix
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>v1-ob-wac
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.externalCert.projectId
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>sbat-dev
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.externalCert.secretName
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>sbat-dev
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.externalCert.certPrefix
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>v1-ob-sandbox
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.ig.truststore.secretName
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>ig-truststore-pem
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.ig.truststore.fileName
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>ig-truststore.pem
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.ig.truststore.googleSecretName
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>am-oauth2-ca-certs
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.ig.ob.signingKey.secretName
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>ig-ob-signing-key
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.ig.ob.signingKey.fileName
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>ig-ob-signing-key.p12
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.ig.ob.signingKey.googleSecretName
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>v1-ig-ob-signing-key
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.ig.testTrustedDirectory.secretName
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>test-trusted-dir-keystore
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.ig.testTrustedDirectory.fileName
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>test-trusted-dir-keystore.p12
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.ig.testTrustedDirectory.googleSecretName
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>test-trusted-dir-keystore
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.rcs.signing.certPrefix
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>v1-rcs-signing
   </td>
  </tr>
  <tr>
   <td>external-secrets-gsm.rcs.signing.secretName
   </td>
   <td>Optional: Only populate if using External Secrets
   </td>
   <td>v1-rcs-signing
   </td>
  </tr>
  <tr>
   <td>remote-consent-service.deployment.image.repo
   </td>
   <td>The container registry for the Docker image
   </td>
   <td>eu.gcr.io/[COMPANY_NAME]/securebanking/rCs
   </td>
  </tr>
  <tr>
   <td>test-facility-bank.deployment.image.repo
   </td>
   <td>The container registry for the Docker image
   </td>
   <td>eu.gcr.io/[COMPANY_NAME]/securebanking/rs
   </td>
  </tr>
  <tr>
   <td>test-facility-bank.mongodb.host
   </td>
   <td>The workflow name for MongoDB
   </td>
   <td>ob-sandbox-v1-mongodb
   </td>
  </tr>
  <tr>
   <td>test-facility-bank.springConfig.testdata.userAccountIds.psu4test.sortCode
   </td>
   <td>Test data sort code. Can have multiple entries
   </td>
   <td>012332<br>
Multiple Entry example: <br>
- sortCode: "012332" accountNumber: "43245676"<br>
- sortCode: "012332" accountNumber: "54312390"
   </td>
  </tr>
  <tr>
   <td>test-facility-bank.springConfig.testdata.userAccountIds.psu4test.accountNumber
   </td>
   <td>Test data account number. Can have multiple entries 
   </td>
   <td>43245676<br>
Multiple Entry example: <br>
- sortCode: "012332" accountNumber: "43245676"<br>
- sortCode: "012332" accountNumber: "54312390"
   </td>
  </tr>
  <tr>
   <td>test-facility-bank.springConfig.rs.discovery.versions.[]
   </td>
   <td>The versions of OBIE API to enable  
   </td>
   <td>v3.0: false<br>
v3.1: false<br>
v3.1.1: false<br>
v3.1.2: false<br>
v3.1.3: false<br>
v3.1.4: false<br>
v3.1.5: false<br>
v3.1.6: false<br>
v3.1.7: false<br>
v3.1.8: false<br>
v3.1.9: false<br>
v3.1.10: true
   </td>
  </tr>
  <tr>
   <td>test-facility-bank.springConfig.rs.discovery.apis.CREATE_FUNDS_CONFIRMATION
   </td>
   <td>Individual OB APIs that can be enabled or disabled
   </td>
   <td>false
   </td>
  </tr>
  <tr>
   <td>test-facility-bank.springConfig.rs.discovery.apis.GET_FUNDS_CONFIRMATION
   </td>
   <td>Individual OB APIs that can be enabled or disabled
   </td>
   <td>false
   </td>
  </tr>
  <tr>
   <td>test-facility-bank.springConfig.rs.discovery.apis.CREATE_CALLBACK_URL
   </td>
   <td>Individual OB APIs that can be enabled or disabled
   </td>
   <td>false
   </td>
  </tr>
  <tr>
   <td>test-facility-bank.springConfig.rs.discovery.apis.GET_CALLBACK_URLS
   </td>
   <td>Individual OB APIs that can be enabled or disabled
   </td>
   <td>false
   </td>
  </tr>
  <tr>
   <td>test-facility-bank.springConfig.rs.discovery.apis.AMEND_CALLBACK_URL
   </td>
   <td>Individual OB APIs that can be enabled or disabled
   </td>
   <td>false
   </td>
  </tr>
  <tr>
   <td>test-facility-bank.springConfig.rs.discovery.apis.DELETE_CALLBACK_URL
   </td>
   <td>Individual OB APIs that can be enabled or disabled
   </td>
   <td>false
   </td>
  </tr>
  <tr>
   <td>test-user-account-creator.deployment.image.repo
   </td>
   <td>The container registry for the Docker image
   </td>
   <td>eu.gcr.io/[COMPANY_NAME]/securebanking/test-user-account-creator
   </td>
  </tr>
  <tr>
   <td>remote-consent-service-user-interface.deployment.image.repo
   </td>
   <td>The container registry for the Docker image
   </td>
   <td>eu.gcr.io/[COMPANY_NAME]/securebanking/rcs-ui
   </td>
  </tr>
</table>


Other values from the child charts can be overwritten within this file. For example, if you want to run a specific version of the Remote Consent Service UI, you can add the required `tag` to the values.yaml file. For example:

```
test-user-account-creator:  
  deployment:
    image:
      repo: eu.gcr.io/sbat-gcr-release/securebanking/securebanking-test-data-initializer
      tag: 1.0.0
```


