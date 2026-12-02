# barokahmadinah.id — revamp

Static site for Barokah Madinah Tours & Travel. No build step: everything lives in `public/`.

- `public/index.html` — homepage
- `public/paket/<slug>/index.html` — one page per departure (itinerary)
- `public/assets/img/` — photos (WebP)

Deploy: Cloudflare Workers static assets (`wrangler.jsonc`). Connect this repo in Cloudflare → Workers & Pages → Create → Import a repository; leave the build command empty and the deploy command `npx wrangler deploy`.

Open items before go-live: logo file, PPIU number, branch offices, WhatsApp number, private-group minimum, original-resolution photos.
