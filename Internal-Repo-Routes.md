Internal repo routes include the following:
* [60 - Internal Repository Route for Remote Consent Service](#60---Internal-Repository-Route-for-Remote-Consent-Service)

## 60 - Internal Repository Route for Remote Consent Service

* Protected system: Identity Cloud or IDM
* Resources protected by the route: `/repo `
* Filters chain:

| Filter name                                                                             | Type | Applies on | Description                                                                           |
|-----------------------------------------------------------------------------------------|------|------------|---------------------------------------------------------------------------------------|
| [SwitchFilter](https://backstage.forgerock.com/docs/ig/7.3/reference/SwitchFilter.html) | OOTB | Request    | Fetches the required details from Identity Cloud or IDM using the associated handlers |
* Associated handlers:

| Handler name                                                                                                                       | Type       | Applies on | Description                                                 |
|------------------------------------------------------------------------------------------------------------------------------------|------------|------------|-------------------------------------------------------------|
| [RepoApiClient](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#RepoApiClient) | Scriptable | Request    | Fetches OAuth 2.0 client details from Identity Cloud or IDM |
| [RepoConsent](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#RepoConsent)     | Scriptable | Request    | Fetches Open Banking consent from Identity Cloud or IDM     |
| [RepoUser](https://github.com/SecureApiGateway/SecureApiGateway/wiki/IG-ScriptableHandlers#RepoUser)           | Scriptable | Request    | Fetches user information from Identity Cloud or IDM         |
