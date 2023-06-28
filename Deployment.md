## Introduction
This guide is intended to help anyone interested in using the Secure API Gateway (SAPI-G) to build and deploy it.

The Secure API Gateway team deploy and maintain a deployment of SAPI-G, along with the UK Open Banking Test Facility components. It is deployed into a Google Kubernetes Engine cluster running on the Google Cloud Platform. Additionally, it uses ForgeRock Identity Cloud, although you can use your own deployment of the Identity Platform using ForgeOps instead if you prefer.

This guide explains how we have deployed it. It is intended as an aid to help you deploy it rather than a definitive process to follow. It is likely that those deploying it will need to adapt the deployment according to their own needs and requirements. 

It should be noted that it is not essential to deploy all of the components. When building a production system, you would not deploy the UK Open Banking Test Facility Bank, or the Remote Consent Server and UIs. Instead, you would need to configure ForgeRock Identity Cloud to use a custom Remote Consent Server to handle consents for the APIs being protected.

### Deployment Process Overview
ForgeRock does not make production binary images, Docker images or executables available for download, and no support is provided to build binaries, Docker images or executables under any ForgeRock License Agreement.

The following steps are necessary in order to build the binaries associated with the UK Open Banking Test Facility Bank: 

1. [Create the Kubernetes cluster](Create-the-Kubernetes-cluster) onto which the deployment will be made.
1. [Set up Ingress](Set-up-Ingress) to forward traffic to the IG Routes.
1. [Build the binary images](Build-Binary-Images) and publish them to a repository.
1. [Build the Docker images](Build-Docker-Images) containing those binaries and publish them to a repository. 
1. [Configure ForgeRock Identity Cloud](Configure-ForgeRock-Identity-Cloud) (or [Configure ForgeRock Identity Platform](Configure-ForgeRock-Identity-Platform) if you are using your own deployment). 
1. [Deploy the Docker images](Deploy-the-Docker-images) into the Kubernetes cluster. This step includes creating a deployment repository that contains the configuration specific to your deployment.


### Prerequisite Skills and Knowledge
The deployment of SAPI-G is a non-trivial exercise. In order to follow this guide, you should have experience with Kubernetes deployments and the skills to deploy software in a containerized environment. As such, you should be familiar with the following technologies:
* Java
* Docker
* NodeJS
* Helm 3.0
* Kustomize 
* Kubernetes 

Additionally, you should have a working knowledge of the following:
* DNS
* Certificates
* Secret Management 
* ForgeRock Identity Cloud (or Identity Platform deployed using ForgeOps)
* ForgeRock Identity Gateway 



