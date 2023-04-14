In this article we are going to address the following questions;
- What is FAPI
- How does FAPI relate to various PSD2 and Open Banking initiatives?
- How does the Secure API Gateway use and enforce FAPI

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

