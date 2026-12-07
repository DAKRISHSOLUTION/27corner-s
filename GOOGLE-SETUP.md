# Google sign-in setup

Sign-in is Google only. There is no password, no email verification and no email service (Resend is gone).
The database tables do not change, so there is no new migration.

## 1. Create the Google credentials (about 10 minutes)
1. Go to https://console.cloud.google.com and create a project (name it 27corners).
2. Open the OAuth setup ("APIs & Services -> OAuth consent screen", also called "Google Auth Platform"; menu names change a little over time).
   - User type: External. App name: 27corners. Support email: your email.
   - Authorized domain: your domain (for example yourdomain.com).
   - Scopes: only the defaults (openid, email, profile). No Google review is needed for these.
   - Publishing status: set to "In production" when you go live. While it says "Testing", only people you list as test users can sign in.
3. Create the client ("Credentials -> Create credentials -> OAuth client ID -> Web application").
   - Authorized JavaScript origins:
       http://localhost:3000
       https://www.yourdomain.com
   - Authorized redirect URIs (must match exactly):
       http://localhost:3000/api/auth/callback/google
       https://www.yourdomain.com/api/auth/callback/google
4. Copy the Client ID and Client secret.

## 2. Run it on your computer
1. Put the two values in .env as GOOGLE_CLIENT_ID and GOOGLE_CLIENT_SECRET (see .env.example).
   Also set BETTER_AUTH_SECRET and DATABASE_URL, and keep LOCAL_DEV_AUTH=true.
2. docker compose -f docker-compose.dev.yml up -d   (local MySQL)
3. pnpm install && pnpm db:migrate && pnpm dev
4. Open http://localhost:3000/sign-in (use localhost, not 127.0.0.1) and press "Continue with Google".

## 3. Going live on your GoDaddy domain
This is a Node.js app (Express + MySQL), so it must run on a host that runs Node.
GoDaddy basic shared (cPanel) hosting cannot run it. You do NOT need to upload it there:
keep the domain at GoDaddy and point its DNS to wherever the app runs.

1. Deploy the app (the included Dockerfile works on Render, Railway, Fly.io or any VPS).
2. Create a MySQL database with the same host and put its address in DATABASE_URL.
   Run `pnpm db:migrate` once from your computer with that DATABASE_URL (the Dockerfile does not migrate for you).
3. Set these environment variables on the host:
   PUBLIC_ORIGIN=https://www.yourdomain.com
   BETTER_AUTH_SECRET=...   GOOGLE_CLIENT_ID=...   GOOGLE_CLIENT_SECRET=...   DATABASE_URL=...
   Do NOT set LOCAL_DEV_AUTH in production.
4. Add your domain in the host's dashboard, then in GoDaddy "DNS" add the records the host shows you
   (usually a CNAME for www and an A record or forwarding for the bare domain).
5. Choose ONE address (www or bare). Redirect the other to it, and use that exact address for PUBLIC_ORIGIN
   and in the Google redirect URI.
6. Check https://www.yourdomain.com/api/account-status shows "enabled": true, then test sign-in.
