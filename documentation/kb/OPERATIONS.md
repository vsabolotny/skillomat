# Operations

<!-- Last updated: 2026-08-04 (PR #16, production decommissioned) -->

## Production decommissioned (2026-08-04)

**Skillomat no longer has running production infrastructure.** It was torn down
deliberately to stop AWS spend, not because of an incident. This went further than
a stop: the instance was **terminated** and its resources **deleted**. Local
development is unaffected.

Everything lived in `eu-central-1`, in an AWS account **shared with DrinkWise** —
so any future work here must **scope commands to explicit Skillomat resource IDs,
never a wildcard or bulk operation.** Locally that account is the `drinkwise` CLI
profile, *not* the default one.

### Deleted

EC2 instance (terminated), its 30 GB root EBS volume (`DeleteOnTermination`),
the Elastic IP (released — the address is gone for good), the CloudFront
distribution, the `skillomat-web-prod` S3 bucket, the `skillomat-ec2-sg` security
group, the SSM instance profile and role, the `skillomat-dlm-role`, the nightly
DLM snapshot policy, both IAM users (`skillomat-admin`, `skillomat-ci-deploy`)
with their access keys, and the 7 automated nightly snapshots.

### What survives

**One EBS snapshot** — the sole remaining copy of the production database. Tagged
`Name=skillomat-pre-shutdown-2026-08-04` / `retain=permanent`, 30 GB, taken *after*
a clean `docker compose down`, so it is application-consistent rather than merely
crash-consistent. It is not managed by any lifecycle policy and will not age out.

```bash
export AWS_PROFILE=drinkwise AWS_REGION=eu-central-1
aws ec2 describe-snapshots --owner-ids self \
  --filters Name=tag:retain,Values=permanent Name=tag:app,Values=skillomat \
  --query 'Snapshots[].[SnapshotId,StartTime,Description]' --output text
```

**Do not delete this snapshot** unless you accept permanently losing every account,
Google SSO link and profile created before 2026-08-04.

Residual cost is roughly **$1/month** for that snapshot. Everything else is $0.

Also still present, now inert: the GitHub Actions secrets (`AWS_DEPLOY_ACCESS_KEY`,
`EC2_INSTANCE_ID`, `CLOUDFRONT_DISTRIBUTION_ID`, `S3_BUCKET`, `CLOUDFRONT_URL`,
the `GOOGLE_*` values). The AWS credentials among them are dead — their IAM users
no longer exist. They are kept only as a record of which values a rebuild needs.

### Bringing Skillomat back

There is no "start the instance" path any more — the infrastructure must be
**recreated** by re-running the one-time provisioning runbook in
[`documentation/specs/2026-06-18-MOB-3-aws-cloudfront-deploy.md`](../specs/2026-06-18-MOB-3-aws-cloudfront-deploy.md):
new EC2 host, security group, SSM role, Elastic IP, S3 bucket, CloudFront
distribution, and fresh IAM deploy credentials (the old keys are deleted, so the
GitHub secrets must be re-issued).

To recover the existing data rather than starting empty, create a volume from the
surviving snapshot in the target AZ and mount it on the new host before first boot,
so Docker finds the existing `mysql-data` contents. Then restore the `push:`
triggers in both deploy workflows — each keeps its original trigger block verbatim
in a header comment.

The Google OAuth client also needs its authorized redirect URI updated: a rebuilt
CloudFront distribution gets a **new** domain, and `GOOGLE_REDIRECT_URI` must match
it exactly (see the MOB-13 notes below).

## Local environment (Docker Compose)

Local development is unaffected by the production shutdown.
`docker compose up --build` boots the full stack.

| Service   | Image / build        | Host port | Container port | Notes                                   |
| --------- | -------------------- | --------- | -------------- | --------------------------------------- |
| `mysql`   | `mysql:8.4`          | 3306      | 3306           | Volume `mysql-data`; healthcheck on ping |
| `backend` | `./backend`          | 8080      | 80             | nginx + php-fpm; waits for mysql healthy |
| `web`     | `./web`              | 5174      | 5173           | Vite dev server; depends on backend      |

Health probe: `curl http://localhost:8080/api/health` →
`{"status":"ok","database":"connected"}`.

## Environment variables

| Variable               | Used by   | Default (local)         | Purpose                                        |
| ---------------------- | --------- | ----------------------- | ---------------------------------------------- |
| `DB_CONNECTION`        | backend   | `mysql`                 | Laravel DB driver                              |
| `DB_HOST`              | backend   | `mysql`                 | DB host (compose service name)                 |
| `DB_PORT`              | backend   | `3306`                  | DB port                                        |
| `DB_DATABASE`          | backend   | `skillomat`             | DB name                                        |
| `DB_USERNAME`          | backend   | `skillomat`             | DB user                                        |
| `DB_PASSWORD`          | backend   | `secret`                | DB password (local dev only)                   |
| `MYSQL_ROOT_PASSWORD`  | mysql     | `rootsecret`            | Root password (local dev only)                 |
| `VITE_API_PROXY`       | web       | `http://localhost:8080` | Where the SPA proxies `/api/*`                 |
| `VITE_HMR_CLIENT_PORT` | web       | `5174` (Docker)         | Browser-facing port for Vite HMR over mapping  |

`backend/.env` is created from `backend/.env.example` on first container boot; the
entrypoint runs `php artisan key:generate` if no `APP_KEY` is present. Real `.env`
files are never committed (only `.env.example`).

## CI

`.github/workflows/ci.yml` runs on every pull request and on push to `main`.

| Job                | Steps                                                              |
| ------------------ | ----------------------------------------------------------------- |
| Backend (Laravel)  | `composer install` → Pint (`--test`) → PHPUnit (in-memory SQLite) |
| Web (React)        | `npm ci` → ESLint → `tsc` typecheck → Vitest                       |

GitHub runs GitGuardian secret scanning on PRs.

## Deploy workflows (MOB-3)

> **Disarmed (2026-08-04).** Both workflows are `workflow_dispatch`-only, and the
> infrastructure they deployed to no longer exists — see "Production
> decommissioned" above. Their AWS credentials are dead too (the IAM users were
> deleted). The table below describes the `push → main` triggers as they were, and
> as they would be again after a rebuild; the job steps themselves are unchanged.

