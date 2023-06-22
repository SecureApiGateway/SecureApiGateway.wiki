# IG configuration
## System properties
## Secrets
### SSL
#### Configure the Truststore
The truststore will be used by IG to verify TLS certificates presented by servers which it connects to.

It is built on top of the default java truststore, which is itself built from the /etc/ssl/certs/ca-certificates.crt that are configured in the IG docker image.

##### import-pem-certs.sh scirpt
The docker image contains a script [`/home/forgerock/import-pem-certs.sh`](https://github.com/SecureApiGateway/securebanking-openbanking-uk-gateway/blob/master/docker/7.1.0/ig/bin/import-pem-certs.sh) that can be used to add extra certs to the truststore.

The script takes a single PEM file which contains one or more certs to add to the truststore, if an error occurs the script exits with a non zero error code.

The following environment variables can be used to control the behaviour of the script.

| Environment Variable  | Purpose                                                                                                                                                              | Default                                                                 |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| IG_PEM_TRUSTSTORE     | Path to a PEM file representing a truststore. The PEM can contain 1 or more X509 certificates, each of which will get added to the truststore created by this script | No default, if not supplied then the script exits with an error code -1 |
| TRUSTSTORE_PATH       | Path where the truststore created by this script is output                                                                                                           | /home/forgerock/igtruststore                                            |
| IG_DEFAULT_TRUSTSTORE | The default truststore which we want to extend. This truststore must already exist in the image. Typically, this will be the default JVM truststore                  | $JAVA_HOME/lib/security/cacerts                                         |
| TRUSTSTORE_PASSWORD   | Password for the IG_DEFAULT_TRUSTSTORE and for the new truststore that is output                                                                                     | changeit                                                                |

###### IG Environment Variables
These environment variables are used to configure IG to use a particular truststore. The truststore can be created by the above script or it can be produced another way, in either case the below variables need to be set.


| Environment Variable  | Purpose                                                                                                                                                              | 
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IG_TRUSTSTORE_PATH    | Path to the truststore to use. <br><br> If using the import-pem-certs.sh then this will match the TRUSTSTORE_PATH value | 
| IG_TRUSTSTORE_PASSWORD      |    The password for the truststore. <br><br>If using the import-pem-certs.sh then this will match the TRUSTSTORE_PASSWORD value                                                                                         | 

##### Example steps to configure the truststore
If you require additional certificates configuring then follow these steps:

1. Gather all of the certifices that you wish to trust into a single PEM file
2. Mount the certs PEM file into the docker image
3. Set environment variables required to config the import-pem-certs.sh script's behaviour
4. Invoke import-pem-certs.sh
5. Check the exit code and any error msg text in the output
6. Configure environment variables required by IG to use this truststore
7. Start IG

### Token/Header signing
### Trusted CAs
### Test issuing CA