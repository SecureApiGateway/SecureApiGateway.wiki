## Certificates

See [Certificates and Trusted CA Certificates](Certificates-and-Trusted-CA-Certificates) for a more technical overview.

### OB Certificate 

Transport certificates used by Ingress to terminate TLS for Open Banking mTLS flows. These are used for all Open Banking APIs hosted by this deployment. 

See the **obwac** secret in the table below.

### SSL Certificate 

Transport certificate used by Ingress to terminate TLS for non-Open Banking flows (non-MTLS).

Can be generated via Let’s Encrypt or similar.

CRT and KEY values are stored in a Kubernetes secret named `sslcert`

Used on all Ingresses other than the mtls Ingress


## Secrets

 Secret Name               | Description                                                                                                                                                           | Key Name                            
---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------
 ig-ob-signing-key         | OBSeal from Open Banking Directory                                                                                                                                    | ig-ob-signing-key.p12               
 ig-truststore-pem         | Contains Open Banking Root and Issuing certificates, allows IG to make connections to the Open Banking Directory hosted APIs <br>See [Truststore](Truststore) for further information | ig-truststore.pem                   
 initializer-secret        | Username and password for configured admin account created within Identity Cloud                                                                                      | cdm-admin-password<br>cdm-admin-user 
 obri-ca                   | CA certificates that are trusted for MTLS client connections.<br>Contains the Open Banking Directory Issue and Root CA certificates                                   | ca.crt                              
 obwac                     | Open Banking Directory issued OBWac Public Certificate and Private RSA Key                                                                                            | tls.crt<br>tls.key                   
 openig-secrets-env        | See Secret.yaml in [Kustomize](Deployment-Specification#kustomize)                                                                                                                                          
 rcs-signing               | Private RSA Key                                                                                                                                                       | rcs-signing.key<br>rcs-signing.pem   
 sslcert                   | Public Certificate and Private RSA Key.                                                                                                                               | tls.crt<br>tls.key                   
 test-trusted-dir-keystore | Jave keystore containing a CA and JWT used for signing <br>See [Creating a KeyStore](Configuring-Trusted-Directories#creating-a-keystore) for further information                                                             | test-trusted-dir-keystore.p12       
