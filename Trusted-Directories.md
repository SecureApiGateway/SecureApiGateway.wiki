## Overview
The article: [Dynamic Client Registration](Dynamic-Client-Registration) outlines the concept of a Trusted Directory. In this document you will learn how to configure the Trusted Directories supported by SAPI-G.

## Supported Trusted Directories
### Open Banking Directory
[Open Banking Directory](https://www.openbanking.org.uk/directory/) is hosted by OBIE and is the centralised Trusted Directory to which UK financial institutions are registered to enable participation in the Open Banking ecosystem.

### Test Trusted Directory

The Test Trusted Directory is hosted by the SAPI-G IG component and can be used for testing purposes. The benefit of using this directory is that you do not need to onboard with a real Trusted Directory, such as Open Banking. Development can be done using the Test Trusted Directory, then you can migrate to using proper directories when you promote your application to higher environments (such as Integration and Production).

This directory can issue certificates to TPPs for transport and signing purposes, as well as issue software statement assertions, which can be used by the TPP for dynamic client registration.

> **NOTE**: This is a development feature, which must be disabled in Production environments. See [Disabling the Test Trusted Directory](#Disabling-the-Test-Trusted-Directory) for further information.


## Configuring TLS Trust
### Configuring IG
This configuration is required to allow IG to make connections to the Trusted Directory. An example use case is to validate that a JWT was signed by the directory by retrieving the JWKS from a directory endpoint.

Each trusted directory must have its CA certificate chain installed into the IG truststore; see [Configuring the IG truststore](Configure-IG#configure-the-truststore) for steps to achieve this.

For the Test Trusted Directory, IG will connect to itself via its Fully Qualified Domain Name. This means that IG must be able to trust the certificate that is used to terminate TLS. If you are using a self-signed certificate for this purpose, you will also need to add this to the IG truststore.

> **NOTE**: [Let's Encrypt](https://letsencrypt.org/) certificates provide an alternative to using self-signed certificates for development purposes. These certificates are free and easy to create. Another benefit is that these certificates are trusted by the Linux distro that the IG image is built upon.

### Configuring Identity Cloud

This is required if you want to allow API clients to use the `tls_client_auth` OAuth 2.0 token endpoint authentication method for this Trusted Directory. 

> **NOTE**: No additional configuration is required to support the `private_key_jwt` token endpoint authentication method; this is supported by default.

Steps to achieve this are documented here: [Configuring Identity Cloud to support tls_client_auth](Configure-Identity-Cloud-to-support-tls_client_auth-(mTLS-authentication))

## Configuring the Test Trusted Directory
The Test Trusted Directory is supported out of the box. Secrets need to be provided to IG to allow it to act as a Trusted Directory.

In this section, you will learn how to create the secrets and configure IG to use them.

### Creating a Keystore
IG requires a keystore that contains the following keys:
- **CA signing key**: this key is used to sign the OBWac and OBSeal certificates issued by the Test Directory. These certificates are used by the TPP for mTLS and message signing purposes when communicating with SAPI-G.
- **JWT signing key**: this key is used to sign the SSA (Software Statement Assertion) JWTs issued by the Test Directory. These SSAs are then used when the TPP does Dynamic Client Registration.

For example, you could use a command similar to the following to produce a keystore containing the keys described above:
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
This command produces a Java Keystore with the file name: `test-trusted-dir.p12`

The alias of the key is referenced in the IG configuration to select the correct key from the keystore for a particular purpose.

### Configuring IG to use the Keystore
Once you have created a keystore, it needs to be mounted into the IG container under the IG working directory: ``/var/ig`` as configuration to look up files are relative to this. 

The following table lists the environmnent variables that need to be configured so that IG can host the Test Trusted Directory:

| Environment Variable                | Description                                                                               | Example Value                          |
|-------------------------------------|-------------------------------------------------------------------------------------------|----------------------------------------|
| IG_TEST_DIRECTORY_CA_KEYSTORE_PATH  | Relative Path from the IG working directory (`/var/ig`) to the keystore containing the CA key                    | /secrets/test-trusted-directory/test-trusted-dir.p12 |
| IG_TEST_DIRECTORY_CA_KEYSTORE_TYPE  | Keystore type                                                                             | PKCS12                                 |
| IG_TEST_DIRECTORY_CA_KEYSTORE_ALIAS | Alias of key in the keystore to use to sign certs issued. Matches the -alias arg supplied to keytool | ca                                     |
| IG_TEST_DIRECTORY_CA_KEYSTORE_STOREPASS | Keystore store password. Matches the -storepass arg supplied to keytool | Passw0rd |
| IG_TEST_DIRECTORY_CA_KEYSTORE_KEYPASS | Keystore key password. Matches the -keypass arg supplied to keytool | Passw0rd |
| IG_TEST_DIRECTORY_SIGNING_KEYSTORE_PATH  | Relative Path from the IG working directory (/var/ig) to the keystore containing the JWT Signing key                    | /secrets/test-trusted-directory/test-trusted-dir.p12 |
| IG_TEST_DIRECTORY_SIGNING_KEYSTORE_TYPE  | Keystore type                                                                             | PKCS12                                 |
| IG_TEST_DIRECTORY_SIGNING_KEYSTORE_ALIAS | Alias of key in the keystore to use to sign certs issued. Matches the -alias arg issued to keytool | jwt-signing                                     |
| IG_TEST_DIRECTORY_CA_SIGNING_STOREPASS | Keystore store password. Matches the -storepass arg supplied to keytool| Passw0rd |
| IG_TEST_DIRECTORY_CA_SIGNING_KEYPASS | Keystore key password. Matches the -keypass arg supplied to keytool | Passw0rd |



## Disabling the Test Trusted Directory
This is a development feature and **must not be used in production**.

To disable this feature, set the following environment variable: 
```
IG_TEST_DIRECTORY_ENABLED="false"
```