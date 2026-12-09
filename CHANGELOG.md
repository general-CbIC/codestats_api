# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Development dependencies updated: `dialyxir` 1.4.9, `ex_doc` 0.40.5, `makeup` 1.2.3. Requirements in `mix.exs` are unchanged.
- Preferred CLI environments for the `vcr` tasks moved from `def project` to `def cli`: Elixir 1.19+ deprecates `:preferred_cli_env`.
- Elixir bumped to `1.20.5` and OTP to `29.2` in `.tool-versions` (local development and the static analysis CI job).
- CI tests Elixir `1.18` on OTP `25`, the documented minimum, again: the test job runs on `ubuntu-24.04`, because `ubuntu-26.04` has no OTP 25 builds.

## [0.3.0] - 2025-01-23

### Changed

- Elixir bumped to `1.18` at local env and CI.
- `Jason` removed from production dependencies.

### Breaking changes

- Changed minimum required Elixir version to `1.18`.

## [0.2.0] - 2023-11-15

### Changed

- Changed minimum required Elixir version to 1.10
- `CodestatsApi` namespace renamed to `CodestatsAPI`

## [0.1.0] - 2023-11-15

### Added

- Added `CodestatsAPI.get_user_data/1` interface

[unreleased]: https://github.com/general-CbIC/codestats_api/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/general-CbIC/codestats_api/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/general-CbIC/codestats_api/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/general-CbIC/codestats_api/releases/tag/v0.1.0
