# Changelog

All notable changes to ConsentSeal are documented here.

## [2.0.1] - 2026-12-28

### Added
- Monthly billing option for Starter (`$1/mo`, alongside `$9.90/yr` saving 18%) across the API, Framer plugin, storefront, and Marketplace listing assets.
- 12-row, 4-tier visual feature comparison matrix below the pricing cards on `consentseal.xianyuhouse.site` with responsive sticky-column horizontal scrolling on mobile and full light/dark theme support.

## [1.0.0] - 2026-12-27

### Added
- Synchronous `headStart` boot script (`head-boot.min.js`, `1,838 B` gzipped) with immediate Google Consent Mode v2 default initialization (`ad_storage`, `analytics_storage`, `ad_user_data`, `ad_personalization`, `wait_for_update: 500`), Global Privacy Control (GPC) support, prior script/iframe guards, and Framer SPA route guard (`pushState` / `replaceState` / `popstate`).
- Shadow DOM runtime (`consentseal.min.js`, `6,120 B` gzipped) with `0.00 CLS` verified overlays (`card`, `bar`, `modal`), EU symmetric Accept/Reject controls, 26 built-in languages, Zero-CLS embed placeholders (YouTube, Vimeo, Google Maps, Cal.com, HubSpot), optional `< 150 B` zero-PII consent receipt beacon, and zero `Powered by` watermark.
- Official Framer Plugin with 4 tabs (`Style`, `Blocking`, `Verifier`, `Handoff`), 1-click install/uninstall via `framer.setCustomCode`, and Client Handoff Freeze Mode.
- Live Compliance Verifier API (`POST /api/audit`) with strict SSRF protection, Creem license validation proxy, zero-PII receipt storage, UTF-8 BOM formula-safe CSV export, and feedback ticket endpoint.
