If you are intending to run multiple versions of SAPI-G within a single cluster, some of the software required can be done on a per cluster basis. This is why the following details are in this section rather than the [Third Party Deployment](Third-Party-Deployment) section.

Currently, the only requirement is an [Ingress Nginx Controller](https://github.com/kubernetes/ingress-nginx).

There are various ways to install the Nginx controller, however, the following configuration must be applied:

```
ingress-nginx:
  controller:
    kind: DaemonSet
    config:	
      enable-modsecurity: "true"	
      enable-owasp-modsecurity-crs: "true"
      # FAPI does not support ChaCha ciphers, removing the following from the default set of ssl-ciphers: ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305
      ssl-ciphers: "ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384"

    service:
      loadBalancerIP: [STATIC_EXTERNAL_IP_ADDRESS]
      externalTrafficPolicy: Local
```
