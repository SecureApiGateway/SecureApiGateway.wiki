# Overview
The Secure API Gateway implements the Open Banking API for an ASPSP (Account Servicing Payment Service Providers). In order for TPPs to trust the Open Banking API implementation, then the ASPSP needs to configure the Gateway to install their Transport (OBWac) and Signing (OBSeal) keys. These keys need to have been signed by the Open Banking Directory.

# Transport key
TBC

# Signing key

The Signing key (OBSeal) is used to sign Open Banking API response messages.

## Creating a Java Keystore
The Signing key needs to be transformed into a Java Keystore so that it can be used by IG.

```
# TODO keytool script
```

## Configuring IG
The keystore needs to be mounted into the IG container under the IG working directory (/var/ig), then an environment variable needs to be configured with a relative path from the working directory to the location of the keystore file.


| Environment Variable                | Description                                                                               | Example Value                          |
|-------------------------------------|-------------------------------------------------------------------------------------------|----------------------------------------|
| IG_OB_ASPSP_SIGNING_KEYSTORE_PATH | Relative Path from the ig working directory (/var/ig) to the keystore containing the Open Banking Signing key (OBSeal)                   | /secrets/open-banking/ig-ob-signing-key.p12 |
| IG_OB_ASPSP_SIGNING_KEYSTORE_TYPE  | Keystore type                                                                             | PKCS12                                 |
|   IG_OB_ASPSP_SIGNING_KEYSTORE_ALIAS | Alias of key in the keystore to use to sign Open Banking API JWTs. Matches the -alias arg supplied to keytool | jwt-signer                                     |
|  IG_OB_ASPSP_SIGNING_KEYSTORE_STOREPASS | Keystore store password. Matches the -storepass arg supplied to keytool | Passw0rd |
|  IG_OB_ASPSP_SIGNING_KEYSTORE_KEYPASS | Keystore key password. Matches the -keypass arg supplied to keytool | Passw0rd |
|  IG_OB_ASPSP_SIGNING_KID | The kid header value to set in signed JWTs. This value must match the kid in the Software Statement JWKS for the ASPSP OBSeal that is embedded in the keystore |  |