# MayRoar

An AI strength training coach, built primarily for women who lift.

MayRoar starts with nutrition tracking: food search, barcode scanning,
meal logging, photo estimates, and personalised calorie and macro targets.

The longer-term goal is to connect nutrition, training and recovery
patterns to help people understand their progress.

## Repository structure

| Location | Purpose |
| --- | --- |
| `apps/mayroar-mobile` | React Native app using Expo and TypeScript |
| `services/api` | Python API using FastAPI |
| `pipelines/food_reference` | Food data processing and loading |
| `supabase` | Database configuration and migrations |
| `docs/adr` | Records of important technical decisions |
| `AGENTS.md` | Project conventions and development guidelines |

The app calls the Python API. The API connects to Supabase and uses
OpenAI for photo analysis.

## Prerequisites

Install:

- Git.
- Node.js and npm, using the repository's pinned version when available.
- uv for Python dependency management.
- Supabase CLI for database migrations.

On macOS with Homebrew:

```bash
brew install uv
brew install supabase/tap/supabase
```

Check your tools:

```bash
git --version
node --version
npm --version
uv --version
supabase --version
```

Check `apps/mayroar-mobile/package.json` for the supported Node.js version.

uv can install the required Python version automatically.

Xcode and Android Studio are not required for browser development or
testing supported features through Expo Go on a physical phone.

## 1. Connect to Supabase

Run these commands from the repository root:

```bash
supabase login
supabase link --project-ref YOUR_PROJECT_REF
supabase migration list
```

Your project reference is available in the Supabase dashboard.

Only run the following if `supabase/config.toml` does not already exist:

```bash
supabase init
```

Before applying migrations, confirm that the linked project is the
database you intend to change.

```bash
make db-push
```

Migrations create the database structures, including food search,
diary tables, access policies and database functions.

They do not automatically populate the food catalogue. If your shared
development database already contains food records, you can skip
rebuilding the food database.

## 2. Set up the food pipeline

From the repository root:

```bash
make setup
make test
```

These commands install and test the food pipeline. The API and mobile
app have separate setup and test commands below.

Copy the pipeline's example environment configuration to `.env` in
the location expected by the pipeline, then set `DATABASE_URL`.

Do not commit database credentials.

### Add source files

Place the original downloaded files in these folders:

| Folder | Files |
| --- | --- |
| `pipelines/food_reference/data/raw/fsanz_afcd` | AFCD nutrient profiles and food details spreadsheets |
| `pipelines/food_reference/data/raw/usda_foundation` | Unzipped USDA Foundation Foods JSON |
| `pipelines/food_reference/data/raw/usda_sr_legacy` | Unzipped USDA SR Legacy JSON |

Keep the original filenames.

For the configured Open Food Facts download workflow:

```bash
make foods-fetch
```

When adding or changing source files, review them and record their
fingerprints:

```bash
make foods-lock
```

Commit the resulting `sources.lock.json` changes so other developers
can use the same source versions.

Build and load the food catalogue:

```bash
make foods
```

This runs both transformation and database loading.

To run either step separately:

```bash
make foods-transform
make foods-load
```

Clean files, validation issues and build records are written to:

```text
pipelines/food_reference/data/clean
```

## 3. Set up the Python API

From the repository root:

```bash
cd services/api
uv sync --locked
```

If `.env` does not already exist:

```bash
cp .env.example .env
```

Configure `services/api/.env`:

```dotenv
SUPABASE_URL=https://YOUR_PROJECT.supabase.co
SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY

OPENAI_API_KEY=
OPENAI_MODEL=gpt-4.1-mini

ALLOWED_ORIGINS=["http://localhost:8081","http://127.0.0.1:8081"]
```

Use the Supabase URL and publishable key for your project.

The OpenAI API key is required for photo analysis. It can remain empty
when working on features that do not use OpenAI.

Photo analysis also requires available OpenAI API billing and access
to the configured model.

### Start the API for browser development

From `services/api`:

```bash
uv run uvicorn app.main:app --reload --host 127.0.0.1 --port 8787
```

Keep this terminal running.

- Health check: http://127.0.0.1:8787/health
- Interactive API documentation: http://127.0.0.1:8787/docs

Expected health response:

```json
{"status": "ok"}
```

This confirms the API process is running. It does not confirm that
Supabase or OpenAI requests work.

## 4. Set up the frontend

Open another terminal at the repository root:

```bash
cd apps/mayroar-mobile
npm ci
```

Use `npm ci` when the repository contains an up-to-date
`package-lock.json`.

If there is no lockfile, use `npm install` and commit the generated
lockfile. Do not routinely delete the lockfile to resolve dependency
conflicts.

Create or update `apps/mayroar-mobile/.env`:

