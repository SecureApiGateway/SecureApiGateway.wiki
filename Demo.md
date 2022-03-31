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
