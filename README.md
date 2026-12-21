# Toggle Concepts — landings

Static site for **concepts.toggle.studio**, deployed on Vercel from this repository.

| URL | File |
|---|---|
| concepts.toggle.studio | `index.html` (main landing) |
| concepts.toggle.studio/agency | `agency/index.html` |
| concepts.toggle.studio/brand | `brand/index.html` |
| concepts.toggle.studio/main | redirects to `/` (see `vercel.json`) |

Shared code: `assets/app.css`, `assets/app.js`. Media: `media/`.

## Where to change things
Everything lives in `assets/app.js`:
- `PAGES` — texts and block order for `main`, `agencies`, `brands`.
- `PLANS`, `CONCEPTS`, `CAMPAIGNS`, `OPT` — plans (campaigns and concepts a month), prices and calculator options.
- Live demo: `assets/tilvo/` — `tilvo-demo.js` (web component `<tilvo-demo>`), `films/` (text layers per concept, hook and CTA), `p/` (video plates per concept and format), `posters/`. Tilvo is an invented brand.
- Onboarding video: `media/video/onboarding.mp4` + `onboarding-poster.jpg` (opens in the pop-up from the “1-minute walkthrough” tile).
- `LOGOS`, `MEDIA_DEF` — client logos, reel and demo videos.
- `FORM_ENDPOINT` — Formspree form that receives requests from all three landings.

Page title, description and link preview for each landing are in that landing's `index.html`.

## Deploy
Vercel project → Settings → Git → connected to this repo. Framework preset: **Other**, no build command, output directory: root.
Every push to `main` updates the live site; other branches get preview links.

## Run locally
`npx serve .` (or any static server) in this folder, then open http://localhost:3000
