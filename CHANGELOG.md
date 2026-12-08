# Changelog

All notable changes to `laravel-pwa` will be documented in this file.

## Unreleased

### Changed
- PHP 8.6 and later are supported (`require.php` `^8.5`).

## v14.0.0 - 2026-12-08

### Breaking
- PHP 8.5 and Laravel 13 are required; PHP 8.2–8.4 and Laravel 11 and 12 are no longer supported.
- The version jumps from v12 to v14 to align with the other codebar-ag packages; there is no v13 release.

### Fixed
- The service worker only caches successful same-origin responses (no error pages, opaque responses or `no-store` responses).
- The manifest uses the tenant's short name and screenshots.
- The PWA cast stores tenant settings as JSON.
- The tenant PWA name no longer gets a leftover `TENANT` suffix.

### Changed
- Allow `guzzlehttp/guzzle` ^8 (^7.8 stays supported).
- Allow `pestphp/pest` ^5 for development.