Two path-filtered workflows fire on `push → main`:

| Workflow              | Triggers on (paths)                                          | What it does                                                                                              |
| --------------------- | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| `deploy-web.yml`      | `web/**`, the workflow file                                  | `npm ci` → `npm run build` → `aws s3 sync dist/` → CloudFront invalidation → frontend smoke test          |
| `deploy-backend.yml`  | `backend/**`, `docker-compose.prod.yml`, the workflow file   | AWS SSM `send-command` to the EC2 host → `git reset` → `DOCKER_BUILDKIT=1 docker build` → `compose up -d` → `/api/health` curl → smoke test |

Both need GitHub secrets (`AWS_DEPLOY_ACCESS_KEY`/`_SECRET_KEY`, `EC2_INSTANCE_ID`,
`S3_BUCKET`, `CLOUDFRONT_DISTRIBUTION_ID`, `CLOUDFRONT_URL`). Until the one-time AWS
setup + secrets exist, these runs fail at the `configure-aws-credentials` step.

## Deploy (AWS MVP — MOB-3)

First public deployment: one CloudFront distribution fronts both tiers —
`default → S3` (React build), `/api/* → EC2 Elastic IP` — so the SPA's relative
`/api` calls stay same-origin. The EC2 host (Amazon Linux 2023, `eu-central-1`)
runs `docker-compose.prod.yml`: the backend container + MySQL (named volume,
nightly EBS snapshots via DLM). No RDS / ALB / Redis in the MVP.

The AWS resources (EC2, S3, CloudFront, IAM, secrets) are provisioned **manually,
once**, per the runbook in
`documentation/specs/2026-06-18-MOB-3-aws-cloudfront-deploy.md`. Host-side config:
`docker-compose.prod.yml`, `deploy/ec2-bootstrap.sh`, `deploy/smoke-tests.sh`,
`backend/.env.production.example`.

### Production environment variables

In production every value is supplied via the host `/opt/skillomat/.env` (mode 600,
gitignored) and consumed by `docker-compose.prod.yml` variable substitution — not
baked into the image. `APP_ENV=production`, `APP_DEBUG=false`, and `APP_KEY` is
**generated once and pinned** (never regenerated on deploy). The backend entrypoint
caches config + routes when `APP_ENV=production`. Additional prod vars:
`APP_URL` / `APP_FRONTEND_URL` (the CloudFront URL), `DB_ROOT_PASSWORD`, and the
mail/Google vars below.

