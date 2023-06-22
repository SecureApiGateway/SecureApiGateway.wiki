In the article [Dynamic Client Registration](Dynamic-Client-Registration), we looked at the role a Trusted Directory plays in a high value, high security protected API ecosystem such as that of Open Banking. In this article, we will look at the built in Trusted Directory that comes with SAPI-G and how it can be used to allow low friction, low security access to protected APIs. This can be extremely useful in certain situations, such as when developing a system, providing demo systems or encouraging developers to explore APIs before signing up with the ecosystem's real Trusted Directory.

> **NOTE**: The Secure API Gateway's Trusted Directory is not intended for use in production systems or in systems where access to the APIs must be restricted to a trusted ecosystem.

## How does a typical Trusted Directory work?

In a production-grade directory, you, as a participant in the trusted ecosystem, would typically apply to the governing body for an account in the Trusted Directory. The governing body is the guardian of the ecosystem. They will perform the requisite background checks and/or validate participants to ensure no bad actors are entering the trusted ecosystem. Once the approval process has been completed, you will be granted access to the Trusted Directory, and can proceed to register your software and provide all the necessary information relating to that software. This will result in the Trusted Directory issuing a Software Statement for the registered software.

Once the Software Statement has been created, it is usually necessary for the participant to create a [Certificate Signing Request](https://www.rfc-editor.org/rfc/rfc4211) and upload it to the Trusted Directory where a public key will be created, signed and made available for download. The public key will be made available in JWKS form at a jwks_uri. This way the private key is kept by the client and can be protected using best key management practices, while the public key is available for other participants in the ecosystem to validate signatures etc against.  

The participant will need to create two sets of keys:  
* Transport Keys - used for Mutual Authentication Transport Layer Security (MaTLS). This allows both client and server to identify and trust each other, based on their shared trust of the Trusted Directory in which the Software Statement is managed.  
* Signing Keys - used to create JSON Web Signatures, which are used for authenticity, integrity and non-repudiation purposes.  

A Software Statement Assertion (SSA) is a JSON representation of the software statement signed by the Trusted Directory. It is in a JWS format. A Trusted Directory will also provide a secure mechanism to obtain an SSA for a specific Software Statement.

## SAPI-G's Trusted Directory

SAPI-G's Trusted Directory works in a convenient but insecure way because it is only intended for use in demonstration systems and for API providers to use when developing API systems. In order to obtain the certificates and SSA necessary to perform Dynamic Client Registration and use the protected APIs you must:  
1. Obtain a JSON Web Key Set (JWKS) with private and public components for both a transport and a signing key ([rfc 7517](https://www.rfc-editor.org/rfc/rfc7517#section-5)) from SAPI-G.
2. Obtain x509 Transport and Signing key pairs using SAPI-G's convenient APIs.
3. Obtain a SSA signed by SAPI-G. This is done by passing the JSON body of the Software Statement you wish to have signed, along with the JWKS issued by SAPI-G in step 1. 

It should be noted that the Software Statements provided to SAPI-G in step 3 are not stored. It is not possible to retrieve the Software Statement or SSA. SAPI-G simply builds an SSA using the provided Software Statement data and signs it with the provided JWKS signing key. 

See [Trusted Directories](Trusted-Directories) for further information.