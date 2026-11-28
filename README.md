# bobse-site

Personal consulting landing page for [bobse.dev](https://bobse.dev), deployed as a static site on Cloudflare Workers.

## Stack

- Plain HTML/CSS — no build step, no dependencies
- Hosted on Cloudflare Workers via [Wrangler](https://developers.cloudflare.com/workers/wrangler/)

## Local development

```bash
npx wrangler dev
```

Then open `http://localhost:8787` in your browser.

## Deploy

```bash
npx wrangler deploy
```

Requires a Cloudflare account and `wrangler login` on first use.
