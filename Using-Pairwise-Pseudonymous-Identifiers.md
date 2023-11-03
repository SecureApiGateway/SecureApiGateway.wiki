# Overview of Pairwise Pseudonymous Identifiers

Description from the OIDC spec (https://openid.net/specs/openid-connect-core-1_0.html#SubjectIDTypes)
> pairwise <br />
>  This provides a different sub value to each Client, so as not to enable Clients to correlate the End-User's activities without permission.

This is in contrast to public sub values which are the same for all Clients. Pairwise identifiers are therefore more secure.

Support for pairwise identifiers can be determined by looking at the `subject_types_supported` field in the OpenID Connect configuration metadata:
```
"subject_types_supported": [
        "public",
        "pairwise"
]
```

# Registering a Client with pairwise subject_type
When a client does Dynamic Client Registration (DCR) they can choose to use pairwise by setting the `subject_type` field in the request.

## Pairwise with multiple redirect_uris values
As per the spec: https://openid.net/specs/openid-connect-core-1_0.html#PairwiseAlg pairwise identifiers may be computed using the redirect_uri. 

As SAPI-G is FAPI compliant, then at least 1 redirect_uri must be registered. When there is a single redirect_uri, then the host of this URI is used to compute the pairwise identifier.

### Multiple redirect_uris with the same host
If there are multiple `redirect_uris` but all have the same host, then this works with no additional configuration. The host is used as mentioned above.

### Multiple redirect_uris with different hosts
In this situation, the `sector_identifier_uri` must be configured as part of the DCR request. If this is not configured, then the Client will be unable to get `id_token` values from AM. In which case, they will see the following error:
```
{
    "error_description": "Subject Identifier must not be null.",
    "error": "invalid_client"
}
```

Configuring the `sector_identifier_uri` is documented here: https://openid.net/specs/openid-connect-registration-1_0.html#SectorIdentifierValidation

In short, the Client needs to host a json document which contains an array of their redirect_uris. The URI to this document must be provided in the `sector_identifier_uri` field in the registration. This URI needs to be accessible to AM which will fetch the document to validate the registration request.

