# f1xps.com — rebuild

A fully self-contained static site. All data is baked into `index.html`, so there is
no build step and no server code — just upload the files.

## Files
| File | Purpose |
|------|---------|
| `index.html` | The whole site (markup, CSS, JS, and all 2026 data inline) |
| `og.png` | 1200×630 social share image (referenced absolutely as `https://www.f1xps.com/og.png`) |
| `favicon.png` | 180×180 icon / apple-touch-icon |
| `favicon-32.png` | 32×32 browser-tab icon |

## Deploy
Upload all four files to the web root of `f1xps.com` (so they sit at `/index.html`,
`/og.png`, `/favicon.png`, `/favicon-32.png`). Any static host works — Netlify,
Vercel, Cloudflare Pages, GitHub Pages, S3, or a plain web server. No configuration.

The `og:image` meta tag uses the absolute production URL, so link previews only render
once the image is live at `https://www.f1xps.com/og.png`.

## Regenerating
The site data is produced by the scripts in `../poc/`:
- `luck_engine_measured.py` → the 5-factor Bad Luck Index
- `season_model.py` → grid-anchored season expected points
- `market_baseline.py` → the Abu Dhabi market model
- `make_og.py` → the share image and favicons

After re-running those, the embedded JSON in `index.html` can be refreshed from
`../poc/site_data.json` and `../poc/season_blob.json`.
