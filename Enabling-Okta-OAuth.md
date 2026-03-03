# Enabling Okta OAuth (OIDC)

> **TL;DR** — Create an Okta OIDC web app, set `OAUTH_CLIENT_ID` and
> `OAUTH_ISSUER=https://your-tenant.okta.com` in your `.env`, then `make up`.
> Set `OAUTH_CLIENT_SECRET` if your Okta app is configured as a confidential client,
> or leave it blank for a public client (PKCE-only).

## How It Differs from Google OAuth

The configuration is nearly identical. The main differences are:

| | Google | Okta |
|---|---|---|
| Issuer / discovery | `https://accounts.google.com` | `https://your-tenant.okta.com` |
| Client Secret | Required | Depends on your Okta app type (see below) |
| Frontend button | Google branded | Okta branded (`oauthProvider: "okta"`) |

## Client Types

Okta supports two client authentication modes — match this to how your Okta app is configured:

| Okta app setting | `OAUTH_CLIENT_SECRET` |
|---|---|
| **Confidential client** (Client Secret Basic/Post) | Set to your client secret |
| **Public client** (None / PKCE-only) | Leave blank |

The backend automatically omits the client secret from the token request when `OAUTH_CLIENT_SECRET` is empty.

## Required Environment Variables

```env
ENABLE_OAUTH=true
OAUTH_CLIENT_ID=<your-okta-client-id>
OAUTH_CLIENT_SECRET=<your-okta-client-secret>  # or leave blank for public clients
OAUTH_ISSUER=https://your-tenant.okta.com       # enables OIDC auto-discovery
OAUTH_REDIRECT_URL=http://localhost:8081/login/callback
AFTER_LOGIN_URL=http://localhost
ALLOWED_REDIRECT_URLS=http://localhost,http://localhost:3001
JWT_SECRET=<random-secret>
```

> `OAUTH_ISSUER` triggers automatic discovery of all endpoints. You do **not** need
> to set `OAUTH_AUTH_URL`, `OAUTH_TOKEN_URL`, or `OAUTH_JWKS_URL`.

## Okta Application Setup

1. Sign in to your **Okta Admin Console** (`https://your-tenant-admin.okta.com`)
2. Go to **Applications → Applications → Create App Integration**
3. Choose **OIDC – OpenID Connect** / **Web Application**, click **Next**
4. Set sign-in redirect URI to `http://localhost:8081/login/callback` (dev) or `https://api.your-domain.com/login/callback` (prod)
5. Under **General → Client Credentials**, set **Client authentication** to match your security requirements:
   - **Client Secret Basic/Post** — confidential client; copy the generated secret
   - **None** — public client; no secret is issued (enable PKCE requirement)
6. Under **Assignments**, assign the users or groups who should be allowed to sign in
7. Copy the **Client ID** from the General tab

### Issuer URL

| Setup | Issuer |
|---|---|
| Org Authorization Server (default) | `https://your-tenant.okta.com` |
| Custom Authorization Server | `https://your-tenant.okta.com/oauth2/default` |
| Custom server by ID | `https://your-tenant.okta.com/oauth2/<server-id>` |

## Configuration

**Docker Compose (local dev)**

Copy `docker/.env-sample` to `.env` in the repo root and fill in the values above.
To show the Okta-branded sign-in button, also set `oauthProvider: "okta"` in
`yew-ui/scripts/config.js`, then:

```bash
make up
```

**Kubernetes / Helm**

```bash
kubectl create secret generic okta-oauth-credentials \
  --from-literal=client-id='0oaXXXXXXXXXXXXXXXXX' \
  --from-literal=client-secret='your-secret-or-empty'
```

```yaml
meetingApi:
  oauth:
    enabled: true
    issuer: "https://your-tenant.okta.com"
    redirectUrl: "https://api.your-domain.com/login/callback"
    afterLoginUrl: "https://app.your-domain.com"
    allowedRedirectUrls: "https://app.your-domain.com"
```

## How the Flow Works

Same as Google OAuth, with endpoints discovered from
`https://your-tenant.okta.com/.well-known/openid-configuration`.

## Troubleshooting

| Symptom | Fix |
|---|---|
| "OIDC discovery failed" | Check `OAUTH_ISSUER` is reachable from the container; remove any trailing slash |
| "OAuth token exchange failed" | Verify redirect URI in Okta matches `OAUTH_REDIRECT_URL` exactly; check client secret matches your app type |
| "JWT validation failed: audience mismatch" | Verify `OAUTH_CLIENT_ID` matches the Client ID in Okta |
| Users get "You do not have access" | Assign users/groups to the app in Okta Admin → Assignments |
| Button shows "Sign in" instead of Okta logo | Set `oauthProvider: "okta"` in `yew-ui/scripts/config.js` |

## Key Files

| Component | File |
|---|---|
| OAuth config loading | `meeting-api/src/config.rs` |
| OIDC discovery, JWKS, JWT verification | `meeting-api/src/oauth.rs` |
| Frontend login component | `yew-ui/src/components/login.rs` |
| Okta sign-in button | `yew-ui/src/components/okta_sign_in_button.rs` |
| Frontend runtime config | `yew-ui/scripts/config.js` |
