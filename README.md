<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-light.png">
    <img src="assets/logo.png" alt="EveryPage" width="112">
  </picture>

  <h1>EveryPage</h1>

  <p><strong>Secure PDF sharing with reader analytics.</strong><br>
  Share a PDF and see exactly who read it - page by page, reader by reader.</p>
</div>

---

## § 01 - What EveryPage is

Upload a PDF, get a shareable link, and receive a page-by-page readership report -
a read-through funnel showing how far each reader got, time spent per page, and
returning-reader signals. A privacy-first [DocSend alternative](https://everypage.co/docsend-alternative)
for proposals, reports, pitch decks, and any PDF where knowing reader behaviour matters.

The privacy claim is architectural, not a policy promise: visitor IP addresses are
never stored - readers get stable pseudonymous identities from a salted one-way hash,
so returning-reader detection works without surveillance. Country is resolved in-flight,
then the address is discarded. First-party measurement only; no third-party tracking scripts.

Four viewer modes (Standard, [Flipbook](https://everypage.co/pdf-flipbook),
[Story](https://everypage.co/pdf-story), [Magazine](https://everypage.co/pdf-magazine)),
[per-viewer watermarking](https://everypage.co/pdf-watermarking),
[custom domains](https://everypage.co/custom-domain),
[self-destructing links](https://everypage.co/self-destructing-links) - and links that
never expire, because expiry is a control, not a default.
[Free to start](https://everypage.co/pricing); flat pricing per account, never per user.

## § 02 - For developers

- **REST API** - upload, configure and delete documents, poll readership events,
  manage webhooks. Docs at [everypage.co/developers](https://everypage.co/developers),
  OpenAPI 3 spec at [everypage.co/openapi.yaml](https://everypage.co/openapi.yaml).
- **Signed webhooks** - HMAC-SHA256-signed HTTPS POSTs on view, download and form
  events, with retries. Available on every plan. Verify in six lines, constant-time -
  see [`webhook-examples`](https://github.com/EveryPageApp/webhook-examples).
- **Official client** - [`everypage-node`](https://github.com/EveryPageApp/everypage-node),
  a zero-dependency TypeScript client for Node 18+.

## § 03 - Integrations

- [WordPress plugin](https://everypage.co/guides/wordpress-pdf-plugin) - tracked PDF links from the editor
- [Zapier](https://everypage.co/guides/zapier-pdf-automation) - trigger automations on reads and captured leads
- [n8n](https://everypage.co/integrations/n8n) - community node with instant webhook triggers and AI-agent tool support ([`n8n-nodes-everypage`](https://github.com/EveryPageApp/n8n-nodes-everypage))
- [Canva](https://everypage.co/guides/canva-pdf-tracking) - publish designs as tracked PDF links
- [Google Workspace](https://everypage.co/guides/google-slides-docs-tracking) - track Slides and Docs as PDF links
- [Browser extension](https://everypage.co/guides/browser-extension) - Chrome and Edge

Hub: [everypage.co/guides/integrations](https://everypage.co/guides/integrations).
Source for these ships to this account as each store listing is re-published.

## § 04 - Links

EveryPage - secure PDF sharing with reader analytics.

[Website](https://everypage.co) · [Developers](https://everypage.co/developers) · [Docs](https://everypage.co/docs) · [Status](https://everypage.co/status) · [Support](mailto:support@everypage.co) · [LinkedIn](https://www.linkedin.com/company/useeverypage/)
