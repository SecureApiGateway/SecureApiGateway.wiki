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

Each trusted directory must have their CA cert chain installed into the IG truststore, for steps to achieve this see: [Configuring the IG truststore](Configure-IG#configure-the-truststore)

## Configure Identity Cloud

This is required if you want to allow API clients to use `tls_client_auth` OAuth 2.0 token endpoint auth method for this Trusted Directory. 

Note: to support `private_key_jwt` token endpoint auth method, no additional configuration is required.

Steps required **TBC**

# Configuring Test Trusted Directory
The Test Trusted Directory is supported out of the box. Secrets need to be provided to IG to allow it to act as a Trusted Directory.

## Keystores
### Certificate Authority (CA) Keystore
This keystore holds the CA certificates used to sign the OBWac and OBSeal certificates issued by the Test Directory.

Example command to produce a CA keystore:
```
# CA key
keytool -genkeypair -alias ca -keystore test-trusted-dir.p12 -storetype PKCS12 -dname "CN=Test Trusted Directory Root CA" -storepass Passw0rd -keypass Passw0rd -ext bc=ca:true -keyalg RSA -keysize 2048 -validity 3650

# JWT Signing key
keytool -genkeypair -alias jwt-signer -keystore test-trusted-dir.p12 -storetype PKCS12 -dname "CN=Test Trusted Directory JWT Signer" -storepass Passw0rd -keypass Passw0rd -keyalg RSA -keysize 2048 -validity 3650
```
Keystore: test-trusted-dir.p12 is produced containing 2 keys.
Key alias: "ca" is the key to use to sign the certificates issued by the Test Trusted Directory Certificate Authority
Key alias: "jwt-signer" is the key to use to sign JWTs produced by the Test Trusted Directory.


This keystore can be mounted into the IG container, it must be mounted under the IG working directory /var/ig as configuration to look up files are relative to this

Then the following env variables need to be set:


| Environment Variable                | Description                                                                               | Example Value                          |
|-------------------------------------|-------------------------------------------------------------------------------------------|----------------------------------------|
| IG_TEST_DIRECTORY_CA_KEYSTORE_PATH  | Relative Path from the ig working directory (/var/ig) to the keystore containing the CA key                    | /secrets/test-trusted-directory/test-trusted-dir.p12 |
| IG_TEST_DIRECTORY_CA_KEYSTORE_TYPE  | Keystore type                                                                             | PKCS12                                 |
| IG_TEST_DIRECTORY_CA_KEYSTORE_ALIAS | Alias of key in the keystore to use to sign certs issued. Matches the -alias arg issued to keytool | ca                                     |
| IG_TEST_DIRECTORY_SIGNING_KEYSTORE_PATH  | Relative Path from the ig working directory (/var/ig) to the keystore containing the JWT Signing key                    | /secrets/test-trusted-directory/test-trusted-dir.p12 |
| IG_TEST_DIRECTORY_SIGNING_KEYSTORE_TYPE  | Keystore type                                                                             | PKCS12                                 |
| IG_TEST_DIRECTORY_SIGNING_KEYSTORE_ALIAS | Alias of key in the keystore to use to sign certs issued. Matches the -alias arg issued to keytool | jwt-signing                                     |

### JWT signing Keystore
This keystore holds the RSA private key used to sign the SSA JWTs created by the Test Directory.

## Disabling Test Trusted Directory
This is a dev feature and **must not be used in production**.

To disable this feature, set environment variable: IG_TEST_DIRECTORY_ENABLED="false"