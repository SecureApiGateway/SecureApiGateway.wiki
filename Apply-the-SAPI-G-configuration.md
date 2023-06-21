Identity Cloud needs additional configuration in order for it to run SAPI-G. This configuration is available from the [fr-platform-config](https://github.com/SecureApiGateway/fr-platform-config) repository.

You can apply this configuration as follows:

1. Clone the [configuration tool repository](https://github.com/ForgeRock/fr-config-manager).
1. Install the software on the local/build server via the [readme](https://github.com/ForgeRock/fr-config-manager#readme) instructions
1. Create a .env file, a template is available [here](https://github.com/SecureApiGateway/fr-platform-config/blob/master/sapig-overlay/.env.sample).
To generate the service account ID and Key do the following;
    * Go to tenant settings in the top right corner
    * Select Global Settings > Service Accounts > New Service Account
    * Enter a suitable name and description (optional)
    * Select ‘fr:am’ ‘fr:idm’ ‘fr:idc:esv:*’
    * Click Save and copy the generated service account id to the SERVICE_ACCOUNT_ID and copy the private key to SERVICE_ACCOUNT_KEY
* Pull the current configuration from Identity Cloud via `fr-config-pull all`
* Add pulled configuration to the deployment specification repository or repository under a folder, for example, id-cloud-config
* If using a repository 
    * Commit the changes
    * Create a new branch
* Checkout the [fr-platform-config](https://github.com/SecureApiGateway/fr-platform-config) repository, ensuring the tag commit is for the version you want to deploy.
* Run ./scripts/create-config-archive.sh  to produce a .tar.gz containing the configuration
* Copy the .tar.gz to the deployment specification repository or folder, so that it is a sibling of the top level config items
* Extract the config tar -xvf sapig-config-overlay-*.tar.gz 
* Remove the tar 
* Set the ESV_ environment variables in the .env file (these are required by the tool to push variables and secrets)


#### v1.0.0 ESVs {#v1-0-0-esvs}


##### Variables {#variables}


<table>
  <tr>
   <td><strong>Variable Name</strong>
   </td>
   <td><strong>Environment Variable Name</strong>
   </td>
   <td><strong>Type</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>esv-baseurl
   </td>
   <td>ESV_BASEURL
   </td>
   <td>string
   </td>
   <td>baseurl of the custom domain where SAPI-G is running
   </td>
   <td><a href="https://sapig.nightly.forgerock.financial/">https://sapig.domain</a>
   </td>
  </tr>
  <tr>
   <td>esv-mtls-baseurl
   </td>
   <td>ESV_MTLS_BASEURL
   </td>
   <td>string
   </td>
   <td>baseurl on the domain used for mTLS.
<p>
This is used in the oauth-oidc config as one of the aud values
   </td>
   <td><a href="https://mtls.sapig.nightly.forgerock.financial/">https://mtls.sapig.domain</a> 
   </td>
  </tr>
  <tr>
   <td>esv-cors-accepted-origins
   </td>
   <td>ESV_CORS_ACCEPTED_ORIGINS
   </td>
   <td>list
   </td>
   <td>List of accepted origins for CORS
<p>
Currently we configure a list containing only the esv-baseurl value.
<p>
We're using a separate esv for this in order to allow the customer the flexibility to extend this.
   </td>
   <td><a href="https://sapig.nightly.forgerock.financial/">https://sapig.domain</a> (list with single element)
   </td>
  </tr>
  <tr>
   <td>esv-identity-cloud-baseurl
   </td>
   <td>ESV_IDENTITY_CLOUD_BASEURL
   </td>
   <td>string
   </td>
   <td>baseurl of the Identity Cloud tenant
<p>
This is used in the policy script when the script makes calls to the token endpoint and REST API
   </td>
   <td>URL of Identity Cloud
   </td>
  </tr>
  <tr>
   <td>esv-sapig-identity-cloud-realm
   </td>
   <td>ESV_SAPIG_IDENTITY_CLOUD_REALM
   </td>
   <td>string
   </td>
   <td>The Identity Cloud realm being used by SAPI-G
   </td>
   <td>alpha
   </td>
  </tr>
</table>



##### Secrets {#secrets}


<table>
  <tr>
   <td><strong>Secret Name</strong>
   </td>
   <td><strong>Environment Variable Name</strong>
   </td>
   <td><strong>Encoding Type</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Example</strong>
   </td>
  </tr>
  <tr>
   <td>esv-am-oauth2-ca-certs
   </td>
   <td>ESV_AM_OAUTH2_CA_CERTS_1
   </td>
   <td>PEM
   </td>
   <td>The name of the ESV secret being used for the trusted certificate authority certificates (mutual TLS)
   </td>
   <td> \

   </td>
  </tr>
  <tr>
   <td>esv-ig-agent-username
   </td>
   <td>ESV_IG_AGENT_USERNAME_1
   </td>
   <td>Generic
   </td>
   <td>Username for the agent account created
<p>
Value from: openig-secrets-env.IG_AGENT_ID
   </td>
   <td>ig-agent
   </td>
  </tr>
  <tr>
   <td>esv-ig-agent-password
   </td>
   <td>ESV_IG_AGENT_PASSWORD_1
   </td>
   <td>Generic
   </td>
   <td>ig-agent Identity Gateway Agent's password for the account created above
<p>
Value from: openig-secrets-env.IG_AGENT_PASSWORD
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>esv-ig-client-username
   </td>
   <td>ESV_IG_CLIENT_USERNAME_1
   </td>
   <td>Generic
   </td>
   <td>Username for the client account created
<p>
Value from: openig-secrets-env.IG_CLIENT_ID
   </td>
   <td>ig-client
   </td>
  </tr>
  <tr>
   <td>esv-ig-client-password
   </td>
   <td>ESV_IG_CLIENT_PASSWORD_1
   </td>
   <td>Generic
   </td>
   <td>ig-client OAuth2 client's password to match the account created above
<p>
Value from: openig-secrets-env.IG_CLIENT_SECRET
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>esv-ig-idm-admin-username
   </td>
   <td>ESV_IG_IDM_ADMIN_USERNAME_1
   </td>
   <td>Generic
   </td>
   <td>User for ROPC with ig-client OAuth2 client
<p>
Value from: openig-secrets-env.IG_IDM_USER
   </td>
   <td>service_account.ig
   </td>
  </tr>
  <tr>
   <td>esv-ig-idm-admin-password
   </td>
   <td>ESV_IG_IDM_ADMIN_PASSWORD_1
   </td>
   <td>Generic
   </td>
   <td>service_account.ig OAuth2 client's password for the account created above
<p>
Value from: openig-secrets-env.IG_IDM_PASSWORD
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>esv-policy-client-username
   </td>
   <td>ESV_POLICY_CLIENT_USERNAME_1
   </td>
   <td>
   </td>
   <td>Value only exists in the ESV
   </td>
   <td>policy-client
   </td>
  </tr>
  <tr>
   <td>esv-policy-client-password
   </td>
   <td>ESV_POLICY_CLIENT_PASSWORD_1
   </td>
   <td>Generic
   </td>
   <td>policy-client OAuth2 client's password
<p>
Used by the policy script to get the Access Token and fetch data used by the script
<p>
Value only exists in the ESV
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>esv-policy-admin-username
   </td>
   <td>ESV_POLICY_ADMIN_USERNAME_1
   </td>
   <td>Generic
   </td>
   <td>User for ROPC with policy-client OAuth2 client
<p>
Value is used to create the "Service Account user"
   </td>
   <td>service_account.policy
   </td>
  </tr>
  <tr>
   <td>esv-policy-admin-password
   </td>
   <td>ESV_POLICY_ADMIN_PASSWORD_1
   </td>
   <td>Generic
   </td>
   <td>Esv policy admin password for the account created above
<p>
Value is used to create the "Service Account user"
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>esv-rcs-jwks
   </td>
   <td>ESV_RCS_JWKS_1
   </td>
   <td>Generic
   </td>
   <td>JWKS containing the signing key (public key info only) used by the RCS
<p>
Identity Cloud validates that the RCS response JWTs have been signed by the above key
   </td>
   <td>{"keys":[{"e":"AQAB","kid":"rcs-jwt-signer","kty":"RSA","n":"lLZDQdmmGq6VspA8wemBlPSxDDDtm-HtZp3zXXvozPOIe1SgpL5yitbArmvr0VRrojWEe2ffzHzsJ21aD0hVnfh_905bVHwkM8bzPpYZ_KJUgx3gE63sGKQ-ublKKley8LV-1kiTurXmD_jLLBYZtIVCWZuMbTxUdE6kEjgS2guLlf4QiG151QUlxhMzNzmm3weOnWcLry-mDo_c2Kj8qAgXbgYAx-GcwpwBRMYCWxk5D2kFhJj2r_WdTwXAPfCB-F7gEJdKLKEp3vJQZiutoIusBemYOmohsKJ7L7Gkgxoho218WlhmrIrn2glmhWmsRPGmoM5ekyqxkmiDZcbQYQ","use":"sig"}]}
   </td>
  </tr>
</table>




* If using a repository 
    * Commit the changes
    * Create a PR to merge to main/master
* Use the fr-config-push tool to deploy the configuration
    * fr-config-push variables
    * fr-config-push secrets
    * fr-config-push restart
    * fr-config-push secret-mappings
    * fr-config-push oauth2-agents
    * fr-config-push authz-policies
    * fr-config-push all-static