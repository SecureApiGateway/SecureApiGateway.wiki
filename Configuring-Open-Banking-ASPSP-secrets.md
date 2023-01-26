# Overview
The Secure API Gateway implements the Open Banking API for an ASPSP (Account Servicing Payment Service Providers). In order for TPPs to trust the Open Banking API implementation, then the ASPSP needs to configure the Gateway to install their Transport (OBWac) and Signing (OBSeal) keys. These keys need to have been signed by the Open Banking Directory.

Before continuing with this documentation it is required that an ASPSP follows the Open Banking Directory certificate signing process in order to obtain an OBWac and OBSeal for the software statement that they wish to configure SAPI-G to run as.

# Transport key
TBC

# Signing key

The Signing key (OBSeal) is used to sign Open Banking API response messages.

Before continuing you will need to have OBSeal public and private key files, as well as the Key Id associated with this key. All of this can be obtained from the Open Banking Directory.

## Creating a Java Keystore
The Signing key needs to be transformed into a Java Keystore so that it can be used by IG.

The following script converts the OBSeal private key PEM file into a Java Keystore.

The script assumes that you have the OBSeal.pem (public key) and OBSeal.key (private key) files in the current dir, it produces a java keystore called: ig-ob-signing-key.p12 with password: Passw0rd and signing key with alias jwt-signer.
```
# Create PKCS12 file with pub and priv keys
openssl pkcs12 -export -in OBSeal.pem -inkey OBSeal.key \
        -out obseal.p12 -password pass:Passw0rd \
        -name jwt-signer

# Create a Java Keystore by importing the PKCS12 file created in the previous step
keytool -importkeystore -srckeystore obseal.p12 -srcstoretype PKCS12 -srcstorepass Passw0rd \
        -deststorepass Passw0rd -destkeystore ig-ob-signing-key.p12 -deststoretype PKCS12 \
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
|  IG_OB_ASPSP_SIGNING_KID | The Open Banking Directory Key Id for the OBSeal that is being configured. This value will be set as the kid header in the JWTs signed by this key, and will allow message consumers to be able verify the signature. |  |