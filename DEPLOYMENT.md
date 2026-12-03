# Deploy and configure Daily Football Picks

## 1. Existing Netlify project
The site is connected to GitHub repository `flamzee440/Daily_football_picks`, branch `main`.

Build command: `npm run build`
Publish directory: `dist`

## 2. Required environment variables
Configure these in Netlify under Site configuration → Environment variables. Make them available to Functions (or All scopes):

- `ADMIN_KEY`: a strong, private key protecting the admin dashboard and all admin API endpoints.
- `API_FOOTBALL_KEY`: your API-Football API key. Required by the Fetch today's football data action.

The current backend does not use `SESSION_SECRET`; do not add it unless session-based authentication is implemented later. Never put API keys or admin credentials in source code or expose them in frontend files.

## 3. AI workflow — free-model test
The admin helper uses `kilo-auto/free` through Kilo's OpenAI-compatible Chat Completions API.

Important limitations:
- The free chat endpoint does not itself provide a web-search tool. AI chat is a reasoning/helper feature, not verified live football research.
- API-Football supplies the fixture, odds and prediction data when the admin fetches it. Availability and coverage depend on the API plan and provider.
- The model is instructed not to invent current facts or source URLs.
- Free model routing and availability can change. Anonymous access may be rate-limited, and upstream providers may impose additional limits.
- Free providers may log prompts and outputs; do not submit personal or confidential information.

## 4. Current application scope
The current version supports:
- Public viewing of published daily picks.
- Admin-key-protected dashboard access.
- Fetching football data from API-Football.
- Copying fetched data for external analysis.
- Admin-pasted JSON selections and publication.
- Kilo AI admin-helper chat.

Not implemented in this version:
- Member registration, member login, password reset or email verification.
- Session-based authentication.
- Automated AI research and automatic publication.
- A verified scheduled publishing workflow.

The database migration includes a users table, but the current API does not expose member signup or login endpoints.

## 5. Deploy and verify
Trigger a production deploy from `main`. Then check:
- `/api/health` returns `{"ok":true}`.
- The homepage loads published picks (or the empty state).
- Admin access works with `ADMIN_KEY`.
- The admin dashboard can fetch data when `API_FOOTBALL_KEY` is configured.
- Copying fetched data works.
- Publishing valid JSON updates the homepage.
- Kilo chat responds when the free gateway is available.

The migration in `netlify/database/migrations` creates the member, prompt and daily-picks tables when Netlify Database is available for the account.

This is an informational predictions site, not a guarantee of outcomes or a betting/payment service.
