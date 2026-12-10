# SYGMATE

### Revenue Loss Calculator

\<p align="center">   \<strong>Build. Automate. Optimize.\</strong>   \<br />   A WordPress-powered revenue intelligence and lead management solution.   \<br />\<br />   \<img src="[https://img.shields.io/badge/WordPress-6.0%2B-21759B?style=for-the-badge&logo=wordpress&logoColor=white](https://img.shields.io/badge/WordPress-6.0%2B-21759B?style=for-the-badge\&logo=wordpress\&logoColor=white)" alt="WordPress" />   \<img src="[https://img.shields.io/badge/PHP-7.4%2B-777BB4?style=for-the-badge&logo=php&logoColor=white](https://img.shields.io/badge/PHP-7.4%2B-777BB4?style=for-the-badge\&logo=php\&logoColor=white)" alt="PHP" />   \<img src="[https://img.shields.io/badge/Elementor-Integrated-92003B?style=for-the-badge&logo=elementor&logoColor=white](https://img.shields.io/badge/Elementor-Integrated-92003B?style=for-the-badge\&logo=elementor\&logoColor=white)" alt="Elementor" />   \<img src="[https://img.shields.io/badge/Version-2.1.0-F04A24?style=for-the-badge](https://img.shields.io/badge/Version-2.1.0-F04A24?style=for-the-badge)" alt="Version" /> \</p>

---

## About the Project

**Sygmate Revenue Loss Calculator** is a custom WordPress plugin designed to help businesses understand potential revenue leakage, capture interested visitors, and manage leads through an integrated admin workflow.

The project combines an interactive front-end calculator with an admin dashboard, analytics, lead management, Elementor integration, email notifications, and PDF reporting.

It is developed as a modular WordPress product with a focus on usability, extensibility, and practical business workflows.

> This is a public portfolio presentation repository. The complete plugin source code is maintained separately in a private repository.

---

## Product Preview

### 01 — Admin Dashboard

Get an overview of visitors, anonymous calculations, email leads, and revenue-oriented activity.

![Sygmate Revenue Intelligence Dashboard](screenshots/dashboard-preview.png)

### 02 — Front-End Calculator

A visitor-facing calculator experience with input and result views.

![Sygmate Revenue Loss Calculator Showcase](screenshots/calculator-showcase.png)

---

## Key Features

| Feature                 | Description                                                     |
| ----------------------- | --------------------------------------------------------------- |
| Revenue Loss Calculator | Interactive calculator for estimating potential revenue leakage |
| Lead Capture            | Capture email leads from interested visitors                    |
| Anonymous Tracking      | Record anonymous calculation activity                           |
| Lead Management         | Manage email leads through the WordPress admin                  |
| Mini CRM Workflow       | Email conversation and reply functionality                      |
| Analytics Dashboard     | Visitor, calculation, lead, and revenue-oriented insights       |
| Elementor Widget        | Native Elementor integration                                    |
| Shortcode Support       | Embed the calculator using a shortcode                          |
| PDF Reports             | Generate PDF reports                                            |
| Email Notifications     | WordPress `wp_mail()` notification workflow                     |
| Notification Retry      | Retry support for failed notifications                          |
| Geo Analytics           | Country and region insights using supported lookup paths        |
| AI Recommendations      | Recommendation area in the admin dashboard                      |

---

## Developer & Technical Highlights

This project demonstrates practical WordPress plugin development and product engineering.

### Backend Development

- Modular PHP architecture
- Custom WordPress plugin structure
- Database-related operations
- REST API and AJAX handlers
- Lead capture and management workflows
- Email notification handling
- PDF report generation

### Frontend Development

- Custom CSS styling
- JavaScript-powered calculator interactions
- Responsive interface components
- Front-end and admin asset separation

### WordPress Ecosystem

- WordPress hooks and plugin lifecycle
- Shortcode integration
- Elementor widget development
- Admin dashboard implementation
- WordPress email functionality

---

## Technology Stack

\<p>   \<img src="[https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white](https://img.shields.io/badge/PHP-777BB4?style=flat-square\&logo=php\&logoColor=white)" alt="PHP" />   \<img src="[https://img.shields.io/badge/WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white](https://img.shields.io/badge/WordPress-21759B?style=flat-square\&logo=wordpress\&logoColor=white)" alt="WordPress" />   \<img src="[https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square\&logo=javascript\&logoColor=black)" alt="JavaScript" />   \<img src="[https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white](https://img.shields.io/badge/CSS3-1572B6?style=flat-square\&logo=css3\&logoColor=white)" alt="CSS3" />   \<img src="[https://img.shields.io/badge/Elementor-92003B?style=flat-square&logo=elementor&logoColor=white](https://img.shields.io/badge/Elementor-92003B?style=flat-square\&logo=elementor\&logoColor=white)" alt="Elementor" />   \<img src="[https://img.shields.io/badge/REST_API-005571?style=flat-square](https://img.shields.io/badge/REST_API-005571?style=flat-square)" alt="REST API" /> \</p>

---

## Architecture Overview

The plugin is organized into focused components to keep responsibilities separated and the codebase maintainable.

| Component         | Responsibility                             |
| ----------------- | ------------------------------------------ |
| Plugin Bootstrap  | Initialization and lifecycle hooks         |
| Admin Module      | Dashboard and management interface         |
| Calculator Module | Calculator rendering and calculation logic |
| Database Module   | Data-related operations                    |
| Elementor Module  | Widget registration and integration        |
| Leads API         | Lead and calculation submission handlers   |
| Mailer Module     | Email notifications and delivery workflow  |
| GeoIP Module      | Country and region resolution              |
| PDF Module        | PDF report generation                      |
| Shortcode Module  | Shortcode registration and rendering       |
| Frontend Assets   | Calculator styling and interactions        |

For more details, see the [Architecture Documentation](docs/architecture.md).

---

## Project Documentation

Explore the technical documentation:

- [Architecture Overview](docs/architecture.md)
- [Feature Map](docs/feature-map.md)
- [Code Review Notes](docs/review-notes.md)
- [License Notice](LICENSE-NOTICE.md)

---

## Installation & Usage

This public portfolio repository does not contain an installable plugin package.

For demonstration or evaluation access, contact the project maintainer.

The plugin provides the following shortcode:

```text
[sygmate_revenue_calculator]
```

Elementor users can use the native Sygmate widget when Elementor is available.

---

## Compatibility

The uploaded plugin package declares:

- WordPress 6.0 or later
- PHP 7.4 or later
- Optional Elementor integration
- Readme tested-up-to value: WordPress 6.7

These are package declarations, not independent compatibility certification across all environments.

---

## Development Review

A PHP syntax check was previously performed across the 15 PHP files in the reviewed v2.1.0 package, and all passed `php -l`.

The review was a source/package inspection, not a complete security audit, penetration test, privacy-law assessment, or end-to-end compatibility certification.

See [Review Notes](docs/review-notes.md) for the review scope and limitations.

---

## License

The plugin package declares **GPL-2.0-or-later**.

See [LICENSE-NOTICE.md](LICENSE-NOTICE.md) for the project license notice.

---

## Developer

**Project:** Sygmate Revenue Loss Calculator
**Maintainer / Author attribution:** Sygmate
**GitHub:** [@risingnh](https://github.com/risingnh)

---

\<p align="center">
&#x20; \<strong>SYGMATE\</strong>
&#x20; \<br />
&#x20; Build. Automate. Optimize.
&#x20; \<br />\<br />
&#x20; \<sub>Designed and developed under the Sygmate name.\</sub>
\</p>
