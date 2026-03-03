# Enabling Google OAuth

> **TL;DR** — Create a Google OAuth app, set `OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET`,
> and `OAUTH_ISSUER=https://accounts.google.com` in your `.env`, then `make up`.

## Required Environment Variables

```env
ENABLE_OAUTH=true
OAUTH_CLIENT_ID=<your-google-client-id>
OAUTH_CLIENT_SECRET=<your-google-client-secret>
OAUTH_ISSUER=https://accounts.google.com        # enables OIDC auto-discovery
OAUTH_REDIRECT_URL=http://localhost:8081/login/callback
AFTER_LOGIN_URL=http://localhost
ALLOWED_REDIRECT_URLS=http://localhost,http://localhost:3001
JWT_SECRET=<random-secret>
```

> `OAUTH_ISSUER` triggers automatic discovery of the authorization, token, JWKS,
> and UserInfo endpoints. You do **not** need to set `OAUTH_AUTH_URL` or `OAUTH_TOKEN_URL`.

## Google Cloud Setup

1. Go to https://console.cloud.google.com/
2. Create a project (or select an existing one)
3. Navigate to **APIs & Services → Credentials**
4. Click **Create Credentials → OAuth client ID → Web application**
5. Under **Authorized redirect URIs**, add:
   - Local dev: `http://localhost:8081/login/callback`
   - Production: `https://api.your-domain.com/login/callback`
6. Copy the **Client ID** and **Client Secret**

## Configuration

**Docker Compose (local dev)**

Copy `docker/.env-sample` to `.env` in the repo root and fill in the values above, then:

```bash
make up
```

Open `http://localhost` — you will see a **Sign in with Google** button.

**Kubernetes / Helm**

```bash
kubectl create secret generic google-oauth-credentials \
  --from-literal=client-id='your-client-id' \
  --from-literal=client-secret='your-client-secret'
```

In your Helm `values.yaml`:

```yaml
meetingApi:
  oauth:
    enabled: true
    issuer: "https://accounts.google.com"
    redirectUrl: "https://api.your-domain.com/login/callback"
    afterLoginUrl: "https://app.your-domain.com"
    allowedRedirectUrls: "https://app.your-domain.com"
```

## How the Flow Works

1. User clicks **Sign in with Google**
2. Backend generates PKCE challenge and a nonce, redirects to Google
3. User authenticates with Google
4. Google redirects back to `/login/callback` with an authorization code
5. Backend exchanges the code for tokens (PKCE verifier + client secret)
6. ID token signature is verified against Google's JWKS; `exp`, `aud`, `iss`, and `nonce` are validated
7. Session cookie is set and user is redirected to the app

## Key Files

| Component | File |
|---|---|
| OAuth config loading | `meeting-api/src/config.rs` |
| OIDC discovery, JWKS, JWT verification | `meeting-api/src/oauth.rs` |
| Frontend login component | `yew-ui/src/components/login.rs` |
| Frontend runtime config | `yew-ui/scripts/config.js` |
