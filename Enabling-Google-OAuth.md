# Enabling Google OAuth

## Required Environment Variables

Set these environment variables (in docker/.env or your deployment config):
```
ENABLE_OAUTH=true
DATABASE_ENABLED=true

OAUTH_CLIENT_ID=<your-google-client-id>
OAUTH_CLIENT_SECRET=<your-google-client-secret>
OAUTH_REDIRECT_URL=http://localhost:8081/login/callback  # adjust for your domain meeting–api listening port
OAUTH_AUTH_URL=https://accounts.google.com/o/oauth2/v2/auth
OAUTH_TOKEN_URL=https://oauth2.googleapis.com/token
```


Example (with values masked.....):
```
ENABLE_OAUTH=true
DATABASE_ENABLED=true

OAUTH_CLIENT_ID=13477.....dv59i3110b.apps.googleusercontent.com
OAUTH_CLIENT_SECRET=GOCSP.......2gnh_ze
OAUTH_REDIRECT_URL=http://localhost:8081/login/callback
OAUTH_AUTH_URL=https://accounts.google.com/o/oauth2/v2/auth
OAUTH_TOKEN_URL=https://oauth2.googleapis.com/token
```


## Google Cloud Setup

1. Go to https://console.cloud.google.com/
2. Create a project (or use an existing one)
3. Navigate to APIs & Services → Credentials
4. Click Create Credentials → OAuth client ID
5. Select Web application
6. Add your redirect URI under Authorized redirect URIs:
  - Local dev: http://localhost:8080/login/callback
  - Production: https://api.your-domain.com/login/callback
7. Copy the Client ID and Client Secret

## Configuration Files

- Docker Compose: docker/docker-compose.yaml (lines 80-84) - environment variables are already wired
- Sample env file: docker/.env-sample - copy to .env and fill in values
- Kubernetes/Helm: helm/global/us-east/websocket/values.yaml - uses a secret named google-oauth-credentials.  You could create the secret prior to deployment with a command like this:
```
kubectl create secret generic google-oauth-credentials \
  --from-literal=client-id='your-client-id-value' \
  --from-literal=client-secret='your-client-secret-value'
```

## How the Flow Works

1. User clicks "Sign in with Google" button
2. Backend generates PKCE challenge and redirects to Google
3. User authenticates with Google
4. Google redirects back to /login/callback with auth code
5. Backend exchanges code for tokens and extracts user info from JWT
6. Session cookies are set and user is redirected to the app

## Key Files

| Component | File |
|-----------|------|
| OAuth endpoints | actix-api/src/bin/websocket_server.rs:70-242 |
| Token exchange | actix-api/src/auth/mod.rs |
| Frontend login | yew-ui/src/components/login.rs |
| Frontend config | yew-ui/scripts/config.js |
