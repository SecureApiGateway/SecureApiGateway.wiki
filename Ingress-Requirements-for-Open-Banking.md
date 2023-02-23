# Overview
In this document we will discuss the requirements for Ingress needed to support Open Banking APIs in the Secure API Gateway.

The Ingress sits in front of the Secure API Gateway IG component, and will forward traffic to [IG Routes](IG-Routes). The Ingress path rules must match paths that get matched by IG Routes.

# MTLS Ingress
TPP access to Open Banking APIs must use Mutual TLS (MTLS). A dedicated ingress is used for this purpose.

All calls to this ingress must supply a client certificate that has been signed by the Open Banking Directory, and is associated with the TPP's software statement.

The Ingress is terminating TLS using the ASPSP's OBWac certificate + private key.

The Ingress is configured to process the client TLS certificate and pass it to the upstream system (IG) via a header (by default: ssl-client-cert). Ingress is not validating the certificate, the IG component will do that, as we need to validate that the cert is mapped to the TPP's software statement which requires OB specific logic.

## Example kustomize template
```
# Ingress for routes requiring MTLS with Open Banking Directory issued certs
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
| AM_TOKEN_ENDPOINT_PATH | Path to the AM OAuth 2 token endpoint route of the Secure API Gateway  | Must match the [54 - Open Banking OAuth 2.0 Token Endpoint](IG-Routes#54---open-banking-oauth-20-token-endpoint) IG Route <br/>Example: `/am/oauth2/realms/root/realms/alpha/access_token` |
| AM_REGISTER_PATH | Path to the AM OAuth 2 register endpoint route of the Secure API Gateway  | Must match the [03 - Open Banking DCR - Dynamic Client Registration](IG-Routes#03---open-banking-dcr---dynamic-client-registration) IG Route <br/>Example: `/am/oauth2/realms/root/realms/alpha/register` |
| RS_PATH | Path to the RS (Resource Server) route of the Secure API Gateway | There are many IG Routes which call the resource server, by default they are all have /rs/ prefix. <br/> Example: `/rs/` |

# Customer Ingress
This ingress is used for all traffic other than Open Banking APIs. It will be used whenever the PSU (end user) needs to interact with the Secure API Gateway, for example to authorise a consent using the RCS UI.

The customer must provide their own certificate to use to terminate TLS for this ingress. The certificate should be signed by a trusted certificate authority to enable the PSU to trust it in their browser. This ingress must not enforce MTLS, as the PSU will not have a client certificate.

## Example kustomize template
```
# Ingress for access to routes protected by TLS with a Customer supplied cert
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
| AM_PATH | Path to the AM route of the Secure API Gateway  | Must match all IG Routes for AM.<br/>Example: `/am/` |
| RCS_API_PATH | Path RCS API route of the Secure API Gateway  | Must match the IG Route for RCS API: [83 - RCS API](IG-Routes#83---rcs-api)Example: `/rcs/api` |
| RCS_UI_PATH | Path RCS UI route of the Secure API Gateway  | Must match the IG Routes for RCS UI: [81 - RCS UI](IG-Routes#81---rcs-ui), [82 - RCS UI](IG-Routes#82---rcs-ui-assets)<br/>Example: `/rcs/ui` |
| JWKS_PROXY_PATH | Path JWKS Proxy route of the Secure API Gateway  | Example: `/jwksproxy` |
