# coquinaresearch.com

Source for [coquinaresearch.com](https://coquinaresearch.com), served by Cloudflare Workers static assets.

- `public/` holds the site: `index.html`, `coquina.css`, `404.html`, logos in `assets/`, IBM Plex fonts in `fonts/` (SIL OFL, licence in `fonts/OFL.txt`).
- `wrangler.jsonc` tells Cloudflare to serve `public/` and use `404.html` for missing pages.
- Every push to `main` redeploys the site automatically.
- Deployed by Cloudflare Workers Builds, connected to the `main` branch of this repo.

Brand colours, type and logo rules: see the Coquina Research design system and front-end style guide.
