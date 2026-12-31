# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com),
and this project adheres to [Semantic Versioning](https://semver.org).

## [Unreleased]

## [0.4.1] - 2026-12-31

### Added

- Added `validate-config.sh` to validate Renovate configuration with the pinned
Docker image.
- Unit tests for the new formatter script, covering TTY/non-TTY modes,
deduplication, and parsing.
- Pinned environment management using `uv` and `pyproject.toml` to ensure
consistent execution.
- GitHub Action workflow to automatically test the log formatter on push/PR.

### Fixed

- Scoped linter and unit-test presets to `packageRules`, avoiding invalid
top-level package-rule settings.

### Changed

- Updated the Renovate container image to v44.
- Documentation: Updated README with "Known Issues and Limitations" regarding
public vulnerability disclosure and provided mitigation strategies for
`renovate.json`.
- Replaced the in-line Perl log processing script within `run-renovate.sh` with
a dedicated Python script (`tools/format-renovate-logs.py`) for better
maintainability and reliability.

## [0.4.0] - 2026-04-27

### Added

- Support for post-upgrade script execution via `allowedCommands` and
`allowShellExecutorForPostUpgradeCommands` global settings

## [0.3.1] - 2026-03-30

### Added

- Documentation for migrating to Systemd `.service` and `.timer` units.
- Unbuffered Perl-based log filtering in `run-renovate.sh` for clean
`LVL [repo] msg` output.
- Conditional timestamping logic to prevent duplication in system journals.

### Changed

- Optimized `docker-compose.yml` with persistent volume caching.
- Refactored `run-renovate.sh` to support dual-stream logging (JSON to file,
plain-text to console).

## [0.3.0] - 2026-03-19

### Changed

- Suppress security labels in PRs and Dashboards to avoid disclosing security
vulnerabilities in client code.

## [0.2.0] - 2026-03-16

### Added

- Centralized status tracking and manual PR triggers via Dependency Dashboard.
- Automatic resolution of simple merge conflicts via
`rebaseWhen: 'conflicted'`.
- Dual-source security vulnerability scanning (GitHub/OSV) with rate-limit
bypass.
- Persistent tool cache via `containerbaseDir`.

### Fixed

- Migrated to the `full` Docker image to resolve slim image `arm64` lockfile
artifact upload failures.

### Changed

- Include version number in changelog anchors.

## [0.1.0] - 2026-03-15

### Added

- Initial automated Renovate bot setup for Raspberry Pi 4.
- Docker Compose configuration with pinned Renovate version.
- Modular `config.js` using environment variables for privacy.
- Dedicated `run-renovate.sh` script for cron automation.
- Pre-commit hooks for `shellcheck`, `markdownlint-cli2`, and basic hygiene.
- `LICENSE` (MIT) and `README.md` with setup instructions.
- `.dockerignore` safety mechanism to prevent credential leaks.

[Unreleased]: https://github.com/Marlon-Gomes/renovate-pi-bot/compare/v0.4.1...HEAD
[0.4.1]: https://github.com/Marlon-Gomes/renovate-pi-bot/releases/tag/v0.4.1
[0.4.0]: https://github.com/Marlon-Gomes/renovate-pi-bot/releases/tag/v0.4.0
[0.3.1]: https://github.com/Marlon-Gomes/renovate-pi-bot/releases/tag/v0.3.1
[0.3.0]: https://github.com/Marlon-Gomes/renovate-pi-bot/releases/tag/v0.3.0
[0.2.0]: https://github.com/Marlon-Gomes/renovate-pi-bot/releases/tag/v0.2.0
[0.1.0]: https://github.com/Marlon-Gomes/renovate-pi-bot/releases/tag/v0.1.0
