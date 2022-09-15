# Developers guideline

Index
- [Overview](#overview)
- [Skills](#skills-needed-to-develop-sbat)
- [Tools](#tools)
- [Repository](#repository)
- [Development premises](#development-premises)
- [Development workflow](#development-workflow)
- [Read/Write apis development cycle](#readwrite-api-development-cycle)
- [Ig development cycle](#ig-development-cycle)

## Overview

The Secure Banking Access Toolkit (**SBAT**) is an Open Source project initiated by [ForgeRock](https://forgerock.com). It is currently in development. It comprises a set of deployable components that will use a subscription to the [ForgeRock Identity Cloud](https://www.forgerock.com/platform/identity-cloud) to protect access to an API.

This guideline focuses primarily on development techniques, deployments and concepts needed to build, develop and deploy the secure banking access toolkit projects.

Keep in mind that as a developers or collaborator will be necessary follow some rules to create an issue, task, subtask, request a new feature or any other request.
The authors and code owners will manage the tracking issues of project.

## Skills needed to develop SBAT
The following are skills and experience useful to develop SBAT components, services o deployment patterns:
- Web development skills (HTML, Angular, node, typescript, css, cross-browser issues, javascript), especially if you are developing user interfaces.
- Overall understanding and knowledge of JSON, JSON web token (JWT), Json web key (JWK)
- Oauth2, token-base authorization protocol, authorization flow knowledge
- Spring framework
- Openapi
- Java
- Forgerock Cloud platform
- Forgerock Identity Gateway (Groovy, javascript)

## Tools
- Git
- node `>=14 <16`, npm `>=6 <8`
- Java Development Kit `14`
- Docker `>=20.10.11`
- Gradle `>=7.1.1`
- Maven `>= 3.6.1`
- gpg (GnuPG/MacGPG2) `>=2.2.34`
- Your favourite IDE

### Repository
- `Secure Banking Access Toolkit` components lives on [Github](https://github.com/SecureBankingAccessToolkit) as an Open Source Project.

## Development premises
The team members and contributors will work following the same review process and take care to comply with the below premises.

- We need to keep master branch in a good shape, with all tests passing to keep the master branch in a releasable state.
- Breaking changes, new and experimental features must be gated behind a dedicated branch.
- All changes need to be reviewed and approved by a code owner before merge it, to ensure that the code to merge into master must be compatible with the latest stable release.
- A new Pull request it may contain additional features, but no breaking changes to be able to release new minor versions from master after merge it into master.

## Development workflow
- To start working on a fix or feature as a developer you must be assigned a task to work on it.
- The task assigned will be part of a delivery piece of software, this delivery piece of software (in most cases will be an Epic task, a set of tasks/subtasks).
> Please ask an author or code owner if the task isn't clear to understand it, or if you need more information to achieve it.
- Clone the repository to work on from [github secure banking access toolkit](https://github.com/SecureBankingAccessToolkit)
- Create a branch following the below patterns:
  - Feature: `feature/[issue number]-[issue-short-title]`
  - Bug: `bug/[issue number]-[issue-short-title]` when a security bug `security/[issue number]-[issue-short-title]`
  - subtask: `subtask/[issue number]-[issue-short-title]`
  - simple-task `issue/[issue number]-[issue-short-title]`
> If you clone more than one repository to work on, keep the same branch name on each repository if the issue to work on is the same.
- Then as a developer you can start working on.
  - Create the proper unit test for test coverage.
  - Remain the code clean and format properly the code.
  - Remember that the other members need to understand your code.
- Before request the review to merge your PR make sure:
  - That all tests passed
  - The project builds properly
  - The PR Have a description of changes and the issue link.
  - Add the reviewers to your PR.

## Read/Write API development cycle
This cycle describes the `subtasks` identified to achieve the implementation of a read/write API specification.
- Create managed object consent in IDM, the managed objects lives in [securebanking-openbanking-uk-fidc-initializer](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-fidc-initializer/tree/master/config/defaults/secure-open-banking/managed-objects)
- Create an IG route to support the consent/intent. Repository: [securebanking-openbanking-uk-gateway](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-gateway)
- Implementation on RCS backend to manage the consent/intent details consumed by RCS-ui. Repository: [securebanking-openbanking-uk-rcs](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-rcs)
- Add implementation on RCS-ui to present the consent/intent details to the user. Repository: [securebanking-ui](https://github.com/SecureBankingAccessToolkit/securebanking-ui)
- Implementation on RCS backend to manage the consent/intent decision submission from RCS-ui. Repository: [securebanking-openbanking-uk-rcs](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-rcs)
- Add implementation on RCS-ui to support the consent/intent user decision. Repository: [securebanking-ui](https://github.com/SecureBankingAccessToolkit/securebanking-ui)
- Verify if Read/Write OB Apis has been implemented on RS backend. Repository: [securebanking-openbanking-uk-rs](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-rs)
- Create an IG route to support request to access a resource. Repository: [securebanking-openbanking-uk-gateway](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-gateway)
- Upgrade policy evaluation script if necessary. Repository: [securebanking-openbanking-uk-fidc-initializer](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-fidc-initializer/tree/master/config/defaults/secure-open-banking/managed-objects)
- Update functional tests to cover the consent/intent flow implemented. Repository: [securebanking-openbanking-uk-functional-tests](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-functional-tests)
- Update functional tests to cover the submission request to access a resource. Repository: [securebanking-openbanking-uk-functional-tests](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-functional-tests)
- Update postman collections to tests the consent/intent flow implemented. [postman SBAT collections](https://forgerock-obri.postman.co/workspace/Secure-Banking-Collections~02b51b27-f1d1-4b38-9b77-0e8d085c9a91/overview)
- Update postman collections to tests the submission request to access a resource. [postman SBAT collections](https://forgerock-obri.postman.co/workspace/Secure-Banking-Collections~02b51b27-f1d1-4b38-9b77-0e8d085c9a91/overview)

## IG development cycle
The IG (Identity Gateway) is an intelligent identity-aware proxy that can be deployed anywhere to enforce authentication and authorization of applications, application programming interfaces (APIs), and microservices.
It is used in SBAT to:
- As an HTTP Gateway to intercept the requests.
- Protect the APIs.
- Enforce the authentication and authorization through Oauth2 protocol.
- As a proxy to capture the requests and responses.
- Integrated with ForgeRock identity cloud
- Acts as an OAuth2 resource server
> [For more information about IG](https://www.forgerock.com/platform/identity-gateway), [IG Documentation](https://backstage.forgerock.com/docs/ig)

### IG Routes development
Before start working with IG, read the [IG documentation](https://backstage.forgerock.com/docs/ig) to understand properly how works the IG configuration.
The routes deployed on IG lives [here](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-gateway) in the folder [routes](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-gateway/tree/master/config/7.1.0/securebanking/ig/routes/routes-service).
- Clone the repository in local and open it with your favourite IDE.
- Create your route with the handler object to process a request and return a response in the folder `config/7.1.0/securebanking/ig/routes/routes-service`
- Create your script (if necessary) in the folder `config/7.1.0/securebanking/ig/scripts/groovy/`

To test and deploy the route created you have two options:

**Short cycle** 
  - Edit the existing routes in Ig service deployed on the cluster namespace.
    - Connect to the cluster in your developer namespace (e.g. dev)
    - Open the Ig pod bash terminal `k exec -it <ig pod> -- /bin/bash`
    - Edit the route and add your changes or add your new route to `var/ig/config/routes/`
    - Edit the script and add your changes or add your new script to `var/ig/scripts/groovy/`
    - Test your route.
  - Build the IG image and deploy on your namespace.
    - By default, all namespaces deploy the IG image with tag `latest` so it's important create the IG image with your own tag to avoid override the image with the tag `latest`.
    - A make file is provided to build the IG image: from the project folder root run `make build-docker-ig tag=<yourtag>`
    - After create and push your image to `sbat-gcr-develop` repository:
      - Go to [argocd](https://argo.dev.forgerock.financial):
        - Change the property that defines the tag of IG image and sync the project. 

**Long cycle**
  - Create a PR or commit on an existing PR.
  - Wait until the new Ig image will be deployed on your namespace.
