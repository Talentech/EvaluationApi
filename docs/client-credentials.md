> **DRAFT, not for publishing yet.** Sections marked **TBC** describe behaviour that the repository does not define. Resolve every TBC with Talentech and remove this note before publishing.

# Client credentials

This guide is for partners whose app uses the `ClientCredentials` authentication type. Each partner app uses one of three authentication types, set in its configuration:


For `FixedToken` and `RefreshToken`, see [OAuth](oauth.md). This guide covers `ClientCredentials`, and how a tenant can have several integrations of your app, each with its own credentials.

Read the [README](../README.md) first. It covers the components, the invitation flow and the endpoints your connector must implement.

## Contents

1. [Key terms](#key-terms)
2. [How the credentials are used](#how-the-credentials-are-used)
3. [Prerequisites](#prerequisites)
4. [Step 1: Store the credentials](#step-1-store-the-credentials)
5. [Step 2: Get an access token for posting results](#step-2-get-an-access-token-for-posting-results)
6. [Step 3: Post results to the Evaluation API](#step-3-post-results-to-the-evaluation-api)
7. [Step 4: Cache and refresh the token](#step-4-cache-and-refresh-the-token)
8. [Step 5: Handle errors](#step-5-handle-errors)
9. [Inbound calls and your token service](#inbound-calls-and-your-token-service)
10. [Multiple integrations per tenant](#multiple-integrations-per-tenant)
11. [Security practices](#security-practices)
12. [Troubleshooting](#troubleshooting)
13. [Integration checklist](#integration-checklist)

## Key terms

| Term | Meaning |
|---|---|
| **Partner app** | Your application as registered with Talentech. It has one authentication type. |
| **Outbound client** | The client credentials client from Talentech ID that your connector uses to get tokens for posting to `/v1/Results`. It is separate from the instance credentials. |
| **Instance credentials** | The `client_id` and `client_secret` added for one tenant integration in `ClientCredentials` mode. The Evaluation API uses them to get tokens from your token service. |
| **Token service** | Your token endpoint, which issues access tokens to the Evaluation API when it presents an instance's credentials. |
| **Access token** | A bearer token. You send it in the `Authorization` header. |
| **Tenant** | A Talentech customer organisation. |
| **Integration** | One tenant's connection to your partner app, with its own instance credentials. A tenant can have several. |

## How the credentials are used

There are two directions of traffic, and each uses different credentials.

**Inbound: the Evaluation API calls your connector.** In `ClientCredentials` mode, the Evaluation API uses the instance credentials for the integration to request an access token from your token service. It then calls your connector with that token as a bearer token. Invitations, evaluation forms and health checks arrive this way.

**Outbound: your connector posts to the Evaluation API.** Your connector uses the outbound client to request an access token from the Talentech token endpoint, and sends it when posting to `POST {Evaluation API base URL}/v1/Results`.

```mermaid
sequenceDiagram
    participant E as Evaluation API
    participant S as Your token service
    participant C as Your API connector
    participant T as Talentech token endpoint
    Note over E,C: Inbound
    E->>S: Request token with the integration's client_id and client_secret
    S-->>E: access_token
    E->>C: Invitation or other call with Authorization: Bearer access_token
    Note over C,T: Outbound
    C->>T: POST grant_type=client_credentials with the outbound client
    T-->>C: access_token
    C->>T: POST /v1/Results with Authorization: Bearer access_token
```

Keep the two sets of credentials apart. The outbound client belongs to your connector. The instance credentials are used by the Evaluation API, and your token service checks them.

## Prerequisites

- An app set to `ClientCredentials` authentication, registered with Talentech.
- The outbound client from Talentech ID, with its `client_id` and `client_secret`. **TBC:** whether there is one outbound client per partner app or per environment.
- For each tenant integration: the instance `client_id` and `client_secret` that Talentech added. **TBC:** how Talentech delivers them to you, and over which channel.
- The Talentech token endpoint URL and the Evaluation API base URL, both from Talentech.
- A token service in your environment that can check an instance's `client_id` and `client_secret`.
- A secret store on your server, such as Azure Key Vault or your platform's equivalent.

Keep test and production credentials separate. **TBC:** whether Talentech issues test credentials for a test integration, and how to get them.

## Step 1: Store the credentials

Store the outbound client and the instance credentials in your secret store, not in source code or a committed configuration file.

- **Outbound client:** your connector loads it at runtime to get tokens for posting results.
- **Instance credentials:** your token service loads them, keyed by `client_id`, to check the credentials the Evaluation API presents. Each integration has its own pair.

The sample connector in this repository reads one pair from `TokenServerConfig`, and uses it for outbound calls. Adapt it to read the outbound client from the store, and to keep the instance pairs separately.

```json
{
  "TokenServerConfig": {
    "TokenEndpoint": "<token endpoint given by Talentech>",
    "ClientId": "<outbound client id from Talentech ID>",
    "ClientSecret": "<outbound client secret, from your secret store>"
  },
  "EvaluationApiConfig": {
    "EvaluationApiBaseUrl": "<Evaluation API base URL given by Talentech>"
  }
}
```

In production, populate `ClientSecret` from your secret store or an environment variable, not from a file in the repository.

## Step 2: Get an access token for posting results

Send a form-encoded `POST` to the Talentech token endpoint with the outbound client:

| Parameter | Value |
|---|---|
| `grant_type` | `client_credentials` |
| `client_id` | The outbound client id |
| `client_secret` | The outbound client secret |

Example with `curl`:

```bash
curl -X POST "$TALENTECH_TOKEN_ENDPOINT" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "client_id=$TALENTECH_CLIENT_ID" \
  --data-urlencode "client_secret=$TALENTECH_CLIENT_SECRET"
```

A successful response is JSON with these fields:

```json
{
  "access_token": "<JWT>",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "<scopes granted>"
}
```

| Field | Meaning |
|---|---|
| `access_token` | The token to send to the Evaluation API. The sample connector expects a JWT with an `exp` claim. |
| `token_type` | `Bearer`. |
| `expires_in` | Lifetime in seconds from the time the token was issued. |
| `scope` | The scopes the token carries. |

The sample's `TokenResponseDto` maps these four fields. Use the same field names when you deserialize the response.

**TBC:** the error response from the token endpoint for invalid client credentials, including its status code and body.

## Step 3: Post results to the Evaluation API

Send the access token as a bearer token when you post results:

```bash
curl -X POST "$EVALUATION_API_BASE_URL/v1/Results" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "InvitationId": "2c2d246a-56e0-42b6-8702-58becb4e90a8",
    "Status": 3,
    "Message": "Test completed",
    "Score": "58"
  }'
```

The full body rules are in [Posting results](../README.md#posting-results). In short: `InvitationId` and `Status` are required, `Score` is a string, and `ReportUrls` must never be `null`.

## Step 4: Cache and refresh the token

Do not request a new token for every call. Cache the outbound token and reuse it until it is close to expiry.

- Store the token together with its expiry time. Compute the expiry from `expires_in` when you receive it, or read the `exp` claim from the JWT.
- Refresh before the token expires. We recommend refreshing at least 60 seconds before expiry, so that a call in flight does not fail because the token expired on the way.
- Use a lock or a single-flight pattern, so that concurrent requests do not each request a new token.
- If the Evaluation API returns `401`, discard the cached token, request a new one once, and retry the call once. Do not loop.

The sample connector caches a token in `StatusUpdateService` and refreshes it when `IsAccessTokenValid` returns false. It compares the time against the JWT `ValidTo` value without a safety margin. Add a margin when you adapt it, and make the cache thread-safe if the service is a singleton, as in the sample.

```csharp
// Sketch: a token cache for the outbound client, with a 60-second margin and single-flight refresh.
private readonly SemaphoreSlim _lock = new(1, 1);
private (string Token, DateTimeOffset Expires) _cached;

public async Task<string> GetAccessTokenAsync(CancellationToken ct)
{
    if (_cached.Token is not null && DateTimeOffset.UtcNow < _cached.Expires.AddSeconds(-60))
        return _cached.Token;

    await _lock.WaitAsync(ct);
    try
    {
        if (_cached.Token is not null && DateTimeOffset.UtcNow < _cached.Expires.AddSeconds(-60))
            return _cached.Token;

        var response = await RequestTokenAsync(ct); // POST client_credentials with the outbound client, as in Step 2
        _cached = (response.AccessToken, DateTimeOffset.UtcNow.AddSeconds(response.ExpiresIn));
        return _cached.Token;
    }
    finally
    {
        _lock.Release();
    }
}
```

## Step 5: Handle errors

| Status from the Evaluation API | Meaning | What your connector does |
|---|---|---|
| `200` | The update was accepted. | Done. |
| `400` | The body could not be read, for example `Score` sent as a number, or `ReportUrls.EncryptedFields` sent as `null`. | Fix the body. Do not retry the same body. |
| `401` | The access token is missing or not valid. | Discard the cached token, get a new token, and retry once. |
| `404` | There is no invitation with that id. | Do not retry. |
| `410` | The integration has been archived. | Do not retry. Stop sending updates for this invitation. |
| Any other error, or a timeout | Temporary failure. | Retry later with exponential backoff (see [Retry policies](../README.md#retry-policies)). |

Quote the `X-Correlation-ID` response header when you contact Talentech support about a specific call. You can also send your own correlation id on each call, see [Correlation id](../README.md#correlation-id).

Do not log the access token or any client secret. Log the invitation id, the status code and the correlation id.

## Inbound calls and your token service

In `ClientCredentials` mode, the Evaluation API does not send you a stored `Auth` value. It requests a token from your token service with the instance credentials for the integration, and uses that token when it calls your connector.

Your token service should:

- Accept the `client_credentials` grant as a form-encoded `POST`, with the instance `client_id` and `client_secret`.
- Check the pair against the instance credentials you hold, and reject unknown or wrong pairs.
- Issue an access token for that integration only. The token should identify the integration, so your connector can tell which instance an inbound call belongs to.
- Return the token in the same JSON shape your connector expects, with `access_token`, `token_type` and `expires_in`.

Your connector should:

- Validate the bearer token on every inbound call, and reject calls without one.
- Resolve the integration from the token, never from a query string or a form field.

**TBC:** the exact request Talentech sends to your token service, including the content type and whether it uses the standard grant as written here.

**TBC:** the claims the access token must carry to identify the integration, and whether the token has an expiry that Talentech refreshes.

**TBC:** how a failed check at your token service is reported to Talentech.

## Multiple integrations per tenant

A tenant can have several `ClientCredentials` integrations of your app, for example for different brands, business units or regions. Each integration has its own instance credentials. This is only possible for apps that use `ClientCredentials`.

Key your data by integration, not by tenant. A tenant can have several integrations, so the tenant id alone is not unique.

| Concept | Key in your system | Stored data |
|---|---|---|
| Tenant | Your customer id | Name, Talentech tenant reference |
| Integration | Your integration id | The tenant it belongs to, its instance `client_id`, its status (active or archived) |
| Instance credentials | `client_id` | The `client_secret`, held in your secret store |
| Invitation | `InvitationId` (from Talentech) | The integration it belongs to |

Rules for your connector:

- Work out the integration for every inbound call from the token it presents, as described in [Inbound calls and your token service](#inbound-calls-and-your-token-service).
- Record the integration for each invitation when it arrives. Use that record when you post its results.
- Post results with the outbound client, which is shared across integrations. Keep the integration for each invitation, so the results are linked to the right instance.
- Keep each integration's data separate, so that a problem with one integration does not affect the others.

### Example: one tenant, two integrations

Tenant **Acme** has two integrations of your partner app, one for its EU recruiting and one for its US recruiting. Talentech adds a separate instance pair for each.

| Integration | Your integration id | Instance `client_id` | Used for |
|---|---|---|---|
| Acme EU | `int-0001` | `<client id for Acme EU>` | Invitations from Acme EU |
| Acme US | `int-0002` | `<client id for Acme US>` | Invitations from Acme US |

When the Evaluation API requests a token with the Acme EU pair, your token service issues a token for `int-0001`. Your connector resolves `int-0001` from that token, and records it against each invitation from Acme EU. Results for those invitations go out with the outbound client, and the stored record keeps them linked to `int-0001`.



## Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| Outbound token request fails | Wrong outbound `client_id` or `client_secret`, or the wrong environment | Compare the environment and the secret source. Check the token endpoint URL. |
| Outbound token request fails with a server error | Temporary problem at Talentech | Retry with backoff. If it persists, quote the correlation id to Talentech. |
| Results return `401` right after a token is issued | The token is not for the Evaluation API, or your code sends a different token | Check the `Authorization` header and the token source. |
| Results return `401` after running for a while | The cached token expired and the refresh did not happen | Check the expiry logic and the safety margin. |
| Results return `400` | The body does not match the rules | See [Posting results](../README.md#posting-results). |
| Inbound calls for one integration are rejected | The instance pair does not match what your token service holds | Check the instance `client_id` and the stored secret for that integration. |
| Results go to the wrong integration | The integration was not recorded for the invitation, or it was resolved from the tenant | Record the integration on arrival, and resolve it from the token, not the tenant. |

