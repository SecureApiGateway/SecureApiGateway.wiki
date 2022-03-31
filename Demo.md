# Secure Banking Tool kit Demo

## Introduction
The toolkit provides the features and tools to do a demo for customers.

### Pre-requisites and tools
- Have [postman client](https://www.postman.com/downloads/) installed.
- Have internet access.

#### Let's go
**Step 1: import the postman collection into postman client**
 - Got to [Secure Banking Access Toolkit - Demo](https://postman.nightly.forgerock.financial/) published postman collection.
 - At the top of the website click run in postman and import the collection into it.
![demo-1](images/demo/demo-1.png)

**Step 2: Setup environment**

Before running the examples, you will need to load all the environment variables related to the ASPSP. Instead of having them hardcoded, we choose to load them from the discovery endpoints.

What you need to do is to simple call the two discovery endpoints. This will load your environment to be ready to use the examples!
> Make sure that the environment is `SBAT Demo`
![environment](images/demo/demo-2.png)

On the request folder `Setup environment` run the below request to initialize the environment values.
  - Request: `AS discovery`: Call the AS discovery endpoints. This will load all the AS endpoints and constants into your postman environment
  - Request: `RS discovery`: Call the RS discovery endpoints. This will load all the OB endpoints into your postman environment

**Step 3: Prepare the onboarding (provisioning)**

On the request folder `Test Directory Provisioning` run the below request to prepare the onboarding properties.
  - Request: `Issue Certificate`: Get a JSON object that represents a set of JWKs. (JWK is a JSON object that represents a cryptographic key. The members of the object represent properties of the key)
  - Request: `Get TSL cert from JWKs`: Get the tls certificate for demo purposes from the previous JWKs
```shell
-----BEGIN CERTIFICATE-----
MIIFfzCCA2egAwIBAgIQTM402fMe1ip47mh4jtErXjANBgkqhkiG9w0BAQsFADAm
MSQwIgYDVQQDDBtUZXN0IFNlY3VyZSBCYW5raW5nIFJvb3QgQ0EwHhcNMjIwMzMw
MTAzODMyWhcNMjMwMzMwMTAzODMyWjBEMRUwEwYDVQQDDAxBY21lIEZpbnRlY2gx
KzApBgNVBGEMIlBTREdCLUZGQS01ZjU2M2U4OTc0MmIyODAwMTQ1YzdkYTEwggEi
MA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQC9BdMFEn6k/Kri/wg7IqVGOZV6
/b7G1gpyzqX/hZKww9Z6n9+Nm9v6b3/axF703TXG7JFEiqx50UDAY07P3yVw3J6g
bFbkeWWVI+xwMHOWZaUd0+giouGQRZSejXebiQ6CmXbHcIEj4znBCLHp+fvmo7PI
1Y5Wn/ufEP5Dv7fdDrfQ8R5/ChUytYRAeeAkByD7CsmJhAeeGJ3QzguOYKT6VnJo
+3pHQJ3SDr2a5anWE2w32FKOHg2mWj2XxJIEF1FLPfLya0fY1E6eKkqXqC9FV35K
bvhrMx3Vf/cnJn4ZbWKTLydP0H2Qa3VZqdvYKpXTubQoX7tGJ0XJTewkc8wnAgMB
AAGjggGJMIIBhTAMBgNVHRMBAf8EAjAAMFYGA1UdIwRPME2AFGAtnQoPDZDO/Lsf
e6WGHY6l4LVUoSqkKDAmMSQwIgYDVQQDDBtUZXN0IFNlY3VyZSBCYW5raW5nIFJv
b3QgQ0GCCQDzZXhgPta6gDAdBgNVHQ4EFgQUp2dXF1Ni3429BGWSDqYNfu4OGxYw
CwYDVR0PBAQDAgeAMBMGA1UdJQQMMAoGCCsGAQUFBwMCMIHbBggrBgEFBQcBAwSB
zjCByzAIBgYEAI5GAQEwEwYGBACORgEGMAkGBwQAjkYBBgMwCQYHBACL7EkBAjCB
ngYGBACBmCcCMIGTMGowKQYHBACBmCcBBAweQ2FyZCBCYXNlZCBQYXltZW50IElu
c3RydW1lbnRzMB4GBwQAgZgnAQMME0FjY291bnQgSW5mb3JtYXRpb24wHQYHBACB
mCcBAgwSUGF5bWVudCBJbml0aWF0aW9uDB1Gb3JnZVJvY2sgRmluYW5jaWFsIEF1
dGhvcml0eQwGR0ItRkZBMA0GCSqGSIb3DQEBCwUAA4ICAQA3HEi+GeV510G2+ln5
XhpULCg4iSFcvhwzefwESHsPvSmklJjSjuE3/jwrcMYgWwt1/s2DT/Pda1IkFIEL
Wu4WuaSxG1dCrpRd2nyUTb5GhsojLM/D/M1T2Vx8ADSwhPjGv4NsF1G91NkvcM+U
YS7NgaV0qMWfeXU/kW8DbYTk8Gsa4ycDfXvl6L5mF4/NBjoBHnBZVEStMLIWlfnk
tD3BgCC3ORcHXom/fO1pX8EOLCH5SDpQBrxgInTijnQYwY8/M0CIEpPt+MuXXAcN
kaj24CnNUK4qiN/kE9sKKVCUSW9E2VEzZTi9l3UwQCGBg3s21oTOWVM61IFD6OBn
MxCCZo0IO5Ehe7HSgxJ2AMQk7+e+jOJ6PcqIY+WO8mkhehtyq78Dg9mYnNnKuGbf
ga1XphpfA96TsHBLbZjjJKjbh95x8B5oJD1aRluRApNG+aWVavMKXBU/d2pzl0IJ
GCRuf/Yz4VVoEVlg5b+J2U32H9P65OMu+zrd5n8mzUtylg//5Xpx/8azMsimhprP
VKILjQGDa0SH8Cl4wA5hQgvI3si7Jm3lUcY6oa8orWNLPO2Ug332zVutuhbwPBuS
5UG8D0RdFxIYXyo4FipYOsOASwreJek02VY9IeJoj+2XL6iuujUIJkJRlhLgI2V4
5+emZVB5f0XDSlRdgMCknHiivQ==
-----END CERTIFICATE-----
-----BEGIN RSA PRIVATE KEY-----
MIIEpAIBAAKCAQEAvQXTBRJ+pPyq4v8IOyKlRjmVev2+xtYKcs6l/4WSsMPWep/f
jZvb+m9/2sRe9N01xuyRRIqsedFAwGNOz98lcNyeoGxW5HlllSPscDBzlmWlHdPo
IqLhkEWUno13m4kOgpl2x3CBI+M5wQix6fn75qOzyNWOVp/7nxD+Q7+33Q630PEe
fwoVMrWEQHngJAcg+wrJiYQHnhid0M4LjmCk+lZyaPt6R0Cd0g69muWp1hNsN9hS
jh4Nplo9l8SSBBdRSz3y8mtH2NROnipKl6gvRVd+Sm74azMd1X/3JyZ+GW1iky8n
T9B9kGt1Wanb2CqV07m0KF+7RidFyU3sJHPMJwIDAQABAoIBACKVqTl5W9CmJkIo
NYJUYXcK3C3HtZs92GWPJ9Irx14uRtTi4Y1QYhxdQEBvw4v72XYPHLk0wj/7qGRL
B0WDZ59Rzng9ulxNVefGzeDtDIkNCfv+JLAJq0mxYXLtIWBE4HHG0HPHQumlDpEi
HSNZSNy3QRLS+BsjZG+DNXKB5os8cDRc+8qiFEhaF37Oz4SbmCCgsfUMVFx6p9MB
CY7F6kuotKL7OFQDG5d+q8IyNlMHfWV76tqi6BVSVhq/kQ7h+h1HPlzfobwlbv9C
nR6hm338JrJZ1ng3RHMV8iBScp/muW3Y6/AB8AMfISgKcAi2EtD8FhaYUICNy0Wo
x3zEZtECgYEA9I+hFQB2IcaQexjsc/m9Za3ywtIwZjqoNQiFgSQGjqjAOlFPzhqR
IhIQ42nO+j8yS9RAGJDt1hYJxEic7DuijVuB7EAAmHTR1HzJ2sD3bCzosl/O7lrp
1Fb8e48A5LJYghFUWYD2Ut1mYneMDuPF2vDa9GwjrET3geeM/UxzmGkCgYEAxd0u
IYq/9COc6mRpsrdBXkx1CGh/r82m1/odndN3SqewTTwo4T57RXeRq3X7y8PuNF9h
0jgpDLXxvNtSAkJA3Xx2MzqrGr1qyXMhtFJ1XZaHlwYBRJ+skZVZVawTLQajnJUw
kaAvahAZlaT1jjSsjy7P0v/L83z2uTKPUGCTLg8CgYBgcNNg6NGs+BS5tlZoVa+u
jS4STbjwV2lFoJqlFoPPdhR36uDBshBRkzY9t9f7LziyVn0AMwbXSdGIKepX7hxo
ChHuDD8v38FvPdaMAVSQwBTzYnzD2e4j4jmmr/n2Na5ZfGP697QrcUuSwPnmVUQM
1rZBdPOMV5YTEDC1IpTjIQKBgQCGP4W3OF75FNi4qByXJ4NwqcuWQuCvtYcIbyl9
FieQPap/HNxXx374KSJrBYgsPun2GulSKsyfVSuJif1gjvdXz8SbCaliYTZ9LGKn
6HK9Zw7kRyzBFN2PgZe1ayUvnZuQ+CCWDetduULCp8P8En0qQQa9ENWehSEZktZu
ILh7vQKBgQDaDVbhs8w4TgCWQTofD4AazXkh3QFhDLX7yEDAeek3EEz79PSmEgmx
m4QEClWE4xW2o2lT5/+OBiz7mfxcq2yrtGsYs/CoWca5lYJnnWBewPfWXDdujD0N
fQMs601+V4OOGTLh4RdL70UCNwZOplW3jIQ5DekvvfLi+Fg8MVWyzA==
-----END RSA PRIVATE KEY-----
```
With the response obtained from the request, create the below files:
- **demoCertificate.pem**: content from `-----BEGIN CERTIFICATE-----` to `-----END CERTIFICATE-----` header and footer included
- **demoKey.key**: content from `-----BEGIN RSA PRIVATE KEY-----` to `-----END RSA PRIVATE KEY-----` header and footer included
- Add the certificate and the key to postman
  - In the postman settings select certificates tab and `add certificate` in the top.
  ![cert settings-1](images/demo/demo-7.png)
  - Host: `https://*.nightly.forgerock.financial`
  - CRT File: add the .pem file created
  - KEY file: add the .key file created
  - Click `Add` button

_Carry on with the next request_
- Request: `Generate SSA`: Obtain the Software Statement Assertion
- Request: `Generate registration JWT`: Retrieve the JWT for onboarding.

**Step 4: Onboarding**

_Check the sequence of Onboarding events_ [Here](Open-Banking-sequence-diagrams-—-Onboarding)

On the request folder `Onboarding` Run the below request to register you new client
- Request: `TPP Dynamic registration`: the response will be a json that represents the client registration data.

**Step 5: Accessing the accounts resources**

_Check the sequence of Account access flow_ [Here](Open-Banking-sequence-diagrams-—-Account-access)

On the request folder `Accounts Flow` run the below requests to gain access to the account resources.
- `Access Preparation`
  - Request: `Generate client credential JWT`: Obtain the credentials JWT
  - Request: `OpenAM-OAuth2-ClientCredentials`: Obtain an access token for authorization
  - Request: `Create Account Access Intent`: Create a new account access intent
  - Request (Optional): `Get Account Access Intent`: Get the account access intent created
  - Request (Optional): `Delete Account Access Intent`: Delete the account access intent created

**Step 6: Authorize the consent by user**

On the folder `Auth & Consent` run the below request:
- Request: `Generate Redirect URL - Visualize`: to generate the URL to redirect the bank user (psu) to authorize/reject the consent created by the TPP.
  - After run that request:
    - In postman client in the response section select the visualize button.
    ![visualize-url](images/demo/demo-3.png)
    ![visualize-url](images/demo/demo-4.png)
    - Copy the content and paste it into your browser.
    - Login in with the user `psu4test` and the password `0penBanking!` and accept the consent.
    - After accept the consent the platform redirects to your redirect url set in your register.
    like as `https://myredirecturl.com#code=*****************************&tokenId=*******`
    - Copy the value of the parameter `code` and save it for the next step.

**Step 7: token Exchange**

On the folder `Token Exchange`:
- Request: `Generate client credential JWT`: generate the client credentials
- Request: `Exchange code`, paste the value of the property `code` copied en the latest step (step 6) and run the request to obtain the access token.
![exchange code](images/demo/demo-5.png)

**Step 8: accessing the account bank user (psu) resources**

Now with the access token obtained from the step 7 you can access the account resources of the bank user (psu).

On the folder `Data access`:
- Run any query to obtain the resource data of the bank user from the bank.
