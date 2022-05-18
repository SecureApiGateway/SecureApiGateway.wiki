Conceptually each deployment requires a number of digital certificates. Some are used for SSL transport layer encryption and identification, and some are used to sign payloads to provide integrity and non-repudiation.

We have two different categories of endpoints in the system: [Open Banking APIs](#open-banking-apis), and other APIs and UIs ([Non-Open Banking APIs](#non-open-banking-apis)). Each are protected by different certificates.

## Open Banking APIs
The Open Banking APIs are protected by certificates issued and signed by the Open Banking Implementation Entity. These certificates are created by uploading certificate signing requests to the Open Banking Directory. In the case of an Open Banking sandbox/test facility, the CSRs will be uploaded and signed by the Open Banking tests directory (the directory sandbox). The Root and intermediate certificates for this test directory can be found [here](https://openbanking.atlassian.net/wiki/spaces/DZ/pages/252018873/OB+Root+and+Issuing+Certificates+for+Sandbox).

There are a number of different certificates that can be created (by uploading CSRs) by the Open Banking Test directory:

* **Transport Certificates** These are in essence SSL certificates. They are used to identify the entities involved and allow the creation of a secure Mutual Authentication TLS connection between them. There are two types available from the Open Banking Directory: 
    * OBTransport certificates (legacy): The OBTransport certificate is issued to a specific Software Statement that belongs to an organisation in the Open Banking directory. This means it could be used to identify a specific application that a Third Party Provider (TPP) is providing.
    * OBWac certificates (newer): The OBWac certificate is a copy, or test version, of an eIDAS certificate and only identifies the Organisation that is connecting.

* ** Signing Certificates** These are used to create digital signatures for API usage, specifically in the PISP or payment initiation APIs. Again there are two types of these certificates available from the Open Banking directory. The OB Signing certificates are the 'legacy' version and the newer version is the OBSeal certificates. OBSeal certificates can only be associated with a single Software Statement in the Open Banking directory, so may be used to identify the specific application that is initiating payment. 

## Non-Openbanking APIs.
These APIs and UIs need to be protected with a standard SSL cert issued by a trusted provider. This will allow HTTPS connections for all UIs and other endpoints. 

