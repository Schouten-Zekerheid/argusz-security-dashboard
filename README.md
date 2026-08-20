# Argusz Security Dashboard

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PHP 8.4+](https://img.shields.io/badge/PHP-8.4%2B-777BB4.svg)](https://www.php.net/)
[![Laravel 12](https://img.shields.io/badge/Laravel-12-FF2D20.svg)](https://laravel.com/)
[![Quality Assurance](https://github.com/Schouten-Zekerheid/argusz-security-dashboard/actions/workflows/quality_assurance.yml/badge.svg)](https://github.com/Schouten-Zekerheid/argusz-security-dashboard/actions/workflows/quality_assurance.yml)

Argusz is an open-source security dashboard for CI/CD scan results. It collects
findings from security tools, groups them by service and repository, and turns
raw scanner output into operational views for developers, security teams, and
management.

The application supports four main categories of security scans:

- **SCA** (for example, `Trivy`, `Snyk`) for vulnerabilities in dependencies and containers.
- **SECRETS** (for example, `Gitleaks`, `Trufflehog`) for leaked secrets.
- **SAST** (for example, `Semgrep`, `Sobelow`) for static code analysis.
- **IaC** (for example, `Checkov`, `tfsec`, `terrascan`, `kics`) for Infrastructure as Code misconfigurations.

Thanks to the universal **SARIF v2.1.0** integration, Argusz can process results
from any type of scanner that exports this format.

---

## Screenshots

<!-- TODO: replace the placeholders below with real images before publishing.
     Generate them from seeded demo data (`php artisan db:seed --class=DemoDataSeeder`),
     never from real scan results. Store under docs/screenshots/. -->

|                        |                                                    |
| ---------------------- | -------------------------------------------------- |
| ![Service overview](docs/screenshots/services.png)   | Services ranked by open findings and risk. |
| ![Finding detail](docs/screenshots/finding.png)      | A single finding with source context and lifecycle state. |
| ![Trends](docs/screenshots/trends.png)               | MTTR, SLA aging, and risk velocity over time. |

---

## Contents

- [How it works](#how-it-works)
- [Features](#features)
- [Finding lifecycle](#finding-lifecycle)
- [Tech Stack](#tech-stack)
- [Requirements](#requirements)
- [Local Installation](#local-installation)
- [Configuration](#configuration)
- [Ingest API](#ingest-api)
- [CI/CD Scanning Workflows](#cicd-scanning-workflows)
- [Blocking the pipeline on findings](#blocking-the-pipeline-on-findings)
- [Deploying to production](#deploying-to-production)
- [Quality Checks](#quality-checks)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)

---

## How it works

```
┌──────────────────────┐
│ Your repository      │
│ GitHub Actions       │
│                      │
│  Trivy   → SARIF     │
│  Gitleaks→ SARIF     │
│  Semgrep → SARIF     │
│  Checkov → SARIF     │
└──────────┬───────────┘
           │ ci-pusher.php normalises all SARIF into one payload
           │ OIDC token minted per run — no stored API keys
           ▼
    POST /api/ingest ──► ┌──────────────────────────────┐
                         │ Argusz                       │
                         │                              │
                         │ validate OIDC + allowlist    │
                         │ fingerprint each finding     │
                         │ diff against previous run    │
                         │ assign lifecycle state       │
                         └──────────────┬───────────────┘
                                        │
                    ┌───────────────────┼───────────────────┐
                    ▼                   ▼                   ▼
              MongoDB              Dashboard            Jira / Teams
            (scan data)         (views, trends)          (optional)
```

Findings are fingerprinted so the same issue is recognised across runs. That is
what makes the lifecycle states below possible, and it is the difference between
a dashboard and a pile of scanner logs.

## Features

- Ingest API for CI/CD pipelines.
- Configurable GitHub Actions OIDC validation for trusted scan submissions.
- Service, repository, pipeline-run, and finding views.
- Finding lifecycle tracking with open, resolved, returning, and snoozed states.
- Pipeline gating on blocking findings, with snoozes honoured.
- Trend analysis with MTTR, SLA aging, risk velocity, and repository comparison.
- Role-based access control with Spatie Permission.
- Optional issue tracker integration, with Jira as the current provider.
- Optional critical-finding notifications, with Microsoft Teams as the current provider.
- Audit logs for administrative actions.

## Finding lifecycle

Every finding carries a state rather than simply existing or not existing:

| State         | Meaning                                                              |
| ------------- | -------------------------------------------------------------------- |
| **open**      | Present in the latest scan and not yet addressed.                     |
| **resolved**  | Present in an earlier scan, absent from the latest one.               |
| **returning** | Was resolved, and has appeared again.                                 |
| **snoozed**   | Consciously accepted for now, and excluded from pipeline gating.      |

`returning` is the state worth paying attention to. A vulnerability that was
fixed and came back usually means a pinned dependency drifted or a patch was
reverted — a different problem from one nobody has looked at yet. Dashboards that
only track open and closed collapse both into the same number.

## Tech Stack

- PHP 8.4
- Laravel 12
- Livewire 4
- Blade
- Tailwind CSS
- Vite
- Chart.js
- MySQL or another relational database for users, roles, sessions, queues, and audit logs
- MongoDB for security scan data

Scan data lives in MongoDB because findings are deeply nested documents whose
shape varies per scanner; users, roles, sessions, queues, and audit logs use a
relational database where transactional integrity matters.

## Requirements

- PHP 8.4 or newer
- Composer
- Node.js 24 or newer
- npm 11 or newer
- A relational database supported by Laravel
- MongoDB

## Local Installation

Argusz needs both a relational database and a running MongoDB instance before
migrations and the app will work. Set `DB_*` and `DOCUMENTDB_*` in your `.env`
(see [Configuration](#configuration)) first.

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan db:seed
npm run build
```

`db:seed` creates the `management` and `developer` roles and their permissions.
Create your first administrator with local password login:

```bash
php artisan argusz:create-admin
```

To explore the dashboard with example data, seed demo services and findings
(requires a running MongoDB; disabled in production):

```bash
php artisan db:seed --class=DemoDataSeeder
```

For local development:

```bash
composer dev
```

This starts the Laravel server, queue listener, log tail, Vite dev server, and
Nightwatch agent.

Laravel Telescope is available for debugging but disabled by default. Enable it
in local development with:

```dotenv
TELESCOPE_ENABLED=true
```

> **Never enable Telescope in production.** It records requests, including
> ingest payloads containing findings.

## Configuration

Set the application name and optional logo:

```dotenv
APP_NAME=Argusz
APP_LOGO=
APP_LOGO_ALT="${APP_NAME}"
AUTH_PROVIDER=local
SCM_PROVIDER=github
```

Configure your databases. Argusz uses a relational database for users, roles,
sessions, queues, and audit logs, and MongoDB for security scan data. Both must
be reachable before the app will start.

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=argusz
DB_USERNAME=root
DB_PASSWORD=

DOCUMENTDB_DSN=mongodb://127.0.0.1:27017
DOCUMENTDB_DATABASE=argusz
DOCUMENTDB_TLS=false
```

Configure the source control integration. GitHub is the current provider used
for source links, code snippets, and default-branch lookup:

```dotenv
SCM_PROVIDER=github
GITHUB_API_URL=https://api.github.com
GITHUB_TOKEN=
```

Configure GitHub Actions OIDC validation for ingest. `OIDC_ALLOWED_REPOSITORIES`
is required before the ingest API accepts tokens:

```dotenv
OIDC_ISSUER=https://token.actions.githubusercontent.com
OIDC_JWKS_URL=https://token.actions.githubusercontent.com/.well-known/jwks
OIDC_AUDIENCE=security-dashboard
OIDC_ALLOWED_REPOSITORIES=your-org/your-repo,your-org/another-repo
```

Optionally restrict admin-created users to one or more email domains:

```dotenv
USER_ALLOWED_EMAIL_DOMAINS=example.com,example.org
```

Configure authentication. Two providers are available:

`local` (default) uses email/password accounts. Create the first administrator
with `php artisan argusz:create-admin`; additional users are managed in-app.

```dotenv
AUTH_PROVIDER=local
```

`azure` uses Microsoft Entra ID (Azure AD) single sign-on. Users must already
exist with a role assigned before they can sign in:

```dotenv
AUTH_PROVIDER=azure
AZURE_CLIENT_ID=
AZURE_CLIENT_SECRET=
AZURE_REDIRECT_URI=
AZURE_TENANT_ID=
```

Optional issue tracker integration. Jira is the current provider. Leave
`ISSUE_TRACKER_ENABLED=false` to run without issue tracker actions:

```dotenv
ISSUE_TRACKER_PROVIDER=jira
ISSUE_TRACKER_ENABLED=false
ISSUE_TRACKER_SYNC_STATUSES=false
JIRA_URL=
JIRA_USERNAME=
JIRA_API_TOKEN=
JIRA_PROJECT_KEY=
JIRA_STATUS_DONE=Done
JIRA_STATUS_REOPEN="To Do"
```

Optional critical-finding notifications. Microsoft Teams is the current
provider:

```dotenv
NOTIFICATION_PROVIDER=teams
CRITICAL_FINDING_NOTIFICATIONS_ENABLED=false
TEAMS_WEBHOOK_URL=
```

## Ingest API

CI/CD workflows submit scan results to:

```http
POST /api/ingest
```

The request must include a valid Bearer token from GitHub Actions OIDC. The
payload includes repository metadata, branch, commit, actor, environment, and
findings per supported tool.

Authentication uses a token minted per workflow run and validated against
`OIDC_ISSUER`, `OIDC_AUDIENCE`, and the `OIDC_ALLOWED_REPOSITORIES` allowlist.
No long-lived API key is stored in the scanning repository.

## CI/CD Scanning Workflows

The `.github/workflows/` directory contains reusable workflows that run the
supported scanners (Trivy, Gitleaks, Semgrep, Checkov), normalize their SARIF
output with `ci-pusher.php`, and push results to a running Argusz instance.

Two helper scripts live in the project root because pipelines run them
standalone, outside a booted Laravel application:

| Script               | Purpose                                                                                                        |
| -------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ci-pusher.php`      | Collects `.sarif` and `.json` output from a results directory, normalises it into a single payload, and posts it to `/api/ingest`. |
| `check-blocking.php` | Inspects the normalised payload and exits non-zero if any non-snoozed blocking finding is present.               |

To use these workflows in your own repositories, configure the following in the
scanning repository's GitHub settings:

- **Secret `DASHBOARD_URL`** — base URL of your Argusz instance.
- **Secret `CROSS_READ_REPO_TOKEN`** — token used to trigger and read scan runs.
- **Variable `OIDC_AUDIENCE`** — must match `OIDC_AUDIENCE` in your Argusz `.env`
  (defaults to `security-dashboard` if unset).

The repository submitting scans must also be listed in `OIDC_ALLOWED_REPOSITORIES`
on the Argusz instance, otherwise ingest is rejected.

## Blocking the pipeline on findings

`check-blocking.php` lets a build fail on serious findings while respecting
snoozes set in the dashboard. It fetches snoozed fingerprints for the target
repository, removes them from consideration, and exits `1` if anything blocking
remains.

```bash
php check-blocking.php normalized-payload.json
```

Default blocking rules:

| Tool     | Blocks on                 |
| -------- | ------------------------- |
| Gitleaks | any finding               |
| Trivy    | severity `CRITICAL`       |
| Semgrep  | `tool_severity` `ERROR`   |
| Checkov  | severity `CRITICAL`, `HIGH` |

Exit codes: `0` when nothing blocking remains (or everything blocking is
snoozed), `1` when one or more non-snoozed blocking findings are present.

Required environment variables:

| Variable                         | Source                        |
| -------------------------------- | ----------------------------- |
| `DASHBOARD_URL`                  | your Argusz instance          |
| `TARGET_REPO_URL`                | repository being scanned      |
| `ACTIONS_ID_TOKEN_REQUEST_TOKEN` | injected by GitHub Actions    |
| `ACTIONS_ID_TOKEN_REQUEST_URL`   | injected by GitHub Actions    |

Because snoozes are read at gate time, accepting a finding in the dashboard
unblocks the pipeline without editing an ignore file in the repository.

## Deploying to production

Argusz stores security findings and integration credentials. Treat the instance
as sensitive infrastructure.

- Set `APP_ENV=production`, `APP_DEBUG=false`, and a unique `APP_KEY`.
- Keep `TELESCOPE_ENABLED=false`.
- Serve over HTTPS only, and do not expose the instance to the public internet
  without authentication in front of it.
- Run a queue worker — ingest processing and notifications are queued.
- Set `OIDC_ALLOWED_REPOSITORIES` explicitly. Ingest is rejected until it is set.
- Enable `DOCUMENTDB_TLS=true` for any MongoDB instance not on localhost.
- Scope `GITHUB_TOKEN` to read-only access on the repositories you link.

## Quality Checks

```bash
composer test
composer ci
```

The project includes PHPUnit tests, Laravel Pint, Prettier for Blade templates,
PHPStan, Rector, and PHP Insights checks.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md).

Forking Argusz for your own deployment? See the publishing checklist in
[CONTRIBUTING.md](CONTRIBUTING.md#publishing-a-fork) before making a repository
public.

## Security

See [SECURITY.md](SECURITY.md). Do not report vulnerabilities in public issues.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
