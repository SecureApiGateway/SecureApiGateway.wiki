# Overview
The article: [About Dynamic Client Registration](About-Dynamic-Client-Registration) outlines the concept of a Trusted Directory. In this document we will discuss how to configure the Trusted Directories supported by the Secure API Gateway.

# Trusted Directories Supported
## Open Banking Directory
[Open Banking Directory](https://www.openbanking.org.uk/directory/) is hosted by OBIE and is the centralised Trusted Directory to which UK financial institutions are registered to enable participation in the Open Banking ecosystem.

## Test Trusted Directory
The Test Trusted Directory is hosted by the Secure API Gateway, it can be used for testing purposes when setting up access to a real directory (such as Open Banking) is impractical.

This directory is able to issue certificates to TPPs for transport and signing purposes, as well as issuing software statement assertions which can be used by the TPP for dynamic client registration.


# Configure TLS Trust
## Configure IG
This is required to allow IG to make connections to the Trusted Directory, for instance to retrieve the directory's JWKS in order to validate that a JWT was signed by the directory.

Each trusted directory must have their CA cert chain installed into the IG truststore, for steps to achieve this see: [Configuring the IG truststore](Configure-IG#configure-the-truststore).

For the Test Trusted Directory, IG will connect to itself via its Fully Qualified Domain Name. This means that IG must be able to trust the certificate that is used to terminate TLS. If you are using a self signed certificate for this purpose, then this will also need adding to the IG truststore.

> **Info**: [Let's Encrypt](https://letsencrypt.org/) Certificate's provide an alternative to using self signed certificates for dev purposes. These cert's are free and easy to create, the Linux distro which the IG image is built on will trust these certs.

## Configure Identity Cloud

This is required if you want to allow API clients to use `tls_client_auth` OAuth 2.0 token endpoint auth method for this Trusted Directory. 

Note: No additional configuration is required to support `private_key_jwt` token endpoint auth method, support for this comes as standard.

Steps to achieve this are document here: [Configuring Identity Cloud to support tls_client_auth](Configure-Identity-Cloud-to-support-tls_client_auth-(mTLS-authentication))

# Configuring Test Trusted Directory
The Test Trusted Directory is supported out of the box. Secrets need to be provided to IG to allow it to act as a Trusted Directory.

## Creating a KeyStore
IG requires a keystore that contains the following keys: a key for use as the CA signing key and a key for JWT signing.

The CA key is used to sign the OBWac and OBSeal certificates issued by the Test Directory.

The JWT signing key is used to sign SSA (Software Statement Assertion) JWTs produced by the Test Directory. These SSAs are then used when the TPP does Dynamic Client Registration.

Example command to produce a keystore (test-trusted-dir.p12) containing keys described above:
```
# CA key
keytool -keystore test-trusted-dir.p12 -storetype PKCS12 \
        -genkeypair -alias ca -dname "CN=Test Trusted Directory Root CA" \
        -ext bc=ca:true -keyalg RSA -keysize 2048 -validity 3650 \
        -storepass Passw0rd -keypass Passw0rd 

# JWT Signing key
keytool -keystore test-trusted-dir.p12 -storetype PKCS12 \
        -genkeypair -alias jwt-signer -dname "CN=Test Trusted Directory JWT Signer" \
        -keyalg RSA -keysize 2048 -validity 3650 \
        -storepass Passw0rd -keypass Passw0rd 
```
The alias of the key is used in IG configuration in order to select the key from the keystore for particular purpose.


## Configuring IG to use the KeyStore
Once you have created a keystore, then it needs to be mounted into the IG container. It must be mounted under the IG working directory /var/ig as configuration to look up files are relative to this. 

The below table lists the environmnent variables which need to be configured so that IG can host the Test Trusted Directory:


| Environment Variable                | Description                                                                               | Example Value                          |
|-------------------------------------|-------------------------------------------------------------------------------------------|----------------------------------------|
| IG_TEST_DIRECTORY_CA_KEYSTORE_PATH  | Relative Path from the ig working directory (/var/ig) to the keystore containing the CA key                    | /secrets/test-trusted-directory/test-trusted-dir.p12 |
| IG_TEST_DIRECTORY_CA_KEYSTORE_TYPE  | Keystore type                                                                             | PKCS12                                 |
| IG_TEST_DIRECTORY_CA_KEYSTORE_ALIAS | Alias of key in the keystore to use to sign certs issued. Matches the -alias arg supplied to keytool | ca                                     |
| IG_TEST_DIRECTORY_CA_KEYSTORE_STOREPASS | Keystore store password. Matches the -storepass arg supplied to keytool | Passw0rd |
| IG_TEST_DIRECTORY_CA_KEYSTORE_KEYPASS | Keystore key password. Matches the -keypass arg supplied to keytool | Passw0rd |
| IG_TEST_DIRECTORY_SIGNING_KEYSTORE_PATH  | Relative Path from the ig working directory (/var/ig) to the keystore containing the JWT Signing key                    | /secrets/test-trusted-directory/test-trusted-dir.p12 |
| IG_TEST_DIRECTORY_SIGNING_KEYSTORE_TYPE  | Keystore type                                                                             | PKCS12                                 |
| IG_TEST_DIRECTORY_SIGNING_KEYSTORE_ALIAS | Alias of key in the keystore to use to sign certs issued. Matches the -alias arg issued to keytool | jwt-signing                                     |
| IG_TEST_DIRECTORY_CA_SIGNING_STOREPASS | Keystore store password. Matches the -storepass arg supplied to keytool| Passw0rd |
| IG_TEST_DIRECTORY_CA_SIGNING_KEYPASS | Keystore key password. Matches the -keypass arg supplied to keytool | Passw0rd |



## Disabling Test Trusted Directory
This is a dev feature and **must not be used in production**.

To disable this feature, set environment variable: IG_TEST_DIRECTORY_ENABLED="false"