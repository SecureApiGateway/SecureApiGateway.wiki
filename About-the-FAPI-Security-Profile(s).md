In this article we are going to address the following questions;
- What is FAPI
- How does FAPI relate to various PSD2 and Open Banking initiatives?
- What is FAPI conformance?
- How does the Secure API Gateway use and enforce FAPI?

# What is FAPI?
FAPI has an air of mystique around it that has been brought about because it is often talked about in the same way as a standard or a protocol. "Supports FAPI", for example. However, FAPI is not a standard, nor is it a protocol. 

FAPI is managed by the OpenID FAPI Working Group, who describe their aims thus;

> In many cases, Fintech services such as aggregation services use screen scraping and stores user passwords. This model is both brittle and insecure. To cope with the brittleness, it should utilize an API model with structured data and to cope with insecurity, it should utilize a token model such as OAuth [RFC6749, RFC6750].
>
> This working group aims to rectify the situation by developing a REST/JSON model protected by OAuth. Specifically, the FAPI WG aims to provide JSON data schemas, security and privacy recommendations and protocols to:  
>     - enable applications to utilize the data stored in the financial account,  
>     - enable applications to interact with the financial account, and  
>     - enable users to control security and privacy settings.  
>
> Both commercial and investment banking account as well as insurance, and credit card accounts are to be considered.

However, they also state;
> FAPI was previously known as the Financial-grade API but there was consensus within the working group to update the name to just FAPI to reflect that the specification is appropriate for many high-value use-cases requiring a more secure model beyond just financial services.

After working with the FAPI and it's forerunner, the UK Open Banking security profile, for more than five years now, I have come to see FAPI as this;
> FAPI is an opinionated way of employing a number of related security specifications with the aim of allowing access and interaction with high value data via a highly secure API.  

