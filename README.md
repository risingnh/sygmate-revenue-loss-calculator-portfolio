# Sygmate Revenue Loss Calculator

A WordPress lead-generation and revenue-insight plugin that helps website visitors estimate revenue leakage and gives site owners a workflow for capturing and managing interested leads.

**Current reviewed package:** v2.1.0  
**Platform:** WordPress 6.0+ · PHP 7.4+ · Elementor integration  
**License declared by the plugin:** GPL-2.0-or-later

> This repository is a public portfolio presentation. It intentionally does not include the complete plugin source. The full source is maintained separately in a private repository.

## What it does

- Interactive revenue-loss calculation experience.
- Native Elementor widget, with Content, Style and Advanced control surfaces implemented through a dedicated style-controls trait.
- Shortcode integration: `[sygmate_revenue_calculator]`.
- Anonymous calculation events that can be associated with a later email lead submission.
- Lead capture and a Mini CRM-style email conversation/reply workflow in wp-admin.
- Revenue reports, AI recommendation area, and PDF report generation.
- Email notifications using WordPress `wp_mail()`, including a test-email flow and failed-notification retry support.
- Country/region analytics using available server/CDN headers, WooCommerce GeoIP, or cached lookup paths, with privacy-related settings described by the plugin.
- Admin dashboard with visitor, calculation, lead and revenue-oriented sections.

## Integrations and implementation

The plugin is organized into focused PHP classes for administration, calculator logic, persistence, defaults, Elementor, GeoIP, lead APIs, mail delivery, PDF output, recommendations and shortcode rendering. Front-end and admin behavior are separated into dedicated CSS and JavaScript assets.

See [Architecture](docs/architecture.md), [Feature map](docs/feature-map.md), and [Review notes](docs/review-notes.md).

## Project Preview

### 1. Admin Dashboard
![Sygmate Revenue Intelligence Dashboard](screenshots/dashboard-preview.png)

### 2. Revenue Loss Calculator – Front Side & Back Side
![Sygmate Revenue Loss Calculator Showcase](screenshots/calculator-showcase.png)

## Installation / usage

This portfolio repository does not contain an installable plugin package. For a demonstration or evaluation copy, contact the project owner.

When the plugin package is available, install it through **WordPress Admin → Plugins → Add New → Upload Plugin**, activate it, and configure the plugin settings. Elementor users can add the native Sygmate widget; other page builders can use:

```text
[sygmate_revenue_calculator]
```

## Compatibility declared in the package

- WordPress: 6.0 or later
- PHP: 7.4 or later
- Elementor: optional integration; widget registration is conditional on Elementor being available
- Readme tested-up-to value: WordPress 6.7

These are package declarations, not a claim of independent compatibility testing across every environment.

## License

The uploaded plugin header and readme declare **GPL-2.0-or-later**. This portfolio documentation preserves that declaration. The full source distribution and any third-party dependency notices should be reviewed together when publishing or redistributing the complete plugin.

## Project

Maintainer / author attribution in the uploaded package: **Sygmate**  
GitHub profile: https://github.com/risingnh
