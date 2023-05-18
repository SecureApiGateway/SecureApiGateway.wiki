# Overview
`tls_client_auth` is one of the FAPI compliant OAuth 2.0 client authentication methods.

To support this method of authentication, AM needs to know which certificate authorities to trust for this purpose. Further information on this topic: https://backstage.forgerock.com/docs/am/7.2/oauth2-guide/client-auth-mtls.html#pki-mtls

The rest of this document will detail how to configure AM, running as part of an FR Identity Cloud deployment, to support tls_client_auth.

# Configuring Identity Cloud
Identity Cloud supports configuring Environment Secrets and Variables (ESVs), see documentation: https://backstage.forgerock.com/docs/idcloud/latest/tenants/esvs.html

The trusted certificate authority certs need to be configured as a single secret in the ESV store. The file must be in PEM format, it can contain multiple certificates. The full cert chain that has signed the client certificate must be present in the store.

Once the trusted set of certificates has been determined, and concatenated into a PEM truststore, then the secret can be created in the Identity Cloud tenant. At the time of writing, PEM format secrets must be created by the API (the UI only supports generic secrets). See API docs: https://backstage.forgerock.com/docs/idcloud/latest/tenants/esvs-manage-api.html

## Example curl command
Variables:
* ${access_token} - this needs to be set to an OAuth 2.0 access_token with scope: "fr:idc:esv:update" or "fr:idc:esv:*", the following guide details how to obtain an access token: https://backstage.forgerock.com/docs/idcloud/latest/developer-docs/authenticate-to-rest-api-with-access-token.html
* ${base64_enc_secret} - base64 encoded PEM, which contains the certificate chains to trust
* ${tenant_env_fqdn} - the FQDN of the cloud tenant to configure
* ${secret_name} - name of the secret to create e.g. `esv-am-oauth2-ca-certs`
```
curl -X PUT -H "Authorization: Bearer ${access_token}" \
  -H 'Content-Type: application/json' \
  -H 'Accept-API-Version: protocol=1.0;resource=1.0' \
  --data-raw "{ \"encoding\": \"pem\", \"useInPlaceholders\": false, \"valueBase64\": \"${base64_enc_secret}\" }" \
  https://${tenant_env_fqdn}/environment/secrets/${secret_name}
```

## Configure the initializer

Once the secret is in place for the tenant, then the [initializer](https://github.com/SecureApiGateway/securebanking-openbanking-uk-fidc-initializer) can be configured to make AM use the secret for the purpose of OAuth 2.0 `tls_client_auth` trust.

This is done by setting the following environment variables within the initializer container:
```
IDENTITY.GOOGLE_SECRET_STORE_NAME: ESV
IDENTITY.GOOGLE_SECRET_STORE_OAUTH2_CA_CERTS_SECRET_NAME: esv-am-oauth2-ca-certs
```
NOTE: the store name "ESV" is the default name of the Environment Secrets and Variables store that comes pre-configured with a cloud tenant

NOTE: The secret name must match the name of the secret created in the previous step

## Run the initializer
Once the initializer configuration has been updated then it is ready to be run.

### Verify secret has been mapped
* Login to the tenant admin UI
* Navigate to the Access Management native console.
* Select the realm that has been configured by the initializer (typically: alpha).
* Select Secret Stores from the left menu, then ESV, then the Mappings tab.

The store should contain a mapping for the `am.services.oauth2.tls.client.cert.authentication` secret id to the name of the secret created in ESV, see below screenshot:
![fidc-tls-client-auth-secret-mapping](https://user-images.githubusercontent.com/106093201/212846747-5b71813a-85d6-4f0f-afd8-3e23df7c293a.png)



