# Feature map

The uploaded `readme.txt` changelog and source structure identify the following v2.1.0 capabilities.

## Visitor and lead funnel

- Anonymous calculation tracking begins when a visitor calculates.
- A matching event can be converted into an email lead when the visitor submits an email address.
- The changelog describes HMAC-signed event UUIDs and duplicate-record avoidance.

## Elementor and embedding

- Native Elementor widget registration is conditional on Elementor being available.
- The package includes dedicated widget code and a large style-controls trait.
- Result-section visibility controls are documented for revenue leakage, Sygmate recovery, and revenue comparison sections.
- Shortcode: `[sygmate_revenue_calculator]`, with configurable attributes.

## Admin and CRM workflow

The readme describes an eight-section admin navigation:
Overview, All Visitors, Anonymous Calculations, Email Leads, Revenue Reports, AI Recommendations, Email Notifications, and Settings.

The changelog also describes direct email conversation/reply functionality within an Email Lead report.

## Notifications and reports

- WordPress `wp_mail()`-based notifications, compatible in principle with common SMTP plugins.
- Test email and failed-notification retry workflows are documented.
- Editable templates with placeholders are documented.
- PDF report generation is represented by a dedicated PHP class.

## Location analytics and privacy controls

- Country/region resolution can use server/CDN headers, WooCommerce GeoIP, or cached lookup.
- The readme describes a privacy toggle, data-retention purge, and an Unknown fallback.
- Exact privacy compliance depends on site configuration, hosting, notices/consent, retention choices and applicable law; this plugin feature list alone does not establish compliance.
