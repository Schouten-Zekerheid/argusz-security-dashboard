# Contributing

Thank you for considering a contribution to Argusz.

## Development Setup

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm run build
```

Run the local development stack with:

```bash
composer dev
```

## Checks

Before opening a pull request, run:

```bash
composer test
```

For the broader CI-style checks, run:

```bash
composer ci
```

## Pull Requests

- Keep changes focused.
- Include tests for behavioral changes.
- Avoid committing secrets, local `.env` files, generated logs, database dumps, or organization-specific data.
- Document new configuration keys in `.env.example` and `README.md`.

## Coding Style

PHP code is formatted with Laravel Pint. Blade templates are formatted with
Prettier and the Blade plugin.

## Publishing a fork

Before publishing your own fork or deployment-specific distribution, verify:

- no real `.env` files, API tokens, tenant IDs, webhook URLs, or database dumps are committed;
- no internal company names, domains, users, repositories, pipeline URLs, or customer data remain;
- no screenshots or test fixtures contain real findings, repository names, or hostnames;
- branding assets are either generic or explicitly licensed for public use;
- old git history has been checked for secrets, not just the current working tree.

Check history rather than the checkout, since a removed secret stays reachable:

```bash
git log -p --all | grep -inE "(ghp_|github_pat_|xox[baprs]-|AKIA[0-9A-Z]{16}|-----BEGIN [A-Z ]*PRIVATE KEY)"
git log --all --diff-filter=A --name-only --pretty=format: | sort -u | grep -iE "^\.env$|\.pem$|\.key$|\.sql$"
```