```dotenv
EXPO_PUBLIC_API_URL=http://127.0.0.1:8787
```

If the frontend's authentication implementation also reads Supabase
configuration, retain these public settings:

```dotenv
EXPO_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
```

All `EXPO_PUBLIC_` values are visible in the built app.

Never put an OpenAI key, database password, Supabase secret key or
service-role key in frontend configuration.

The frontend, API and food pipeline have separate environment settings.
The pipeline's `DATABASE_URL` does not replace the API configuration.

### Start the browser app

From `apps/mayroar-mobile`:

```bash
npx expo start --web --port 8081 --clear
```

Open:

http://localhost:8081

Keep both terminals running:

| Terminal | Process |
| --- | --- |
| 1 | Python API on port 8787 |
| 2 | Expo frontend on port 8081 |

Frontend changes appear through Fast Refresh. The development API
reloads when Python files change.

Restart the relevant server after changing environment variables.

## 5. Test on a physical phone

Install Expo Go on your phone. The project SDK must be supported by
the installed Expo Go version.

### Option A: Use the local API

Connect your phone and computer to the same Wi-Fi network.

Start the API from `services/api`:

```bash
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8787
```

Find your computer's local IP address in its network settings.

Set the frontend API URL to that address. For example:

```dotenv
EXPO_PUBLIC_API_URL=http://192.168.1.157:8787
```

Replace the example address with your computer's current address.

On a phone, `127.0.0.1` means the phone itself. Do not use it to reach
the API running on your computer.

`0.0.0.0` is the server's listening address, not the address to put
in the frontend.

From `apps/mayroar-mobile`:

```bash
npx expo start --go --clear
```

Scan the QR code with your iPhone camera and open it in Expo Go.

Keep both the API and Expo terminals running.

### Option B: Use the deployed API

Set:

```dotenv
EXPO_PUBLIC_API_URL=https://mayroar-api.onrender.com
```

Then start Expo:

```bash
npx expo start --go --clear
```

You do not need the local Python server when using the deployed API.
The local Expo development server still needs to remain running.

Test camera permissions, photo selection and barcode scanning on a
real device. Browser testing does not confirm native behaviour.

## 6. Check the main flows

1. Create an account.
2. Confirm your email if Supabase email confirmation is enabled.
3. Sign in.
4. Search for a food.
5. Add it to Breakfast, Lunch, Dinner or Snacks.
6. Reload the app and confirm that the entry remains.
7. Edit and delete an entry.
8. Enter manual nutrition targets and save them.
9. Complete the target questionnaire, choose a goal and calculate.
10. Review and confirm the calculated targets.
11. Check that the diary displays the saved targets.
12. Upload a food photo, review the estimate and save it.
13. On a phone, scan a product barcode.

A calculation preview is not the same as applying targets. Check
that the confirmation step updates the targets used by the diary.

Nutrition estimates should remain editable and clearly identified
as estimates.

## 7. Run checks

### Food pipeline

From the repository root:

```bash
make lint
make test
```

Database integration tests require a separate test database:

```bash
make test-db
```

Configure `TEST_DATABASE_URL` for a disposable test database before
running database tests.

### Python API

From `services/api`:

```bash
uv run pytest -q
```

### Frontend

From `apps/mayroar-mobile`:

```bash
npm run typecheck
npm run lint
npm test
```

Check Expo dependency compatibility:

```bash
npx expo install --check
npx expo-doctor
```

Automated checks do not replace testing the main flows against your
development Supabase project.

## 8. Deploy the API to Render

Create a Render Web Service connected to this repository.

Use these settings:

| Setting | Value |
| --- | --- |
| Runtime | Python |
| Root directory | `services/api` |
| Build command | `uv sync --locked --no-dev` |
| Start command | `.venv/bin/uvicorn app.main:app --host 0.0.0.0 --port $PORT` |
| Health check path | `/health` |

Commit `pyproject.toml` and `uv.lock` before deploying. Use a Render
Python version compatible with the project's Python requirement.

`uv lock` updates dependency resolution; it is not the deployment
installation command.

Do not use `--reload` in production.

### Configure Render environment variables

Add these in the Render dashboard:

```dotenv
SUPABASE_URL=https://YOUR_PROJECT.supabase.co
SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
OPENAI_MODEL=gpt-4.1-mini
ALLOWED_ORIGINS=["https://YOUR_WEB_APP_DOMAIN"]
```

Replace the placeholders with your actual settings.

Use the exact frontend origin in `ALLOWED_ORIGINS`, including
`https://` and without a trailing slash. Additional approved origins
can be included in the JSON array.

Store production secrets in Render's environment settings.
Do not commit a production `.env` file.

Apply required database migrations before testing features that
depend on them.

