In the article [About Dynamic Client Registration](About-Dynamic-Client-Registration) we looked at the role a Trusted Directory plays in a high value, high security protected API ecosystem such as that of Open Banking. In this article we will look at the built in Trusted Directory that comes with the Secure API Gateway and how it may be used to to allow low friction, low security access to protected APIs. This can be extremely useful in certain situation, such as when developing a system, providing demo systems or encouraging developers to explore APIs before signing up with the ecosystem's real Trusted Directory.

**NOTE: The Secure API Gateway's Trusted Directory is not intended for use in production systems or in systems where access to the APIs must be restricted to the trusted ecosystem.**

## How a typical Trusted Directory works

In a production grade directory you, as a participant in the trusted ecosystem, would typically apply to the governing body for an account in the trusted directory. The governing body is the guardian of the ecosystem. They will perform the requisite background checks and or participant validation to ensure that no bad actors are entering the trusted ecosystem. Once the approval process has been completed, the participant will be granted access to the trusted directory. This then allows them to register their software and provide all the necessary information relating to that software. This will result in the trusted directory issuing a Software Statement for the registered software.

Once the Software Statement has been created it is then usually necessary for the participant to create a [Certificate Signing Request](https://www.rfc-editor.org/rfc/rfc4211) and upload it to the trusted directory where a public key will be created, signed and made available for download. The public key will be made available in JWKS form at a jwks_uri. This way the private key is kept by the client and can be protected using best key management practices, while the public key is available for other participants in the ecosystem to validate signatures etc against.  

The participant will need to create two sets of keys;  
a) Transport Keys - used for Mutual Authentication Transport Layer Security (MaTLS). This allows both client and server to identifiy and trust each other, based on their shared trust of the Trusted Directory in which the Software Statement is managed.  
b) Signing Keys - Used to create JSON Web Signatures used for authenticity, integrity and non-repudiation purposes.  

A Software Statement Assertion (SSA) is a JSON representation of the software statement signed by the Trusted Directory. It is in a JWS format. A Trusted Directory will also provide a secure mechanism to obtain an SSA for a specific Software Statement also.

## The Secure API Gateway's Trusted Directory

Because it is only for use in demonstration systems and for API providers to use during development of API systems the Secure API Gateway Trusted Directory works in a convenient but insecure way. In order to obtain the certificates and SSA necessary to perform Dynamic Client Registration and use the protected APIs you must;  
1. Obtain a Json Web Key Set (JWKS) containing private an public components for both a transport and a signing key ([rfc 7517](https://www.rfc-editor.org/rfc/rfc7517#section-5)) from the Secure API Gateway
2. Obtain x509 Transport And Signing key pairs. - Done by using the Secure API Gateway's convenience APIs.
3. Obtain an SSA signed by the Secure API Gateway. This is done by passing the JSON body of the Software Statement you wish to have signed, along with the JWKS issued by the Secure API Gateway in step 1. 

It should be noted that the software statements provided to the Secure API Gateway in step 3 are not stored. It is not possible to retrieve the Software Statement or Software Statement assertion. The Secure API Gateway is simply building an SSA using the provided Software Statement data and signing it with the provided jwks signing key. 