This is taken from the [Financial-grade API Security Profile 1.0 - Part 2: Advanced](https://openid.net/specs/openid-financial-api-part-2-1_0.html) document:  
> The Financial-grade API is a highly secured [OAuth](https://tools.ietf.org/html/rfc6749) profile that aims to provide specific implementation guidelines for security and interoperability. The Financial-grade API security profile can be applied to APIs in any market area that requires a higher level of security than provided by standard OAuth or [OpenID Connect](http://openid.net/specs/openid-connect-core-1_0.html).

# How does FAPI relate to various PSD2 and Open Banking initiatives?

The FAPI Security Profile was born out of the UK Open Banking specification's Security Profile work, and similar work being done under the guise of the Payment Services Directive 2 (PSD2) outside of the UK. Existing specifications used for API authorization such as OAuth2 and OpenID Connect are highly flexible specifications that aim to cater for a range of API usages, from the highly convenient but insecure, to highly secure and expensive to implement and difficult to use.  

The UK Open Banking security profile, the FAPI Security Profiles and other similar profiles all seek to tailor existing specifications to meet the needs of the ecosystem they are aiming to protect. Those needs are for a highly secure API reflecting the high value of the data access and interactions possible via the APIs. These security profiles are inherently complex, expensive to implement and difficult for clients to use, but that is the price that must be paid for the levels of security required.

Currently there are a number of Profiles implemented across the world. OpenID are looking to unite these ecosystems with the publication of the FAPI 2.0 Security Profile. Currently this is still in Draft, and is not widely implemented. As of July 2022 OpenID recommend that; 

> ...for ecosystems looking to implement open banking/finance before the end of 2022, we recommend the following is adopted as the official security profile:  
> ● FAPI 1 Advanced.  
> ● Mandating the PAR option within FAPI 1 Advanced (to enable an easier migration path to FAPI 2) as the method for parameter passing for authorization grants  

As FAPI 2.0 is still in Draft, we must assume that this advice is still relevant today.

For a really great overview of the different Security Profiles used by different ecosystem and recommendations for new ecosystems OpenID have published [this document](https://openid.net/wordpress-content/uploads/2022/08/OIDF_FAPI-Profiles-Comparisons_2022-07-27.pdf). 

# What is FAPI Conformance?

As explained earlier, FAPI is not a specification, it is a Security Profile that must be implemented. Identity and Access Management tools such as ForgeRock's Identity Manager are specification based. As such it is possible to configure Identity Manager as an authorization server according to a specific Security Profile. 

FAPI conformance then is a certification against an implementation of an API to say that it conforms to a specific Security Profile. To confuse matters more, there are 'add ons' to base level Security Profiles that an implementation can also be certified for. For example it is possible to achieve certification for the Financial-grade API (FAPI) 1.0 Final profile, with the following 'add ons';

FAPI Adv. OP with MTLS  
FAPI Adv. OP with MTLS, PAR  
FAPI Adv. OP with Private Key  
FAPI Adv. OP with Private Key, PAR  
FAPI Adv. OP with MTLS, JARM  
FAPI Adv. OP with Private Key, JARM  
FAPI Adv. OP with MTLS, PAR, JARM  
FAPI Adv. OP with Private Key, PAR, JARM  

Where:  
MTLS is Mutual Transport Layer Security ([rfc 8705](https://www.rfc-editor.org/rfc/rfc8705))  
PAR is Pushed Authentication Request ([rfc 9126](https://datatracker.ietf.org/doc/html/rfc9126))   
JARM is JWT Secured Authorization Response Mode for OAuth 2.0 ([OpenID OAuth2 JARM specs](https://openid.net/specs/oauth-v2-jarm-final.html))  
Private Key is the JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants ([rfc 7523](https://www.rfc-editor.org/rfc/rfc7523))  

### A word of caution around FAPI Conformance
FAPI conformance shows that it is _possible_ to build a system that can demonstrate conformance with the FAPI security profile. It makes no guarantees that the system that has certification can _only_ be used in a way that conforms to the Security Profile. This is an important distinction. The next section explains the importance of the Dynamic Client Registration endpoint.

#### The FAPI Conformance Suite does not test Dynamic Client Registration
In order to run the FAPI Conformance suite of tests it is necessary to create two clients in the system to be tested. This is done using [Dynamic Client Registration](About-Dynamic-Client-Registration). Once to two clients have been created, the FAPI conformance suite is configured with the necessary details and key pairs for the conformance suite to exercise the API as those two pre-registered clients.   

This means that Dynamic Client Registration is not tested. The configured system may have absolutely no controls and restrictions around the Dynamic Client Registration endpoint, and it may be entirely possible for a client to register a client that results in an OAuth2 client that does not comply with the FAPI Security Profiles at all! For example, the [Financial-grade API Security Profile 1.0 - Part 1: Baseline](https://openid.net/specs/openid-financial-api-part-1-1_0.html#authorization-server) states that the token_endpoint_auth_method must be either tls_client_auth or private_key_jwt. However, it may still be entirely possible for a client of the system under test to perform a successful Dynamic Client Registration that results in a client able to perform authorization using no or insecure authentication methods.  The analogy here is that you maybe checking the security of a house by trying to get in the heavily secured front door, while around the back of the house there is an unlocked door that is wide open.

- How does the Secure API Gateway use and enforce FAPI?

The Secure API Gateway offers a route that handles client requests for the Dynamic Client Registration endpoint. That route uses a set of filters that perform a number of checks that are necessary to enforce the FAPI Security Profiles. In fact Dynamic Client Registration is one of the most complex endpoints supported by an Open Banking system. 

The Secure API Gateway performs a number of checks to ensure the request results in a FAPI compliant client.
- validates both the SSA and the Registration Request JWT passed to the /register endpoint using the jwks_uris for the Trusted Registry that issued the SSA, and the jwks_uri offered by that Trusted Directory to check signatures for that specific Software Statement. See [About Dynamic Client Registration](About-Dynamic-Client-Registration) for more details about this.
- Checks that the registration request data contains FAPI compliant values and rejects the request if not. e.g. if the registration request jwt payload `token_endpoint_auth_method` field has a value of `none` the request will be rejected. 

When building routes to protect APIs, there are filters available to help quickly build FAPI compliant endpoints, for example there is a filter that will validate the TLS certificate against the Trusted Directory to ensure that the certificate is still associated with the client. Another filter check that the access_token was issued to the same client that the certificate is issued to. Using these filters it is possible to quickly build APIs that adhere to the FAPI Security Profile offering a high level of security. 





