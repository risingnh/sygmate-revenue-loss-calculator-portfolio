# Review notes — uploaded v2.1.0 archive

## What was reviewed

- ZIP archive contents and package metadata.
- Plugin bootstrap and selected integration/API classes.
- Shortcode attribute handling.
- GeoIP resolution paths.
- The readme changelog and declared compatibility/license metadata.
- A PHP syntax check was previously run across the 15 PHP files in the archive; all passed `php -l`.

## Findings that can be stated from the package

- Version is declared as 2.1.0.
- Requires WordPress 6.0 and PHP 7.4.
- Readme says tested up to WordPress 6.7.
- License is declared GPLv2 or later / GPL-2.0-or-later.
- Elementor integration registers a native widget conditionally.
- The shortcode is registered as `sygmate_revenue_calculator`.
- The lead API class registers REST routes and authenticated/unauthenticated AJAX handlers for calculation and lead submission, plus an authenticated CRM reply handler.
- Nonce checks, input sanitization and event UUID HMAC signing are present in the inspected API code.

## Scope limitations

This was a source/package review, not a complete security audit, penetration test, privacy-law assessment, accessibility audit, or end-to-end WordPress/Elementor compatibility test. No claims about production readiness, vulnerability-free status, or full WCAG compliance should be made based solely on this review.

Before public release of the full plugin, perform environment-based tests for activation/upgrades/uninstall, database schema and retention, permissions/capabilities, REST/AJAX abuse resistance, email delivery, PDF output, Elementor versions, multilingual behavior, and privacy disclosures.