**Every prod env var must be explicitly listed in `docker-compose.prod.yml`'s
`environment:` block, not just set in the host `.env`.** Compose only forwards
variables it declares — a value present in `/opt/skillomat/.env` but missing from
the compose file's `environment:` map never reaches the container (see MOB-13
below for the bug this caused).

### Google OAuth (Socialite) — MOB-13

Google sign-in reads `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` / `GOOGLE_REDIRECT_URI`
(all three passed through `docker-compose.prod.yml`, defaulting to empty so a host
without a Google OAuth client still boots with sign-in disabled). To enable it:

1. Create an OAuth 2.0 client at https://console.cloud.google.com/apis/credentials
   with authorized redirect URI `https://<cloudfront-domain>/api/auth/google/callback`
   — it must match `GOOGLE_REDIRECT_URI` exactly, or Google rejects the request.
2. Set the three values as GitHub Actions repo secrets: `gh secret set GOOGLE_CLIENT_ID`
   (and `_SECRET`, `_REDIRECT_URI`) — each prompts for the value, nothing echoes.
3. `deploy-backend.yml` syncs them into the host `/opt/skillomat/.env` and restarts
   the backend container on every deploy (see below) — no SSH or manual host edit
   needed. To push a rotated secret without a code change, trigger the workflow
   manually (`workflow_dispatch`).

**How the sync works:** the "Deploy via SSM Send-Command" step builds an
`export GOOGLE_...=...` prelude with jq's `@sh` filter (safe shell-quoting for
any character the secret might contain), sends it as part of the SSM command
script, and on the host greps out any existing `GOOGLE_*` lines from `.env`
before appending fresh ones — idempotent, no duplicate lines across deploys.
The write is bracketed with `set +x` so the values are never traced into
SSM/CloudWatch command output; GitHub separately redacts any occurrence of
these secret values from the Actions job log. Trade-off: the raw values still
pass through the SSM `send-command` API call and land in AWS's own SSM run
history (same AWS account, not public) — consistent with how `DB_PASSWORD`/
`APP_KEY` are already handled (host `.env`, no Secrets Manager/Parameter Store
layer). Revisit with SSM Parameter Store SecureString if tighter isolation is
ever needed.

A `redirect_uri` that's present but wrong produces Google's `redirect_uri_mismatch`;
a `redirect_uri` that never reached the container (the pre-MOB-13 bug) produces
`invalid_request: missing required parameter: redirect_uri`.

### Email (SES) — MOB-7

Production transactional email (currently just the MOB-2 password-reset link) is sent
through **AWS SES**. Until SES is provisioned the host keeps `MAIL_MAILER=log`, which
writes emails to `storage/logs` instead of delivering them. The app code is already
wired (`aws/aws-sdk-php` + the `ses` mailer in `config/mail.php`); the remaining work is
a one-time AWS setup the operator does by hand. Region must match `AWS_DEFAULT_REGION`
(default `eu-central-1`, the EC2 host region) — SES identities are per-region.

One-time provisioning:

1. **Verify a sender identity** in SES (`eu-central-1`). With no custom domain yet,
   verify a single email address; click the confirmation link SES emails you. Set
   `MAIL_FROM_ADDRESS` in the host `/opt/skillomat/.env` to that exact address.
2. **DKIM + SPF.** If/when a domain is verified, enable Easy DKIM (add the 3 CNAME
   records SES gives you) and an SPF TXT record (`v=spf1 include:amazonses.com ~all`)
   so mail isn't spam-filtered. A bare verified email address skips DNS but has weaker
   deliverability.
3. **Leave the sandbox.** New SES accounts can only send to verified addresses — request
   production access to send to anyone.
4. **Grant send permission.**
   - *Preferred — IAM instance role (no stored secret):* attach a policy allowing
     `ses:SendEmail` + `ses:SendRawEmail` to the EC2 instance profile, and leave
     `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` **unset** in the host `.env`. The AWS
     SDK reads credentials from instance metadata.
   - *Fallback — static IAM user:* create a dedicated SES user with the same policy and
     put its keys in the host `.env`. Long-lived secret to rotate; only use if an
     instance role isn't an option.
5. **Flip the switch.** Set `MAIL_MAILER=ses` in the host `.env` and
   `docker compose -f docker-compose.prod.yml up -d backend`.

Smoke test from the host:
`docker compose -f docker-compose.prod.yml exec backend php artisan tinker`
→ `Password::sendResetLink(['email' => '<a-verified-address>']);`
Confirm the email arrives (check spam) with the reset link pointing at the CloudFront
SPA `/reset-password` route.
