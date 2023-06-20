SAPI-G can be deployed in any cloud environment or local environment. However, this guide focuses on deploying to a Google Cloud Platform using the Kubernetes Engine.

## What will the cluster look like?
![l2PBaGkif_JmBqxoVDmwVx6biy6ZDTzgJuc0rg1j8hGbT3O_ask2F4rY-5Bt7J7Ci9WKtPRkdRIEikl223a_j0WQdJXtY_6U4gqTOe1OrbUpIfPbeQQkAhY7Lrmo](https://github.com/SecureApiGateway/SecureApiGateway/assets/33862261/4d610695-5927-4e72-a8e4-de72aeb81325)

**NOTE**: The configmap and secrets are attached to various pods but would make the chart unreadable if the connections were on display.

## Recommendations

These values are only a suggestion for the specification of the cluster to deploy; there may be more or less nodes/cpu/memory required depending on usage. Location type and locations have not been populated below as that is per customers requirements. Some default values will be left as is.

### Network

* [Virtual Private Cloud](https://cloud.google.com/vpc/docs/vpc) (VPC) Network
    * Subnetwork for above VPC with internal range, for example, 10.10.0.0/24
    * Secondary IPv4 ranges for above subnetwork for pods, for example, 10.20.0.0/20 and services, for example, 10.30.0.0/24
* [Cloud Routers](https://cloud.google.com/network-connectivity/docs/router/concepts/overview)
    * Select above VPC
    * Select ‘Create custom routes’ for Routes
* [Cloud Network Address Translation](https://cloud.google.com/nat/docs/overview) (NAT)
    * Select above VPC
    * Select above Cloud Router
    * Enable High Availability
    * Select ‘All subnets primary and secondary IP ranges’
    * Select ‘Manual Only’ for Cloud NAT IP Addresses and assign the IP created via the Cloud Router above
* [Static IP](https://cloud.google.com/compute/docs/ip-addresses/reserve-static-external-ip-address)
    * Add an external IP address
    * IPv4

### DNS

* [Cloud DNS](https://cloud.google.com/dns/docs/overview)
    * Create a new Zone with the domain that will be used to access SAPI-G
    * Create a record set for the following:

<table>
  <tr>
   <td>
<strong>Name</strong>
   </td>
   <td><strong>Type</strong>
   </td>
   <td><strong>TTL</strong>
   </td>
   <td><strong>Routing</strong>
   </td>
  </tr>
  <tr>
   <td>iam
   </td>
   <td>CNAME
   </td>
   <td>300
   </td>
   <td>URL of Identity Cloud
   </td>
  </tr>
  <tr>
   <td>sapig
   </td>
   <td>A
   </td>
   <td>300
   </td>
   <td>Static IP Created Above 
   </td>
  </tr>
  <tr>
   <td>mtls.sapig
   </td>
   <td>A
   </td>
   <td>300
   </td>
   <td>Static IP Created Above 
   </td>
  </tr>
</table>


### Cluster

* [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine) (GKE)
    * Release Channel: Stable
    * Kubernetes Version: 1.23+
    * Network: Select above VPC
    * Subnet: Select above Subnet
    * Machine Type: e2-standard-4
    * Image Type: cos_containerd
    * Number of nodes: 3