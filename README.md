# ConsentSeal

Ultra-light, zero-CLS, GDPR & Google Consent Mode v2 (GCM v2) cookie consent runtime and official Framer Plugin by [XianyuHouse](https://xianyuhouse.site).

- **Website & Live Verifier:** https://consentseal.xianyuhouse.site
- **Bug Reports & Feature Requests:** https://github.com/luorenyu/consentseal/issues
- **Support & Security:** xianyuhouse@gmail.com

## Highlights

- **Tiny Zero-Dependency Runtime:**
  - `head-boot.min.js`: `< 1.8 KB` gzipped (`1,838 B`) synchronous `headStart` script.
  - `consentseal.min.js`: `< 6 KB` gzipped (`6,120 B`) Shadow DOM banner, preferences center, and embed placeholders.
- **0.00 CLS Verified:** Fixed-overlay Shadow DOM UI and border-box-matched embed placeholders (YouTube, Vimeo, Google Maps, Cal.com, HubSpot).
- **Google Consent Mode v2 Native:** Synchronously sets `ad_storage`, `analytics_storage`, `ad_user_data`, and `ad_personalization` to `'denied'` with `wait_for_update: 500` before downstream tags execute.
- **True Prior-Script Blocking & SPA Route Guard:** Supports declarative `type="text/plain" data-consentseal="<category>"`, `data-cs-src="..."`, dynamic script/iframe guards, and Framer `history.pushState` / `popstate` transitions.
- **26 Built-In Languages:** Auto-detects URL path prefix (`/de/`, `/fr/`, etc.), `<html lang>`, and `navigator.language` with zero dependency on paid locale add-ons.
- **Global Privacy Control (GPC):** Automatically honors `navigator.globalPrivacyControl === true`.
- **Zero Watermark:** No forced `Powered by` badge on paid production domains or free staging previews.

## Pricing (USD, One-Time Buyout)

| Tier | Scope | Price |
| --- | --- | --- |
| **Sandbox** | `*.framer.website`, `*.framer.app`, `localhost` | **$0 forever** |
| **Solo** | 1 custom production domain | **$29 one-time** |
| **Agency** | Unlimited client domains + Handoff Freeze Mode | **$99 launch** (standard $149) |

## Privacy & Runtime Transparency

- Configuration is statically embedded into Framer `headStart` custom code (Client Handoff Freeze Mode).
- Optional GDPR Art. 7(1) consent receipts send a `< 150 B` zero-PII JSON payload (`id`, `ts`, `cats`, `v`, `r`, `gpc`, `d`) — never IP addresses, cookies, emails, or User-Agent strings.
- The Framer Plugin only contacts `consentseal.xianyuhouse.site` when you click **Run Compliance Audit** or **Validate License**.

## Reporting Issues

- **Bugs / Feature Requests:** Open an issue at https://github.com/luorenyu/consentseal/issues using the provided templates.
- **Security Vulnerabilities:** Email `xianyuhouse@gmail.com` directly. See [SECURITY.md](./SECURITY.md).

## License

MIT © 2026 [XianyuHouse](https://xianyuhouse.site). See [LICENSE](./LICENSE).
