# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v2.0.26] - 2027-01-01
### Changed
- Update Maven dependencies

## [v2.0.25] - 2026-12-01
### Changed
- Update Maven dependencies

## [v2.0.24] - 2026-11-18
### Changed
- Update Maven dependencies

## [v2.0.23] - 2026-10-01
### Changed
- Update Maven dependencies

## [v2.0.22] - 2026-09-01
### Changed
- Update Maven dependencies

## [v2.0.21] - 2026-08-01
### Changed
- Update Maven dependencies

## [v2.0.20] - 2026-07-01
### Changed
- Update Maven dependencies

## [v2.0.19] - 2026-06-01
### Changed
- Update Maven dependencies

## [v2.0.18] - 2026-05-01
### Changed
- Update Maven dependencies

## [v2.0.17] - 2026-04-01
### Changed
- Update Maven dependencies

## [v2.0.16] - 2026-03-01
### Changed
- Update Maven dependencies

## [v2.0.15] - 2026-02-01
### Changed
- Update Maven dependencies

## [v2.0.14] - 2025-12-01
### Changed
- Update Maven dependencies

## [v2.0.13] - 2025-11-01
### Changed
- Update Maven dependencies

## [v2.0.12] - 2025-10-01
### Changed
- Update Maven dependencies

## [v2.0.11] - 2025-09-01
### Changed
- Update Maven dependencies

## [v2.0.10] - 2025-08-01
### Changed
- Update Maven dependencies

## [v2.0.9] - 2025-07-01
### Changed
- Update Maven dependencies

## [v2.0.8] - 2025-06-01
### Changed
- Update Maven dependencies

## [v2.0.7] - 2025-05-01
### Changed
- Update Maven dependencies

## [v2.0.6] - 2025-04-01
### Changed
- Update Maven dependencies

## [v2.0.5] - 2025-03-01
### Changed
- Update Maven dependencies

## [v2.0.4] - 2025-02-01
### Changed
- Update Maven dependencies

## [v2.0.3] - 2025-01-01
### Changed
- Update Maven dependencies

## [v2.0.2] - 2024-12-01
### Changed
- Update Maven dependencies

## [v2.0.1] - 2024-11-29
### Fixed
- Add null check if breaking changes should be printed

## [v2.0.0] - 2024-11-06
### Added
- Support `Security` and `Deprecated` for conventional commits

### Fixed
- GitLogParser.splitGitLog() method and type detection fixed

BREAKING CHANGE: Conventional commits starting with `fix(security)` now
appear in the `Security` category instead of `Fixed`.

## [v1.2.0] - 2024-11-04
### Added
- Add Deprecated as additional Category
- Add Security as additional Category

### Fixed
- An exception occurred during auto release without changes

## [v1.1.1] - 2024-11-01
### Changed
- Update Maven dependencies

## [v1.1.0] - 2024-10-21
### Added
- Auto-generated entries when using Conventional Commits

### Changed
- Update Maven dependencies

## [v1.0.1] - 2024-10-01
### Changed
- Update Maven dependencies

## [v1.0.0] - 2024-09-10
### Added
- Initial release of the Java Keep-A-Changelog Updater.
- Automatic updating of CHANGELOG.md based on commit messages.
- Command-line interface (CLI) for easy integration into CI/CD pipelines.
- Ability to filter commits by type (e.g., feature, bugfix) and scope.
- Detailed usage documentation and example configurations.
- Support for semantic versioning.

[unreleased]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/main...HEAD
[v2.0.26]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.25...v2.0.26
[v2.0.25]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.24...v2.0.25
[v2.0.24]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.23...v2.0.24
[v2.0.23]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.22...v2.0.23
[v2.0.22]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.21...v2.0.22
[v2.0.21]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.20...v2.0.21
[v2.0.20]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.19...v2.0.20
[v2.0.19]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.18...v2.0.19
[v2.0.18]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.17...v2.0.18
[v2.0.17]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.16...v2.0.17
[v2.0.16]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.15...v2.0.16
[v2.0.15]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.14...v2.0.15
[v2.0.14]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.13...v2.0.14
[v2.0.13]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.12...v2.0.13
[v2.0.12]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.11...v2.0.12
[v2.0.11]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.10...v2.0.11
[v2.0.10]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.9...v2.0.10
[v2.0.9]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.8...v2.0.9
[v2.0.8]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.7...v2.0.8
[v2.0.7]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.6...v2.0.7
[v2.0.6]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.5...v2.0.6
[v2.0.5]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.4...v2.0.5
[v2.0.4]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.3...v2.0.4
[v2.0.3]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.2...v2.0.3
[v2.0.2]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.1...v2.0.2
[v2.0.1]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v2.0.0...v2.0.1
[v2.0.0]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v1.2.0...v2.0.0
[v1.2.0]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v1.1.1...v1.2.0
[v1.1.1]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v1.1.0...v1.1.1
[v1.1.0]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v1.0.1...v1.1.0
[v1.0.1]: https://github.com/kirbylink/java-keep-a-changelog-updater/compare/v1.0.0...v1.0.1
[v1.0.0]: https://github.com/kirbylink/java-keep-a-changelog-updater/releases/tag/v1.0.0
