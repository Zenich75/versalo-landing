# Versalo landing page

One-page landing page for Versalo (a fictional product that translates Shopify stores into 30 languages).

- Plain HTML + inline CSS + ~40 lines of vanilla JS, no build step, no external requests (fonts, frameworks) to keep mobile PageSpeed high.
- Signup form validates name (non-empty) and email (format) client-side, shows errors next to each field, and on success shows a message without reloading and runs:
  `window.dataLayer.push({event: "generate_lead", plan: "starter"})`
- SEO: title, meta description, canonical, Open Graph title/description/image (`og.png`, 1200x630).
- Hosted on GitHub Pages.
