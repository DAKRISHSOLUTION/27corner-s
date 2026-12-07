# Deploy 27corners on GoDaddy Node.js Hosting

GoDaddy launched Node.js Hosting in August 2026. It is included with Web Hosting Economy, Deluxe and Ultimate
(NOT Starter), runs a persistent Node 22 app, and includes a managed MySQL database. Economy allows 1 published app.
Features and limits can change, so check the GoDaddy dashboard if a step looks different.

## 0. Before you upload (on your computer)
    npx pnpm install
    npx pnpm build
The build must finish with no errors. If it fails, paste the error to Claude before uploading.

## 1. Zip the project
Zip the project folder WITHOUT: node_modules, dist, dist-server, .env. (This download is already clean.)
GoDaddy accepts zips up to 100 MB and installs the dependencies and builds for you.

## 2. Create the app
1. GoDaddy -> Hosting -> finish "Setup your account" on the Economy plan.
2. Open Node.js Hosting -> create a new app -> upload the zip. Pick a region (North America or Europe).
3. Open the private preview link when the build finishes.
   If the build fails, copy the build log and send it to Claude.

## 3. Create the tables
1. In the app's Database section, create the managed MySQL database.
2. Open its SQL editor, paste the whole contents of database-setup.sql, and run it.
   (Do this once. Do not also run `pnpm db:migrate` on the same database.)

## 4. Environment variables (the .env section in the dashboard)
    PUBLIC_ORIGIN=https://27corners.com
    BETTER_AUTH_SECRET=<32+ random characters>
    GOOGLE_CLIENT_ID=<from Google>
    GOOGLE_CLIENT_SECRET=<from Google>
- PUBLIC_ORIGIN is the exact address visitors use (with or without www, https, no trailing slash).
- Do NOT add DATABASE_URL on GoDaddy. GoDaddy sets DB_HOST, DB_PORT, DB_NAME, DB_USER and DB_PASSWORD
  automatically (see Secrets), and the app reads those.
- Do NOT set LOCAL_DEV_AUTH.
- Generate the secret:  node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"

## 5. Google Cloud Console
- Authorized JavaScript origin:  https://27corners.com
- Authorized redirect URI:       https://27corners.com/api/auth/callback/google
- Publishing status: In production (otherwise only listed test users can sign in).

## 6. Publish on your domain
Connect the domain in GoDaddy and publish. Pick ONE address (www or not) and redirect the other to it.
Then open https://27corners.com/api/account-status. It should show "enabled": true. Test sign-in.

## 7. Get found on Google
After https://27corners.com opens in a browser:
1. Check https://27corners.com/robots.txt and https://27corners.com/sitemap.xml both open
   (the sitemap needs PUBLIC_ORIGIN to be set).
2. Add the domain in Google Search Console (search.google.com/search-console, "Domain" type).
   Add the TXT record it shows in GoDaddy DNS. Do not delete other DNS records (especially MX, which carries your email).
3. In Search Console: Sitemaps -> add "sitemap.xml". Then paste your homepage into the top bar and choose "Request indexing".
4. Indexing takes days to weeks. Check progress by searching:  site:27corners.com
Pages that are private (cart, checkout, profile, sign-in) and the draft Terms/Privacy pages are marked noindex.
