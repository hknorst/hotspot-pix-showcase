<div align="center">

<img src="assets/banner.svg" alt="Hotspot Pix — Engineering Case 007" width="100%" />

[Portfolio](https://github.com/hknorst) · [Knorst Labs](https://knorstlabs.com)

</div>

## 01 / Overview

A product development initiative that connects paid Wi-Fi access to Brazilian instant payments (Pix), combining a captive portal, payment processing and voucher-based access.

**Status:** Product development; historical evidence and design intent, not a production certification.

## 02 / Problem

Venues need a practical way to offer paid connectivity without manually handling every access request. The project explores a self-service journey with a clear separation between payment confirmation and network authorization.

## 03 / Architecture

<img src="assets/architecture.svg" alt="Conceptual component roles" width="100%" />

Historical prototypes include a Flask application in Docker using Mercado Pago Pix, and a Raspberry Pi appliance using hostapd, dnsmasq, openNDS and Caddy. These are observed development stages, not proof of a single fully integrated production deployment.

## 04 / Engineering decisions

Separate network access from payment processing. Confirm payment using a trusted server-side status before granting access. Treat voucher issuance as an idempotent operation and avoid logging payment secrets. The last two are design requirements, not verified implementation claims.

<img src="assets/workflow.svg" alt="Target workflow" width="100%" />

## 05 / Validation

In July 2025, the Flask prototype included time-based plans, Pix payment, status verification and voucher generation. In January 2026, appliance boot logs showed the access point and captive portal services starting. A dnsmasq reload error was also observed. No end-to-end production payment-to-access test is established by the available evidence.

## 06 / Limitations and next steps

Full captive portal journey, payment reconciliation, duplicate-event handling, expiry enforcement and network isolation require fresh verification. Thermal voucher printing was explored but printer setup was not confirmed. No commercial metrics or security audit are claimed.

Validate the full payment-to-access journey in staging; test repeated payment events, expired vouchers and interrupted connectivity; verify captive portal recovery and isolation; document operational support and privacy controls.

## 07 / Documentation

- [Project background](docs/project-background.md)
- [Architecture](docs/architecture.md)
- [Engineering decisions](docs/engineering-decisions.md)
- [Validation and evidence](docs/validation.md)
- [Known limitations](docs/known-limitations.md)
- [Roadmap](docs/roadmap.md)

---

Public technical showcase only. Proprietary implementation, credentials, personal data and operational configuration are excluded. No license is granted for proprietary code.
