# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.2] - 2026-11-04
### Changed
- Replaced the unused `phpdocumentor/reflection` dependency with direct `nikic/php-parser` and `phpdocumentor/type-resolver` requirements.
- Updated the version shown by `wphd --version` to the current release.

### Composer
- Changed `nikic/php-parser` from `v5.7.0` to `v5.9.0`.
  - v5.8.0: formatting-preserving printer and keyword emulator fixes; the pipe operator is no longer supported in the constant expression evaluator; `void` parameter types now raise a recoverable parse error. Release notes: https://github.com/nikic/PHP-Parser/releases/tag/v5.8.0
  - v5.9.0: adds support for PHP 8.6 partial function application, rejects invalid Unicode escapes above `\u{10FFFF}` and fixes a warning on float hex/binary/octal literals with PHP 8.6. Release notes: https://github.com/nikic/PHP-Parser/releases/tag/v5.9.0
- Removed `phpdocumentor/reflection` (`6.4.4`) as a runtime dependency.
- Removed `symfony/polyfill-php80` (`v1.33.0`), it is no longer pulled in at runtime.

## [1.5.1] - 2026-04-07
### Changed
- Removed the direct `symfony/polyfill-php80` dependency, now relying on transitive dependency resolution while keeping PHP 8.2+ as the minimum supported version.

## [1.5.0] - 2026-02-27
### Added
- Rector configuration and integration for automated code refactoring.
- Nullable type hints to setters and `Since` constructor for improved type safety.

### Changed
- Refactored and improved codebase to align with modern PHP standards using Rector.
- Updated Composer dependencies and requirements.
- Updated documentation, including README and test documentation.
- Improved and updated templates for documentation output.
- Renamed CLI binary to `wphd`.

### Fixed
- Fixed SVG filename in logos documentation.
- Various minor bug fixes and improvements across the codebase and tests.

## [1.4.0] - 2024-05-06
### Changed
- Symfony Composer requirement changed to `"^5.0 || ^6.0 || ^6.1 || ^6.2"`.

## [1.3.1] - 2023-02-22
### Fixed
- A cast for a hook function call is now handled correctly. ( [#18](https://github.com/pronamic/wp-documentor/issues/18) )

## [1.3.0] - 2022-07-18
### Fixed
- Files can now also be excluded via the `--exclude` option. ( [#13](https://github.com/pronamic/wp-documentor/issues/13) )

### Added
- Added support for the `@ignore` tag. ( [#14](https://github.com/pronamic/wp-documentor/issues/14) )

## [1.2.0] - 2022-01-27
### Fixed
- List of arguments is empty when `apply_filters` is returned instead of assigned to variable (props [@LuigiPulcini](https://github.com/LuigiPulcini)). ( [#11](https://github.com/pronamic/wp-documentor/issues/11) )

### Added
- Added `--prefix` option (props [@LuigiPulcini](https://github.com/LuigiPulcini)). ( [#10](https://github.com/pronamic/wp-documentor/pull/10) )

## [1.1.1] - 2021-06-10
### Changed
- Progress bar now shows the file being processed.

## [1.1.0] - 2014-04-16
### Added
- Added `--exclude` option.
- Added `--ignore-vcs-ignored` option.
- Added progress bar.

### Changed.
- Improved coding standards.

## [1.0.0] - 2021-04-14
### Added
- First Release.

[Unreleased]: https://github.com/solvebeam/wp-hooks-documentor/compare/1.5.2...HEAD
[1.5.2]: https://github.com/solvebeam/wp-hooks-documentor/compare/1.5.1...1.5.2
[1.5.1]: https://github.com/solvebeam/wp-hooks-documentor/compare/1.5.0...1.5.1
[1.5.0]: https://github.com/solvebeam/wp-hooks-documentor/compare/1.4.0...1.5.0
[1.4.0]: https://github.com/solvebeam/wp-hooks-documentor/compare/1.3.1...1.4.0
[1.3.1]: https://github.com/solvebeam/wp-hooks-documentor/compare/1.3.0...1.3.1
[1.3.0]: https://github.com/solvebeam/wp-hooks-documentor/compare/1.2.0...1.3.0
[1.2.0]: https://github.com/solvebeam/wp-hooks-documentor/compare/1.1.1...1.2.0
[1.1.1]: https://github.com/solvebeam/wp-hooks-documentor/compare/1.1.0...1.1.1
[1.1.0]: https://github.com/solvebeam/wp-hooks-documentor/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/solvebeam/wp-hooks-documentor/releases/tag/1.0.0
