<!--
DRAFT – not for publishing yet.
Based on "Talentech ID – Partner Integration Guide", version 2 (Erik, 16 Nov 2026).
Before committing a public version:
  - resolve every "TBC" note below
  - remove this comment
Open questions carried over from the draft:
  1. acr_values: can partners pass tenantId (or other hints) through auth.talentech.io to skip tenant and login-method choice?
  2. Claims: name of the tenant ID claim, and the full claim list in the ID token for partner apps.
  3. Deep link: link format Talentech products (e.g. Webcruiter) use to send a user to a partner. Tenant ID and return URL?
  4. Refresh tokens: is offline_access allowed for partner apps? Anything special in the client setup (cf. the invalid_grant issue with Talentech References)?
  5. Testing: which tenant should partners use to test their test app against production?
  6. Is the `userId` in docs/permissions.md the same GUID as the `sub` claim? If so, say so in "Checking report access".
  7. Should this page be linked from README.md (e.g. under "Optional endpoints you can call" or a new section)?
-->

# User login with Talentech ID

Partners can let Talentech users sign in to the partner system with **Talentech ID**. Users don't need a separate
password or a manually created account. A user moving from a Talentech product, such as an ATS, to your system is
recognised and signed in without entering credentials again.

Talentech ID is an OpenID Connect (OIDC) and OAuth 2.0 provider. Any standard OIDC client library can be used.

User login is optional. Nothing else in the Evaluation API integration depends on it.

What a Talentech ID integration delivers:

- **Single sign-on.** Users who already have a Talentech ID session are signed in to your system without a new login prompt.
- **Automatic user setup.** You create the local user account at first sign-in, using the identity claims in the token.
- **Tenant-aware access.** Every token identifies the customer (tenant) the user belongs to, so you only show that customer's data.
- **API access on behalf of the user (optional).** The same sign-in can give you an access token for calling Talentech APIs.

## Key concepts

| Concept | What it is | What you do with it |
|---|---|---|
| Tenant | A Talentech customer organisation, identified by a Tenant ID (GUID). | Map your customers/accounts/organizations to Talentech Tenant ID. Ideally one-to-one |
| Talentech ID user | A user account in Talentech, identified by a GUID returned as the `sub` claim. | Map each local user to this GUID. Look users up by `sub` to check for existing mappings. Otherwise by email. |
| App (client) | Your registration in the Talentech App Ecosystem, with a `client_id`, secret, redirect URIs and scopes. | Register a **multi-organisation** app. This is required for the code flow and lets any customer tenant use it. |
| App Installer | A permission held by a user in the customer's tenant. | The first sign-in to your app in each customer tenant must be done by a user with this permission. |
| Scopes | Permissions your app asks for, such as `openid profile` for sign-in. | Request only the scopes you need. |

### Environment

Partners integrate against **production only**.

| Purpose | URL |
|---|---|
| Authority (sign-in and tokens) | `https://auth.talentech.io` |
| Discovery document | <https://auth.talentech.io/.well-known/openid-configuration> |
| App registration | <https://apps.talentech.io> |
| API documentation | <https://developer.talentech.io> |

If you need a separate test setup, register **two apps (clients)**: one for your test or staging system and one for
production. Each app has its own `client_id`, secret and redirect URIs.

## Getting access

Talentech sets up your access during partner onboarding, once the partner contract is signed.

1. **Partner onboarding.** After the contract is signed, Talentech creates a production tenant that owns your app(s)
   and gives your developers the **Application Developer** permission in it. Contact your Talentech partner contact to start.
