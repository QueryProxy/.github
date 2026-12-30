# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This repository holds organization defaults and is not versioned.

## [Unreleased]

### Added

- `.editorconfig` and `.gitattributes` for consistent editing and line endings.
- A `CI` workflow that lints Markdown (with a minimal `.markdownlint-cli2.yaml`) and checks links.
- Dependabot configuration for GitHub Actions updates.
- This changelog.

### Changed

- The security contact address is now `info@muhammetsafak.com`; the same address replaces the previous contact address in the code of conduct, contributing, governance, support and profile documents.
- `SECURITY.md` now follows the repository standard: GitHub Private Vulnerability Reporting is the primary channel, email is the fallback, and the response commitment is 7 days.
- The organization license is stated as `AGPL-3.0-only` (previously `AGPL-3.0-or-later`).
- The organization profile describes QueryProxy v0.5.0: the release announcement, migration management, the 0.4 features (SSO, SCIM, REST API, Helm chart, external secrets), the `qp` repository in the projects table, and the tamper-evident audit log.
- Issue templates use `v0.5.0` as the version example; the bug report lists Kubernetes (Helm), SQL Server as an application database, and the SSO / SCIM, REST API, `qp` and external secret areas.
- `SECURITY.md` and `SUPPORT.md` cover the Helm deployment, the authentication surfaces added in 0.4 (OIDC, SCIM, API tokens) and the new documentation pages.

[Unreleased]: https://github.com/QueryProxy/.github/commits/main
