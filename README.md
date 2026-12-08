# RelayMe site

Static HTML/CSS site. No build step, deploys on any static host (Cloudflare Pages, Netlify, Vercel, Render static).

- Every page carries `noindex, nofollow, noarchive` so the site stays hidden from search until launch. Remove the `<meta name="robots">` tag from each page (and add a sitemap) to go public.
- `start.html` is the self-serve signup form, served from this site (no iframe): a step-by-step wizard (About you, Audience, Messages, Review and connect) with suggestion chips, starter messages written from one sentence, a live preview and autosave on the device. It posts the same fields as before to the RelayMe Client Onboarding workflow in n8n (`/webhook/relayme-onboard-submit`), then sends the client on to connect LinkedIn. The first step also asks a required Yes/No question, "Do you have LinkedIn Sales Navigator?", sent as `sales_navigator` (`yes` / `no`); the workflow ticks the Sales Navigator box on the client's row in the Clients table, which is what allows the Connection Message option. Answering No shows a check box, "I would like to receive a Sales Navigator account for 30% off the monthly rate", sent as `sales_navigator_offer` (`yes` or empty); the workflow emails the owner who asked. Pricing buttons link to `start.html?plan=starter|pro|teams`.
- Logo and icons: `logo.png` (full logo, used in every header), `logo-mark.png` (R mark), `favicon.ico`, `favicon-192.png`, `apple-touch-icon.png`.
- `book.html` embeds the RelayMe Calendly page. `booked.html` is the post-booking thank-you page (set as the Calendly redirect).
- Copy is a draft: no performance claims, no client names. Plan contents are not listed on the pricing page yet.
- Do not put secrets or credentials in this repo.

## Deploying on Railway

New service -> GitHub Repo -> this repo. Leave Root Directory empty; Railway builds the
`Dockerfile` (nginx serving the files as they are). Then Settings -> Networking -> add a
domain. No variables are needed.
