# Changelog

All notable changes to `laravel-pwa` will be documented in this file.

## Unreleased

### Breaking
- PHP 8.5 and Laravel 13 are required; older versions are no longer supported.

### Changed
- Allow `guzzlehttp/guzzle` ^8 (^7.8 stays supported).

### Removed
- Laravel 11 support: `illuminate/contracts` now requires ^12.0|^13.0 (the CI matrix never covered Laravel 11).
