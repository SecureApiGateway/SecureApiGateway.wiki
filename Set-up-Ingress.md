## Overview
An ingress sits in front of the SAPI-G IG component and forwards traffic to the [IG Routes](IG-Routes). The ingress path rules must match paths used by IG Routes.

You should set up the following ingress, which are needed to support Open Banking APIs in SAPI-G:
* [MTLS Ingress](#MTLS-Ingress)
* [Customer Ingress](#Customer-Ingress)

## MTLS Ingress
TPP access to Open Banking APIs must use Mutual TLS (MTLS). 

A dedicated ingress is used for this purpose, which has the following requirements:

* All calls to this ingress must supply a client certificate that has been signed by the Open Banking Directory and is associated with the TPP's software statement.
* The ingress must terminate TLS using the ASPSP's OBWac certificate and private key.
* The ingress must be configured to process the client TLS certificate and pass it to the upstream system (IG) via a header (by default: `ssl-client-cert`). 
* The ingress does not validate the certificate; the IG component does that because we need to validate that the certificate is mapped to the TPP's software statement, which requires Open Banking specific logic.

You can use the following template to get started on setting up this ingress.

### Kustomize template
```
# Ingress for routes requiring MTLS with Open Banking Directory issued certificatess
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/auth-tls-pass-certificate-to-upstream: "true"
    nginx.ingress.kubernetes.io/auth-tls-secret: $(OPEN_BANKING_CA_SECRET)
    nginx.ingress.kubernetes.io/auth-tls-verify-client: optional_no_ca
  name: mtls
spec:
  rules:
    - host: $(MTLS_FQDN)
      http:
        paths:
          - backend:
              service:
                name: $(IG_SVC)
                port:
                  number: $(IG_SVC_PORT)
            path: $(AM_TOKEN_ENDPOINT_PATH)
            pathType: Exact
          - backend:
              service:
                name: $(IG_SVC)
                port:
                  number: $(IG_SVC_PORT)
            path: $(AM_REGISTER_PATH)
            pathType: Prefix
          - backend:
              service:
                name: $(IG_SVC)
                port:
                  number: $(IG_SVC_PORT)
            path: $(RS_PATH)
            pathType: Prefix
  tls:
    - hosts:
        - $(MTLS_FQDN)
      secretName: $(ASPSP_OBWAC_SECRET)
```
Template variables:
| Variable | Description | Comments |
|----------|-------------|----------|
| OPEN_BANKING_CA_SECRET | Name of k8s secret containing Open Banking CA certificate chain |  |
| MTLS_FQDN | Fully Qualified domain name of the address hosting the ingress | Example: `mtls.ob.example.com` |
| ASPSP_OBWAC_SECRET | Name of k8s secret containing the ASPSP OBWac Certificate and Private Key | The OBWac must contain a Subject Alternative Name entry which matches the MTLS_FQDN |
| IG_SVC | Name of k8s service for IG component |  |
| IG_SVC_PORT | Port that IG_SVC is listening on |  |
| AM_TOKEN_ENDPOINT_PATH | Path to the OAuth 2 token endpoint route of the Secure API Gateway  | Must match the [54 - Open Banking OAuth 2.0 Token Endpoint](Token-Endpoint-Routes#54---open-banking-oauth-20-token-endpoint) IG Route <br/>Example: `/am/oauth2/realms/root/realms/alpha/access_token` |
| AM_REGISTER_PATH | Path to the OAuth 2 register endpoint route of the Secure API Gateway  | Must match the [03 - Open Banking DCR - Dynamic Client Registration](Dynamic-Client-Registration-Routes#03---open-banking-dcr---dynamic-client-registration) IG Route <br/>Example: `/am/oauth2/realms/root/realms/alpha/register` |
| RS_PATH | Path to the RS (Resource Server) route of the Secure API Gateway | There are many IG Routes that call the resource server, by default they all have an /rs/ prefix. <br/> Example: `/rs/` |

## Customer Ingress
This ingress is used for all traffic other than Open Banking APIs. It is used whenever the PSU (end user) needs to interact with SAPI-G, for example, to authorise a consent using the RCS UI.

This ingress has the following requirements:

* You must provide your own certificate to terminate TLS for this ingress. The certificate should be signed by a trusted certificate authority to enable the PSU to trust it in their browser. 
* This ingress must not do MTLS, because the PSU does not have a client certificate.

You can use the following template to get started on setting up this ingress.

### Kustomize template
```
# Ingress for access to routes protected by TLS with a Customer supplied certificate
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    kubernetes.io/ingress.class: nginx
  name: customer
spec:
  rules:
    - host: $(CUSTOMER_FQDN)
      http:
        paths:
          - backend:
              service:
                name: $(IG_SVC)
                port:
                  number: $(IG_SVC_PORT)
            path: $(AM_PATH)
            pathType: Prefix
          - backend:
              service:
                name: $(IG_SVC)
                port:
                  number: $(IG_SVC_PORT)
            path: $(RCS_API_PATH)
            pathType: Prefix
          - backend:
              service:
                name: $(IG_SVC)
                port:
                  number: $(IG_SVC_PORT)
            path: $(RCS_UI_PATH)
            pathType: Prefix
          - backend:
              service:
                name: $(IG_SVC)
                port:
                  number: $(IG_SVC_PORT)
            path: $(JWKS_PROXY_PATH)
            pathType: Prefix
  tls:
    - hosts:
        - $(CUSTOMER_FQDN)
      secretName: $(CUSTOMER_TLS_SECRET)
```
Template variables:
| Variable | Description | Comments |
|----------|-------------|----------|
| CUSTOMER_FQDN | Fully Qualified domain name of the address hosting the ingress | Example: `service.example.com` |
| CUSTOMER_TLS_SECRET | Name of k8s secret containing the TLS certificate and private key | The certificate must have a Subject Alternative Name matching the CUSTOMER_FQDN |
| IG_SVC | Name of k8s service for IG component |  |
| IG_SVC_PORT | Port that IG_SVC is listening on |  |
| AM_PATH | Path to the access management route of the Secure API Gateway  | Must match all IG Routes for access management.<br/>Example: `/am/` |
| RCS_API_PATH | Path to the RCS API route of the Secure API Gateway  | Must match the IG Route for the RCS API: [83 - RCS API](RCS-Routes#83---RCS-API-Access) </br>Example: `/rcs/api` |
| RCS_UI_PATH | Path RCS UI route of the Secure API Gateway  | Must match the IG Routes for the RCS UI: [81 - RCS UI](RCS-Routes#81---rcs-ui-access) and [82 - RCS UI](RCS-Routes#82---rcs-ui-access-assets)<br/>Example: `/rcs/ui` |
| JWKS_PROXY_PATH | Path to the JWKS Proxy route of the Secure API Gateway  | Example: `/jwksproxy` |
