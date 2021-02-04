Conceptually each deployment will require a number of digital certificates. Some are used for SSL transport layer encryption and identification, and some are used to sign payloads to provide integrity and Non-repudiation.

We have two different categories of endpoints in the system, open banking apis, and other APIs and UIs. Each are protected by different certificates.

## Open Banking APIs
The open banking apis are protected by certificates issued and signed by the Open Banking Implementation Entity. These certificates are created by uploading certificate signing requests to the Open Banking Directory. In the case of an open banking sandbox/test facility, the CSRs will be uploaded and signed by the open banking tests directory (the directory sandbox). The Root and intermediate certificates for this test directory maybe found [here](https://openbanking.atlassian.net/wiki/spaces/DZ/pages/252018873/OB+Root+and+Issuing+Certificates+for+Sandbox).

There are a number of different certificates that can be created (by uploading CSRs) by the Open Banking Test directory;

**Transport Certificates.** These are in essence SSL certificates. They are used to identify the entities involved and allow the creation of a secure Mutual Authentication TLS connection between them. There are two types available from the OB Directory. The 'legacy' OBTransport certificates, and the newer OBWac certificates. There are fundamental differences betweent them in that an OBTransport cert was issued to a specific Software Statement that belonged to an organisation in teh Open Banking directory, and hence could be use to identify as specific application that a Third Party Provider (TPP) might provide. The OBWac however is a copy, or test version of an eIDAS certificate, and identifies only the Organisation that is connecting. 

**Signing Certificates.** These are used to create digital signatures for api usage, specifically in the PISP or payment initiation APIs. Again there are two types of these certificates available from the Open Banking directory. The OB Signing certificates are the 'legacy' version and the newer versions are the OBSeal certificates. OBSeal certificates can only be associated with a single Software Statement in the Open Banking directory, so may be used to identify the specific application that is intitiating payment. 

## Non Openbanking APIs.
These APIs and UIs need to be protected with a standard SSL cert issued by a trusted provider. These will allow https connections for all UIs and other endpoints. 

