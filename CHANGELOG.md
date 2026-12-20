# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

* Require PHP 7.1 or newer. PHP 5.6 and 7.0 are no longer supported.

### Fixed

* Declare `Container::getInstance()`'s optional parameter as nullable (`?Container`), which avoids the "implicitly marking parameter as nullable" deprecation on PHP 8.4 and newer ([COM-1247](https://linear.app/nexcess/issue/COM-1247))

## [Version 0.1.1]

### Fixed

* Improve handling of nested dependencies, respecting the caching policies of `get()` or `make()` (whichever was used to resolve the top-level object). ([#10], [#11], [#12])

## [Version 0.1.0]

Initial release.

[Unreleased]: https://github.com/stellarwp/container/compare/main...develop
[Version 0.1.0]: https://github.com/stellarwp/container/releases/tag/v0.1.0
[Version 0.1.1]: https://github.com/stellarwp/container/releases/tag/v0.1.1
[#10]: https://github.com/stellarwp/container/pull/10
[#11]: https://github.com/stellarwp/container/pull/11
[#12]: https://github.com/stellarwp/container/pull/12
