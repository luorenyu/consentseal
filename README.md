# ConsentSeal v2.0.1

Cookie consent for Framer by [XianyuHouse](https://xianyuhouse.site). Set Google Consent Mode v2 defaults before tags run, control when embeds load and check a published page.

[Website](https://consentseal.xianyuhouse.site/) · [Live Verifier](https://consentseal.xianyuhouse.site/verifier.html) · [Report an issue](https://github.com/luorenyu/consentseal/issues) · [Support](mailto:xianyuhouse@gmail.com)

## Production subscriptions

Preview for free on `*.framer.website`, `*.framer.app` and `localhost`. Anyone can run a basic Live Verifier scan without an account. **Every custom production domain requires an active subscription license key.** All plans include unlimited pageviews and subpages.

| Plan | Production domains | Monthly (USD) | Yearly (USD) | Features |
| --- | --- | ---: | ---: | --- |
| Starter | 1 | $1 | $9.90 | Synchronous `headStart` blocking, four Consent Mode v2 signals, one selected language and a small ConsentSeal credit |
| Solo | 1 | $5 | $49 | Removes the credit and adds 26 auto-detected languages and fixed-size embed placeholders |
| Studio | Up to 10 | $15 | $149 | Everything in Solo, full Live Verifier acceptance reports, optional zero-PII GDPR Art. 7(1) consent receipts and CSV export |
| Agency | Up to 25 client domains | $39 | $349 | Everything in Studio, Client Handoff Freeze Pack, white-label reports and priority support |

Yearly billing saves up to 25% (Starter is $1/month or $9.90/year — $0.83/month, saving 18%). Creem is the Merchant of Record. Subscriptions renew at the selected interval. Cancel anytime. To request a [full refund within 14 days of purchase](https://consentseal.xianyuhouse.site/terms.html#refunds), email [xianyuhouse@gmail.com](mailto:xianyuhouse@gmail.com) with your order reference.

While your Agency subscription is active, clients can keep the delivered configuration after Remix without a separate ConsentSeal account, a client credit card or traffic cutoffs. Keep your license key private.

[Compare plans and model 36 months of costs](https://consentseal.xianyuhouse.site/#calculator)

## Runtime and verification

- The synchronous bootstrap (1,838 B gzipped) starts the four Google Consent Mode v2 parameters at `denied` in worldwide strict mode. The plugin also offers a European time-zone setting and Global Privacy Control support.
- The Shadow DOM banner (6,132 B gzipped) supports card, bar and modal layouts. The four tiers measured **0.00 CLS** in the browser test fixture. Check your published page separately.
- Solo, Studio and Agency can reserve space for YouTube, Vimeo, Google Maps, Cal.com and HubSpot embeds. The banner can detect the language from the URL, HTML or browser.
- The verifier inspects published HTML. Confirm dynamic requests in a browser after accepting, rejecting and changing preferences. The scan cannot establish legal compliance.
- Studio and Agency can enable receipts. Receipt records exclude raw IP addresses, email addresses, cookies and user-agent strings. See the [privacy policy](https://consentseal.xianyuhouse.site/privacy.html).

## Support

Report reproducible bugs and feature ideas in [GitHub Issues](https://github.com/luorenyu/consentseal/issues). Keep order references, license keys, unpublished URLs and visitor data out of public issues. For security reports, follow [SECURITY.md](./SECURITY.md).

## License

MIT © 2026 [XianyuHouse](https://xianyuhouse.site). See [LICENSE](./LICENSE).