2. **Create the app.** Sign in to [apps.talentech.io](https://apps.talentech.io) and create a new app with a clear name
   and description. The name you choose, will be shown on the consent page when the `App Installer` does the first sign in. 
   Choose **Multiple organizations** as the application type. This is required: only
   multi-organisation apps can use the authorization code flow.
3. **Configure the app.**
    1. Add your server-side callback URL(s) under **Redirect Uris**. (Example: https://mydomain/auth/oidc/callback)
    2. Select the scopes you need. For sign-in only, `openid profile` is enough and is automatically added for you.
    3. Click **Update** at the bottom of the page. Scope changes aren't saved until you do.
    4. Create a client secret and store it securely on your server.
4. **Create a second app for testing (optional).** Repeat steps 2 and 3 for your test or staging system, with its own
   redirect URIs and secret. Both apps run against production Talentech ID.

You need a `client_id`, a secret and a registered redirect URI before you can build the integration.

## Enabling the app for a customer

Before users in a customer tenant can sign in to your app, the app must be installed in that tenant. Installation
happens at the first sign-in.

1. A user in the customer's tenant with the **App Installer** permission signs in to your app first. The **App Installer** permission must be assigned by Talentech.
2. On this first sign-in, Talentech ID shows a consent screen. It names your app, the customer's Talentech
   workspace and the scopes your app asks for. When the user clicks **Grant access**, your app is installed in the
   customer's tenant.

   <p align="center">
     <img src="images/user-login-consent.png" alt="Consent screen shown at the first sign-in" width="420"><br>
     <sub><b>Figure 1.</b> The consent screen an App Installer sees at the first sign-in. Clicking Grant access installs the app in the customer's tenant.</sub>
   </p>

3. After that, other users in the tenant can sign in.

Agree on who does this first sign-in when you onboard each customer.

If a user without App Installer signs in before the app is installed, they see the same consent screen with the
error *Only app developers or app installers can perform this action*, and can't continue. Ask them to wait until
an App Installer in their organisation has signed in.

<p align="center">
  <img src="images/user-login-not-installed.png" alt="Error shown when a user without App Installer signs in before the app is installed" width="560"><br>
  <sub><b>Figure 2.</b> What a user without App Installer sees if they sign in before the app is installed. They can't continue until an App Installer has signed in.</sub>
</p>

## Implementing sign-in

Use the OIDC **authorization code flow with PKCE**, with a server-side backend that exchanges the code for tokens.
Single-page apps without a backend aren't supported, because you need to keep the client secret on a server.

### The flow

```mermaid
sequenceDiagram
    actor User
    participant Product as Talentech product
    participant Partner as Your system
    participant TID as Talentech ID
    User->>Product: Clicks link to your system
    Product->>Partner: Opens your system
    Partner->>TID: No local session: redirect to /connect/authorize
    TID->>Partner: Existing session: redirect back with authorization code
    Partner->>TID: Backend exchanges code at /connect/token
    TID-->>Partner: ID token (+ access token)
    Partner->>User: Validates token, maps tenant and user, starts session
```

1. The user clicks a link in a Talentech product that opens your system.
2. Your system finds no local session, so it redirects the browser to `https://auth.talentech.io/connect/authorize`.
3. Talentech ID recognises the existing session and redirects straight back to your redirect URI with an
   authorization code. Users without a session sign in first, either with Talentech ID or through their
   organisation's SSO.
4. Your backend exchanges the code at `/connect/token` and validates the ID token: signature, issuer, audience, expiry
   and nonce.
5. You look up or create the local user from `sub`, `email` and the tenant, then start your own session.

Steps 2 to 5 happen in browser redirects and server calls, so the user only sees the partner system open.

### Example authorize request

```text
https://auth.talentech.io/connect/authorize
  ?response_type=code
  &client_id=<your-client-id>
  &redirect_uri=https%3A%2F%2Fpartner.example.com%2Fsignin-oidc
  &scope=openid%20profile
  &state=<random>
  &nonce=<random>
  &code_challenge=<S256 hash of verifier>
  &code_challenge_method=S256
  &response_mode=form_post
```

### Tips

- Read endpoints and signing keys from the discovery document. Don't hard-code them.
- Use your platform's standard OIDC middleware. For ASP.NET Core this is `AddOpenIdConnect`.
- Show a clear sign-in link or button in your own login page too, for users who arrive directly rather than from a
  Talentech product.

## Mapping tenants and users

Every signed-in user must resolve to exactly one local user in exactly one local customer. You find the customer by
Tenant ID and the user by `sub`/`email`.

### Tenants

- Store the Talentech Tenant ID on each customer record, for example in a `TalentechTenantId` column.
- Read the tenant from the token. Never accept it from a query string or form field, because those can be changed by
  the user.
- If the tenant isn't linked to any of your customers, deny access and show a clear message.

### Users

- Store the Talentech ID (`sub`, a GUID) on each local user and look users up by it. Email addresses and names can change.
- **On-demand provisioning:** if no local user has that `sub`, create one in the right customer, using profile claims
  such as name and email. Give new users a safe default role, for example recruiting manager rather than admin.
- Update name and email from the claims on every sign-in, so your copy stays in sync.

### Roles and product access

Talentech ID does not give partners the user's groups or product access, either in the token or through an API. Any
role or permission in your system is yours to manage. A typical approach is to give every provisioned user a default
role and let the customer's administrator adjust it in your system.

### When access is denied

If sign-in succeeds but the user shouldn't have access, show a helpful message instead of an error page. For example:
*"You don't have access to &lt;Product&gt;. Contact your system administrator if you think this is wrong."*


## Calling Talentech APIs and receiving callbacks

Sign-in is enough for SSO. You only need the steps below if your integration also exchanges data with Talentech.



### Checking report access

Before showing a report to a signed-in user, ask the Evaluation API whether that user may see it, see
[Checking what a user may see](permissions.md). The ATS decides access based on who works on the recruitment project.

## Integration test checklist

Run these tests with your test app (client) before you switch on the production app. Both run against production
Talentech ID, so use a test tenant agreed with Talentech.

| # | Test | Expected result | Required |
|---|---|---|---|
| 1 | First sign-in in a new customer tenant by an App Installer | App is installed in the tenant, user is signed in | Yes |
| 2 | Start sign-in from your own login page | Browser goes to Talentech ID | Yes |
| 3 | Sign in successfully | User returns to your start page or the page they asked for | Yes |
| 4 | Arrive from a Talentech product with an active session | Signed in with no login prompt | Yes |
| 5 | `sub` maps to the right local user | Same local user on every sign-in, even after an email change | Yes |
| 6 | First sign-in of a new user | Local user is created in the right customer with the default role | Yes |
| 7 | User from a tenant you don't have as a customer | Clear "no access" message, no error page | Yes |
| 8 | Customer uses its own SSO, for example Entra ID | Sign-in goes through the customer's identity provider and back | Recommended |

## Support and resources

- [Talentech Developer Portal](https://developer.talentech.io): API reference and quickstart
- [Talentech App Ecosystem](https://apps.talentech.io): register and manage your app
- [OpenID Connect discovery](https://auth.talentech.io/.well-known/openid-configuration)
- [Duende IdentityServer documentation](https://docs.duendesoftware.com/)
- [OAuth 2.0 authorization request](https://www.oauth.com/oauth2-servers/authorization/the-authorization-request/)

For questions while building, contact your Talentech partner contact.

