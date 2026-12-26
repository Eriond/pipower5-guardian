# Changelog

## 1.0.1 — 2026-12-26

- Add Marketplace/HACS repository metadata with minimum Home Assistant Core 2026.11.0 (thanks to @basile-done for issue #1).
- Document custom Marketplace installation, update and manual-install migration precautions.
- Retain the manual ZIP installation option and the existing protection logic.
- Marketplace installation and migration await field verification.

## 1.0.0 — 2026-11-20

First public release of the commissioned direct-I²C Home Assistant integration.

- Mandatory graceful host shutdown, power and battery notifications, and 18 entities.
- Shared notification script supports multiple recipients.
- Bounded background polling, I²C timeout handling and shutdown retry protection.
- Correct one-shot listener cleanup during shutdown.
- Local SunFounder integration icon and logo.
- Installation guide, protocol provenance and 35 regression tests.
