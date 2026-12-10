# Architecture overview

The v2.1.0 archive is organized around a bootstrap file, focused PHP classes, a widget implementation, and static assets.

## Main components

| Area | File(s) | Responsibility indicated by implementation |
|---|---|---|
| Bootstrap | `sygmate-revenue-loss-calculator.php` | Plugin metadata, lifecycle hooks, text domain, front-end assets and singleton initialization |
| Admin | `includes/class-sygmate-rlc-admin.php` | Admin dashboard and management UI |
| Calculator | `includes/class-sygmate-rlc-calculator.php` | Calculator rendering and calculation behavior |
| Persistence | `includes/class-sygmate-rlc-database.php` | Database-related operations |
| Defaults | `includes/class-sygmate-rlc-defaults.php` | Default settings and numeric sanitization helpers |
| Elementor | `includes/class-sygmate-rlc-elementor.php` | Conditional Elementor category/widget registration |
| Elementor widget | `includes/widgets/class-sygmate-rlc-elementor-widget.php` | Native widget controls and rendering |
| Elementor style controls | `includes/widgets/trait-sygmate-rlc-style-controls.php` | Dedicated Style/Advanced control definitions |
| GeoIP | `includes/class-sygmate-rlc-geoip.php` | Client IP and country/region resolution paths |
| Lead API | `includes/class-sygmate-rlc-leads-api.php` | REST/AJAX calculation and lead submission handlers |
| Mailer | `includes/class-sygmate-rlc-mailer.php` | Notification and email delivery behavior |
| PDF | `includes/class-sygmate-rlc-pdf.php` | PDF report generation |
| Recommendations | `includes/class-sygmate-rlc-recommendations.php` | Recommendation output |
| Shortcode | `includes/class-sygmate-rlc-shortcode.php` | `[sygmate_revenue_calculator]` registration and attribute handling |
| Front end | `assets/css/sygmate-rlc.css`, `assets/js/sygmate-rlc.js` | Public calculator styling and interactions |
| Admin assets | `assets/css/sygmate-rlc-admin.css`, `assets/js/sygmate-rlc-admin.js` | Admin UI styling and interactions |

## Request and data flow (high level)

1. The bootstrap registers front-end assets and initializes plugin subsystems.
2. The calculator is made available through shortcode rendering or the Elementor widget.
3. The front-end can submit anonymous calculation events through WordPress AJAX/REST handlers.
4. A later email submission can be associated with a prior calculation event using a signed event identifier.
5. Admin-facing screens expose visitor/calculation/lead reporting and email conversation workflows.

This is a structural overview based on the uploaded source; it is not a formal threat model or complete runtime trace.
