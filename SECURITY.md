# Security Policy

## Supported Versions

Argusz is pre-1.0. Only the latest release on `master` receives security fixes.
Earlier commits are not patched.

| Version | Supported |
| ------- | --------- |
| 0.17.x  | Yes       |
| < 0.17  | No        |

## Reporting a Vulnerability

Do not open a public issue for suspected vulnerabilities.

Report security issues privately through GitHub's [private vulnerability
reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability)
(the "Report a vulnerability" button under this repository's **Security** tab),
or by email to **<REPLACE: real monitored security address>**.

Include:

- a description of the issue;
- affected versions or commits, if known;
- reproduction steps;
- impact and suggested remediation, if available.

We aim to acknowledge reports within five working days and to agree a
disclosure timeline with the reporter. Fixes are coordinated before public
disclosure where that is appropriate.

## Scope

In scope:

- authentication and session handling, for both the local and Entra ID providers;
- authorisation and role or permission bypass;
- OIDC validation on the ingest endpoint, including repository allowlist bypass;
- injection or unsafe rendering of scanner-supplied data, since SARIF input is untrusted;
- exposure of findings across tenant, service, or role boundaries;
- credential handling for the Jira and Teams integrations.

Out of scope:

- findings that require an already-compromised administrator account;
- issues in an operator's own deployment configuration, for example a publicly
  exposed instance without authentication, or Telescope left enabled in production;
- vulnerabilities in the scanners themselves — report those upstream;
- missing hardening headers with no demonstrable impact.

## Sensitive Data

Argusz handles security findings and integrations with external systems. Never
commit:

- `.env` files with real values;
- API tokens or webhook URLs;
- Azure tenant/client secrets;
- Jira credentials;
- database dumps;
- logs containing scan results or user data;
- screenshots containing internal repositories, users, customers, or findings.

This applies to issue reports and pull request descriptions as much as to code.
