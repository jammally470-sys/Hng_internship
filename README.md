# Coretech by Jamal

This storefront serves `gemini.html` through a small Node.js server so Google sign-in, manual email/password authentication, password resets, and Supabase database credentials stay on the server.

## Run locally

1. Install Node.js 20 or newer.
2. Keep `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `SUPABASE_DATABASE_PASSWORD`, and `SUPABASE_DATABASE_CONNECTION_STRING` in the root `.env` file. The server never sends these values to the browser.
   This app connects to Supabase Postgres without TLS. Supabase must allow non-SSL database connections; if SSL enforcement is enabled in the Supabase dashboard, this app will fail to connect. Database credentials and traffic are not encrypted in transit.
3. In the Google Cloud OAuth client settings, add this exact authorized redirect URI:

   `http://localhost:3000/auth/google/callback`

4. Install the dependencies and start the site:

   ```sh
   npm install
   npm run db:setup
   npm start
   ```

5. Open `http://localhost:3000` and sign in with **Continue with Google** or use the manual **Sign in / Create account** tabs (with **Forgot password?** support).

`npm run db:setup` creates or migrates `public.users` (including nullable `google_sub`, `password_hash`, and case-insensitive unique email index) and `public.password_reset_tokens` (both with row-level security enabled). The server also runs this idempotent schema check on startup.

Manual passwords are hashed with Node's built-in `crypto.scrypt` using a random salt and enforced on both client and server:
- Minimum 8 characters (up to 128)
- At least one uppercase letter (`A-Z`)
- At least one lowercase letter (`a-z`)
- At least one number (`0-9`)
- At least one special character (e.g. `!@#$%^&*`)

### Forgot password email delivery

- **Production:** Set `RESEND_API_KEY` and `EMAIL_FROM` (and optionally `APP_URL`) in your environment so password reset links are emailed via Resend. Reset tokens are stored as SHA-256 hashes, expire after 30 minutes, and are single-use.
- **Local development (`NODE_ENV !== 'production'`):** If `RESEND_API_KEY` / `EMAIL_FROM` are not set, the server logs the reset link to the terminal and shows a development-only shortcut button inside the Forgot Password form so you can test the reset flow immediately.

The Google OAuth flow requests only the OpenID Connect `openid`, `email`, and `profile` scopes, checks OAuth state, validates the Google ID token and nonce on the server, links verified Google logins to matching manual accounts if present, saves the profile in Supabase, and stores the session in an HTTP-only cookie.

## Deployment

For Render, use `npm install` as the build command and `npm start` as the start command. The server binds to `0.0.0.0`, reads Render's `PORT`, and trusts Render's proxy in production so secure session cookies work over HTTPS. If `GOOGLE_REDIRECT_URI` is unset or points to localhost, the app uses Render's `RENDER_EXTERNAL_URL` to build its callback URL.

Add `https://<your-service>.onrender.com/auth/google/callback` to the authorized redirect URIs in your Google Cloud OAuth client. If you use a custom domain, set `GOOGLE_REDIRECT_URI` to that domain's HTTPS callback and authorize that exact URI instead.

Set a long random `SESSION_SECRET` (and `RESEND_API_KEY` / `EMAIL_FROM` if you want forgot-password emails sent in production) in Render environment settings. The default Express session store is in-memory; use a persistent session store before running multiple production instances. `.env` is ignored by Git; share `.env.example` without placing real credentials in it.
