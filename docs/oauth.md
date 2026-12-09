# OAuth
The OAuth2.0 authorization_code grant is supported by the Evaluation API and can be used to allow self-service installation
of integrations.

The Api connector should implement the following endpoints in the API connector:
- AuthorizationEndpoint 
- TokenEndpoint
- DeauthorizationEndpoint

These will typically be simple proxy endpoints that route the request on to a backend OAuth service managed by the partner. 

The workflow for granting the Evaluation API access to the PartnerApp's resources works as follows:

- When an ATS customer subscribes to a partner integration, we will need to get their authorization details in order to access their data in the Partner's API on their behalf. 
- This is done by redirecting an admin user from the customer to the Authorization endpoint (which is managed by the Partner), with `client_id`, `response_type=code`, `redirect_uri`, `state` and, when your app has scopes configured, `scope` in the query string.
- At the authorization endpoint, the customer's user will authenticate themselves, as well as grant the Talentech app the required permissions.
- Once done, the user must be redirected back to the EvaluationApi's redirect_uri, with the authorization `code` and the unchanged `state` as query string parameters.
- When the user hits the Evaluation API's redirect_uri endpoint, an API call will be made to exchange the authorization code for a token.

The {evaluation_api_redirect_uri} is a parameter that should be validated by the partner api. The URL is as follows:
https://evaluation.talentech.io/Customers/OAuth/Callback

We currently support the following token types: "Refresh token" and "Fixed token". 
- Refresh tokens are tokens we will use to retrieve new access tokens from the partner if the existing access token is about to expire. Your token endpoint must return `access_token` and `refresh_token`, and the access token must be a JWT with an `exp` claim. We send it as `Authorization: Bearer <access_token>`, and `Auth` is `null`. Before the access token expires, we call your token endpoint with `grant_type=refresh_token`, `refresh_token`, `client_id` and `client_secret`. That response must also contain both `access_token` and `refresh_token` (the refresh token may be the same as before).
- Fixed tokens are permanent tokens that will be stored and used as-is. An example of this would be an API key. We send the same JSON your token endpoint returned in the `Auth` property of every call we make to you, so that response must be valid JSON. No Authorization header is sent.

When a customer disconnects the integration, we call your deauthorize endpoint. For a Fixed token app this is a JSON body with `TriggeredBy`, `Auth`, `ClientId` and `ClientSecret`. For a Refresh token app it is a form post with `token` (the refresh token) and `token_type_hint=refresh_token`, authenticated with HTTP Basic (`client_id:client_secret`). The response is not used.

Please note that the samples in the repository currently implement the Fixed token mode.

## Authorization and token flows
This diagram shows the OAuth flows for the `FixedToken` and `RefreshToken` authentication types: connecting a customer, renewing the access token and revoking access. It does not cover `ClientCredentials`, see [Client credentials](client-credentials.md).

```mermaid
sequenceDiagram
    actor Admin as Customer's admin user
    participant E as Evaluation API
    participant C as API Connector
    participant A as Partner's auth service
    Note over Admin,A: Setting up an integration
    Admin->>E: Click Connect in the Evaluation API
    E-->>Admin: Redirect to the partner's authorization endpoint with response_type, client_id, redirect_uri, state and scope
    Admin->>A: Browser follows redirect
    A->>Admin: User authenticates and grants Talentech access
    A-->>E: Redirect back with the original state and a one-time code
    Note over E,C: Token exchange
    E->>C: POST /authorization/token with grant_type=authorization_code, code and redirect_uri
    C->>A: POST to the partner's internal token endpoint
    A-->>C: TokenResponseDto
    C-->>E: TokenResponseDto
    alt FixedToken
        Note over E: Store the response as Auth and send it with every call
    else RefreshToken
        Note over E: Store the access token and the refresh token
    end
    Note over E,A: Renewing the access token (RefreshToken)
    E->>E: Decode the access token and check the exp claim
    E->>C: POST /authorization/token with grant_type=refresh_token, refresh_token, client_id and client_secret
    C->>A: POST to the partner's internal token endpoint
    A-->>E: access_token and refresh_token
    Note over E: Store the new access token, and the refresh token if a new one is returned
    Note over Admin,A: Revoking access
    Admin->>E: Revoke the integration
    alt FixedToken
        E->>C: POST /authorization/deauthorize with a JSON body (TriggeredBy, Auth, ClientId and ClientSecret)
    else RefreshToken
        E->>C: POST /authorization/deauthorize with token and token_type_hint=refresh_token, using HTTP Basic
    end
    C->>A: Forward to the partner's internal token endpoint
    A->>A: Clean up and invalidate the token
    E->>E: Delete the stored auth details
```
