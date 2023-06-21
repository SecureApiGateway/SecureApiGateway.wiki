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


<table>
  <tr>
   <td><strong>Secret Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Key Name</strong>
   </td>
  </tr>
  <tr>
   <td>ig-ob-signing-key
   </td>
   <td>OBSeal from Open Banking Directory
   </td>
   <td>ig-ob-signing-key.p12
   </td>
  </tr>
  <tr>
   <td>ig-truststore-pem
   </td>
   <td>Contains Open Banking Root and Issuing certificates, allows IG to make connections to the Open Banking Directory hosted APIs<br>
See <a href="https://github.com/SecureApiGateway/SecureApiGateway/wiki/Truststore">Truststore</a> for further information
   </td>
   <td>ig-truststore.pem
   </td>
  </tr>
  <tr>
   <td>initializer-secret
   </td>
   <td>Username and password for configured admin account created within Identity Cloud
   </td>
   <td>cdm-admin-password
<p>
cdm-admin-user
   </td>
  </tr>
  <tr>
   <td>obri-ca
   </td>
   <td>CA certificates that are trusted for MTLS client connections. 
<p>
Contains the Open Banking Directory Issue and Root CA certificates
   </td>
   <td>ca.crt
   </td>
  </tr>
  <tr>
   <td>obwac
   </td>
   <td>Open Banking Directory issued OBWac Public Certificate and Private RSA Key
   </td>
   <td>tls.crt
<p>
tls.key
   </td>
  </tr>
  <tr>
   <td>openig-secrets-env
   </td>
   <td>
   </td>
   <td>See Secret.yaml in <a href="https://github.com/SecureApiGateway/SecureApiGateway/wiki/Deployment-Specification#kustomize">Kustomize</a>
   </td>
  </tr>
  <tr>
   <td>rcs-signing
   </td>
   <td>Private RSA Key
   </td>
   <td>rcs-signing.key
<p>
rcs-signing.pem
   </td>
  </tr>
  <tr>
   <td>sslcert
   </td>
   <td>Public Certificate and Private RSA Key.
   </td>
   <td>tls.crt
<p>
tls.key
   </td>
  </tr>
  <tr>
   <td>test-trusted-dir-keystore
   </td>
   <td>Jave keystore containing a CA and JWT used for signing <br>
See <a href="https://github.com/SecureApiGateway/SecureApiGateway/wiki/Configuring-Trusted-Directories#creating-a-keystore">Creating a KeyStore</a> for further information
   </td>
   <td>test-trusted-dir-keystore.p12
   </td>
  </tr>
</table>