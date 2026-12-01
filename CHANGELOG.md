# changelog

[![Keep a Changelog](https://img.shields.io/badge/Keep%20a%20Changelog-1.0.0-informational)](https://keepachangelog.com/en/1.0.0/)
[![Semantic Versioning](https://img.shields.io/badge/Semantic%20Versioning-2.0.0-informational)](https://semver.org/spec/v2.0.0.html)
![clq validated](https://img.shields.io/badge/clq-validated-success)

Keep the newest entry at top, format date according to ISO 8601: `YYYY-MM-DD`.

Categories, defined in [changemap.json](.github/clq/changemap.json):

- *major* release trigger:
  - `Changed` for changes in existing functionality.
  - `Removed` for now removed features.
- *minor* release trigger:
  - `Added` for new features.
  - `Deprecated` for soon-to-be removed features.
- *bugfix* release trigger:
  - `Fixed` for any bugfixes.
  - `Security` in case of vulnerabilities.

## [1.1.1] - 2026-12-01

### Security

- A Corretto JDK the action installs (the default vendor) is checked on download: setup-java moves from v5 to v6, which
  verifies a Corretto archive against the SHA-256 in Amazon's index (v5 installed it unchecked). Other vendors are
  verified only where setup-java v6 supports it. The configured Java version and vendor are unchanged.

## [1.1.0] - 2026-12-01

### Added

- On an AWS CodeBuild runner, Gradle gets a fixed home (`/tmp/gradle-home`, unless the caller set one) and setup-gradle
  restores its cache over the image's own `~/.gradle`, so builds there reuse the Gradle cache. Nothing changes on
  GitHub's runners.

## [1.0.0] - 2026-08-19

### Added

- Extracted
