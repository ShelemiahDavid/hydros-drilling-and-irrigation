# Hydrofos Drilling & Irrigation

Website source for **Hydrofos Drilling & Irrigation Pvt Ltd**, based in Rusape, Zimbabwe.

## Live website

https://hydrofos-drilling.makotoshelemiah.workers.dev

## Files

- `worker.js` — deployed Cloudflare Worker website source.
- `README.md` — project and deployment notes.
- `wrangler.toml` — Wrangler configuration.

## Website routes

- `/` — Home
- `/about` — About
- `/services` — Services
- `/irrigation` — Irrigation
- `/solar` — Solar water systems
- `/projects` — Projects
- `/contact` — Contact

## Run locally

Install Node.js and Wrangler, then run:

```bash
npm install --global wrangler
wrangler dev
```

## Deploy

Authenticate:

```bash
wrangler login
```

Deploy:

```bash
wrangler deploy
```

The production Worker is named `hydrofos-drilling`. Check the Cloudflare account and Worker name before deploying.

## Business details shown in the site

- Phone / WhatsApp: +263 78 877 7385
- Location: 1421 Patel Plot, Rusape, Zimbabwe
- Email shown in the current source: `hydrofosdrilling@gmail.com`

**Email verification:** this email address was not independently verified against an authoritative business source. Confirm it with the business before relying on it. The current contact form uses a `mailto:` action; it does not submit to a server or store enquiries.

## External dependencies

The site loads Google Fonts and images hosted by Unsplash.

This repository is a source backup. It is not currently configured to automatically deploy to Cloudflare on every GitHub push.