After deployment, check:

https://mayroar-api.onrender.com/health

Expected response:

```json
{"status": "ok"}
```

Then test an authenticated request and food search to verify the
database connection.

## 9. Deploy the web demo with Expo Hosting

This publishes a browser version for people to try through a link.
It does not publish an iOS app to the App Store.

From the repository root:

```bash
cd apps/mayroar-mobile
npx eas-cli@latest login
```

If the app is not yet linked to an EAS project:

```bash
npx eas-cli@latest init
```

Choose the intended Expo account or team.

Set the production API address before exporting:

```dotenv
EXPO_PUBLIC_API_URL=https://mayroar-api.onrender.com
```

Check the app configuration's `expo.web.output`. For a browser app
using the separate Python backend, `single` is a suitable SPA output
unless the project intentionally uses static rendering.

Merge this setting into the existing Expo configuration; do not
replace the rest of the configuration:

```json
{
  "expo": {
    "web": {
      "output": "single"
    }
  }
}
```

Export and deploy:

```bash
npx expo export --platform web
npx eas-cli@latest deploy --prod
```

Follow the prompts and keep the production URL returned by EAS.

### Connect the deployed frontend and API

1. Add the exact production frontend origin to Render's
   `ALLOWED_ORIGINS`.
2. Apply the environment change and redeploy the API if needed.
3. Configure Supabase authentication redirect URLs if your login,
   email-confirmation or password-reset flow uses redirects.
4. Open the production frontend and test signup, login, food search,
   diary logging and target saving.

Frontend environment values are included during export. Changing
a local `.env` file does not change an already deployed app.

### Publish subsequent frontend changes

Run again:

```bash
npx expo export --platform web
npx eas-cli@latest deploy --prod
```

The production URL will point to the new deployment.

## Troubleshooting

### uv says “The current directory must exist”

Your terminal may still be inside a folder that was moved or replaced.

Run:

```bash
cd ~
```

Then navigate back to the existing repository and `services/api`.

### The browser cannot reach the API

Check:

- The API is running.
- `EXPO_PUBLIC_API_URL` points to the correct server.
- `ALLOWED_ORIGINS` includes the browser's exact frontend origin.
- Expo is using the port you expected.

If Expo switches from port 8081 to 8082, update the allowed origin
or restart Expo on port 8081.

### The phone cannot reach the local API

Check:

- The phone and computer are on the same reachable network.
- The API is listening on `0.0.0.0`.
- The frontend uses the computer's current LAN IP.
- The computer's firewall allows the connection.

Try opening `http://YOUR_COMPUTER_IP:8787/health` in the phone's browser.

### Food search returns no results

Check that:

- The Supabase project is active.
- Required migrations have been applied.
- Food records have been loaded.
- The API is connected to the intended database.

### An API request returns 404

Check the request URL, HTTP method and response body.

For example, `/target_calculation` and `/target-calculation` are
different paths.

A 404 can also come from application logic when a requested record
does not exist. Read the response message before changing routes.

### Expo shows stale configuration

Stop Expo and restart it:

```bash
npx expo start --web --port 8081 --clear
```

For Expo Go:

```bash
npx expo start --go --clear
```

For a deployed web app, export and deploy again.

### Expo reports incompatible packages

Run:

```bash
npx expo install --check
npx expo-doctor
```

To align supported package versions with the installed Expo SDK:

```bash
npx expo install --fix
```

Review dependency changes before committing. Avoid using
`--force` or `--legacy-peer-deps` as a routine fix.

### A request fails

Check the browser's Network panel or device logs, then the API logs.

Record the method, path, status and response message.
Do not share access tokens, passwords or API keys in screenshots
or logs.

## Data sources and attribution

The food pipeline uses configured sources such as:

- USDA FoodData Central.
- Australian Food Composition Database from FSANZ.
- Open Food Facts for packaged products and barcode data.

Check the licence and attribution requirements for each downloaded
release before distributing the data.

Keep source attribution in `reference.food_sources` and preserve
the source and source food ID when logging foods.

Distinguish lab-analysed records, nutrition-label records, manually
entered foods and AI estimates. Missing nutrient values must not
silently become zero.

## Privacy and configuration

- Keep `.env` files and credentials out of Git.
- Commit example environment files containing placeholders only.
- Keep privileged credentials on the backend.
- Enforce account ownership and database access policies.
- Avoid logging health details, photos or authentication tokens.
- Support deletion of account-associated data.

## Deployment references

- [Render: deploy FastAPI](https://render.com/docs/deploy-fastapi)
- [Expo Hosting setup](https://docs.expo.dev/eas/hosting/get-started/)
- [Expo production deployments](https://docs.expo.dev/eas/hosting/deployments-and-aliases/)