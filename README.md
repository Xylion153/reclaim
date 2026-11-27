# Reclaim

Buyback website: get a quote, ship it free, get paid.

## Structure

- `public/index.html` is the whole site (pages are switched with `#how-it-works`, `#what-we-buy`, `#sell`, `#track`, `#faq`).
- `wrangler.jsonc` tells Cloudflare to serve `public/` as a Worker with static assets.

## Deploying

Connected to Cloudflare through Git: every push to `main` deploys automatically.

- **Workers (recommended):** Workers & Pages → Create → Import a repository → pick this repo. Deploy command: `npx wrangler deploy`.
- **Pages (alternative):** Workers & Pages → Create → Pages → Connect to Git. Build command: none. Output directory: `public`.

## Notes

- Product photos load from Unsplash (credits in the footer).
- Prices, contact details and stats are sample content.
- The quote and tracking tools currently save to the visitor's browser only; a D1 database is the planned backend.
