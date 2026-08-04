# Architecture

<!-- Last updated: 2026-08-04 (PR #16) -->

Skillomat is a marketplace where travelers offer their skills for money, goods,
stays, or experiences. This document describes the **current** state of the
codebase: the monorepo foundation (MOB-1) plus authentication (MOB-2), the
marketing landing page (MOB-11), the profile page (MOB-14), and the AWS
deployment (MOB-3). The marketplace domain itself — skill listings, hire/barter
transactions, search — is not built yet.

See [`FEATURES.md`](FEATURES.md) for the shipped-vs-planned feature list and
[`OPERATIONS.md`](OPERATIONS.md) for deploy and runtime detail.

## Monorepo layout

| Path        | Stack                              | Purpose                                  |
| ----------- | ---------------------------------- | ---------------------------------------- |
| `backend/`  | PHP 8.4, Laravel 13                | HTTP API, served by nginx + php-fpm      |
| `web/`      | React 19, Vite, TypeScript         | Single-page app that consumes the API    |
| `infra/`    | Markdown notes                     | Cloud/deploy notes; Terraform still deferred |
| `deploy/`   | Shell                              | Host-side deploy scripts (EC2 bootstrap, smoke tests) |
| `documentation/` | Markdown                      | Specs (`documentation/specs/`) and KB (`documentation/kb/`) |

The mobile app (React Native) is not yet in the repo. Cloud deployment
(EC2 + S3 + CloudFront) shipped in MOB-3, but the infrastructure was
**decommissioned on 2026-08-04** — the host was terminated and every associated
resource deleted, including the final database snapshot, and both deploy workflows
are disarmed to `workflow_dispatch`-only. No production data remains. See
[`OPERATIONS.md`](OPERATIONS.md#production-decommissioned-2026-08-04).

## Backend (Laravel)

- **Entry / routing:** `backend/bootstrap/app.php` registers `routes/web.php`,
  `routes/api.php` (prefix `/api`), and `routes/console.php`. JSON error rendering
  is enabled for `api/*` paths.
- **Controllers:** `backend/app/Http/Controllers/`, with auth controllers under
  `Http/Controllers/Auth/` (`RegisteredUserController`,
  `AuthenticatedSessionController`, `PasswordResetLinkController`,
  `NewPasswordController`, `GoogleController`).
- **Models:** `User` only (`backend/app/Models/User.php`) — fillable
  `name`, `email`, `password`, `google_id`; `password` and `remember_token`
  hidden. Uses Sanctum's `HasApiTokens` for API auth, and overrides
  `sendPasswordResetNotification` so reset links point at the SPA rather than a
  Blade view. No marketplace models yet.
- **Migrations** (`backend/database/migrations/`, run on container start by the
  entrypoint): Laravel defaults (`users`, `cache`, `jobs`), plus
  `personal_access_tokens` (Sanctum) and `add_auth_columns_to_users_table` —
  which adds a nullable unique `google_id` and makes `password` nullable, since
  Google-only accounts never set a local password.

### API routes

All under the `/api` prefix. Auth routes are rate-limited; `/me` and `/logout`
require a Sanctum token.

| Method | Path                         | Controller                              | Throttle | Description                                   |
| ------ | ---------------------------- | --------------------------------------- | -------- | --------------------------------------------- |
| GET    | `/api/health`                | `HealthController@show`                 | —        | Pings MySQL; returns status + DB connectivity |
| POST   | `/api/auth/register`         | `RegisteredUserController@store`        | 10/min   | Create an account                             |
| POST   | `/api/auth/login`            | `AuthenticatedSessionController@store`  | 10/min   | Email + password sign-in                      |
| POST   | `/api/auth/forgot-password`  | `PasswordResetLinkController@store`     | 6/min    | Send the reset email (SES in prod)            |
| POST   | `/api/auth/reset-password`   | `NewPasswordController@store`           | 6/min    | Complete a password reset                     |
| GET    | `/api/auth/google/redirect`  | `GoogleController@redirect`             | —        | Start Google OAuth (Socialite)                |
| GET    | `/api/auth/google/callback`  | `GoogleController@callback`             | —        | Google OAuth return; must match `GOOGLE_REDIRECT_URI` |
| GET    | `/api/auth/me`               | closure → `$request->user()`            | auth     | Current user                                  |
| POST   | `/api/auth/logout`           | `AuthenticatedSessionController@destroy`| auth     | Revoke the token                              |
| GET    | `/up`                        | (framework health)                      | —        | Laravel's built-in health route               |
| GET    | `/`                          | closure → `welcome` view                | —        | Default Laravel welcome page (scaffold)        |

`GET /api/health` returns `{"status":"ok","database":"connected"}` (HTTP 200) when
MySQL responds to `SELECT 1`, or `{"status":"degraded","database":"unreachable"}`
(HTTP 503) when it does not.

## Web (React + Vite)

- **Entry:** `web/src/main.tsx` — `BrowserRouter` + `AuthProvider` wrap the routes.
- **Routes / pages** (`web/src/pages/`):
  - `/` → `LandingPage.tsx` — marketing landing page (hero, skill-category bento,
    how-it-works, trending nomads, CTA, footer, mobile bottom nav). Built in plain
    CSS (`LandingPage.css`, design tokens as scoped variables) with inline-SVG
    icons (`LandingIcons.tsx`) and static content (`landingContent.ts`). The top
    bar is auth-aware via `useAuth`. Signed-out CTAs point to `/register` / `/login`.
  - `/login`, `/register`, `/forgot-password`, `/reset-password`,
    `/auth/google/callback` — auth pages; shared styles in `pages/auth.css`.
  - `/profile` → `ProfilePage.tsx` — user profile page (MOB-14); static copy in
    `profileContent.ts`.
- **Components:** `web/src/components/HealthStatus.tsx` fetches `/api/health` on
  mount and renders a status badge (`loading` / `connected` / `unreachable`),
  styled by `HealthStatus.css`. It is a reusable component, no longer mounted on
  the home route.
- **API access:** Vite dev server proxies `/api/*` to the backend
  (`VITE_API_PROXY`, default `http://localhost:8080`). See `web/vite.config.ts`.

## Data flow (current)

```
Browser ──> web (Vite SPA, :5174 in Docker / :5173 local)
              │  fetch('/api/health')  [proxied]
              ▼
           backend (Laravel via nginx + php-fpm, :8080)
              │  SELECT 1
              ▼
           mysql (:3306)
```

This single flow is the end-to-end proof that the three services are wired
together. Everything else is scaffolding to be built on in later tickets.
