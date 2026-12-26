# Glimmers

A lilblog made with AstroPaper.

## Deploying to Cloudflare Workers

This is a static Astro site. Cloudflare Workers Builds should use:

- Build command: `npm run build`
- Deploy command: `npx wrangler deploy`

`wrangler.jsonc` configures Wrangler to serve the generated `dist/` files as static assets. Do not add the Astro Cloudflare adapter; OG images and other routes are generated during the build.
