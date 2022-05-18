Conceptually each deployment requires a number of digital certificates. Some are used for SSL transport layer encryption and identification, and some are used to sign payloads to provide integrity and non-repudiation.

We have two different categories of endpoints in the system: [Open Banking APIs](#open-banking-apis), and other APIs and UIs ([Non-Open Banking APIs](#non-open-banking-apis)). Each are protected by different certificates.

## Open Banking APIs
The Open Banking APIs are protected by certificates issued and signed by the [Open Banking Implementation Entity](https://www.openbanking.org.uk/). These certificates are created by uploading certificate signing requests to the Open Banking Directory. In the case of an Open Banking sandbox/test facility, the CSRs will be uploaded and signed by the Open Banking tests directory (the directory sandbox). The Root and intermediate certificates for this test directory can be found [here](https://openbanking.atlassian.net/wiki/spaces/DZ/pages/252018873/OB+Root+and+Issuing+Certificates+for+Sandbox).

There are a number of different certificates that can be created (by uploading CSRs) by the Open Banking Test directory:

* **Transport Certificates**: These are essentially SSL certificates. They are used to identify the entities involved and allow the creation of a secure Mutual Authentication TLS connection between them. There are two types available from the Open Banking Directory: 
    * **OB Transport certificates (legacy)**: The OB Transport certificate is issued to a specific Software Statement that belongs to an organisation in the Open Banking directory. This means it could be used to identify a specific application provided by a Third Party Provider (TPP).
    * **OBWAC certificates**: The OBWAC certificate is a copy, or test version, of an eIDAS certificate and only identifies the Organisation that is connecting.

* **Signing Certificates**: These are used to create digital signatures for API usage, specifically in the PISP or payment initiation APIs. Again there are two types of these certificates available from the Open Banking directory: 
    * **OB Signing certificates (legacy)**:
    * **OBSeal certificates**: OBSeal certificates can only be associated with a single Software Statement in the Open Banking directory, so may be used to identify the specific application that is initiating payment.

See [Open Banking Directory Usage - eIDAS release (Production) - v1.9](https://openbanking.atlassian.net/wiki/spaces/DZ/pages/1322979574/Open+Banking+Directory+Usage+-+eIDAS+release+Production+-+v1.9) for further information.

## Non-Open Banking APIs
These APIs and UIs need to be protected with a standard SSL certificate issued by a trusted provider. This allows HTTPS connections for all UIs and other endpoints. 

