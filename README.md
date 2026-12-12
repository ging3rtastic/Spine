# Spine — a personal book tracker

Scan or search a book, and keep shelves for **To Read**, **Reading**, and **Read**.
No backend, no account, no cost — everything is saved on your device with `localStorage`,
and book lookups use the free Google Books API (no key required).

## Deploy to Cloudflare (free)

Spine is served by Cloudflare Workers as plain static files — no build step, no Worker code.
`wrangler.jsonc` holds the config, `.assetsignore` keeps `docs/` and the repo notes private, and
`_headers` makes sure the service worker and app shell are always revalidated.

**One-time setup (dashboard, auto-deploys on every push to `main`):**

1. Sign in at dash.cloudflare.com → **Workers & Pages** → **Create** → **Import a repository**.
2. Connect GitHub and pick this repo. Production branch: `main`.
3. Leave **Build command** empty. **Deploy command**: `npx wrangler deploy`. Save and deploy.
4. The app is live at `https://spine.<your-subdomain>.workers.dev`. (Optional: add your own domain
   under the Worker's **Settings → Domains & Routes**.)

**Or from a terminal:** `npx wrangler login` then `npx wrangler deploy` in this folder.

**After the first deploy — two one-off settings so everything keeps working on the new address:**

- **Firebase sync:** Firebase console → project `spine-aec50` → **Authentication → Settings →
  Authorized domains** → add `spine.<your-subdomain>.workers.dev` (and any custom domain).
- **Google Books key:** if the key in `app.js` has HTTP-referrer restrictions (Google Cloud console
  → APIs & Services → Credentials), add the new address there too. If search works, it doesn't.

### Moving your books to the new address

Browser storage belongs to one web address, so the Cloudflare copy starts **empty** — your books are
not lost, they're just still at the old address. Bring them over one of two ways:

- **Sync (easiest):** in the old app, Settings → Sync shows your sync code. In the new app, enter that
  code under "Join". Everything comes across and stays in step from then on.
- **Backup file:** old app → Settings → Export; new app → Settings → Import that file.

Then install the new address on your phone (below) and delete the old home-screen icon. GitHub Pages
can keep running alongside until you're happy, then be switched off under the repo's Settings → Pages.

## Install it on your phone

- **iPhone (Safari):** open the URL, tap the Share icon, tap **Add to Home Screen**.
- **Android (Chrome):** open the URL, tap the ⋮ menu, tap **Install app** (or **Add to Home Screen**).

Once installed, it opens full-screen like a normal app, and the barcode scanner will have
proper camera access (this only works over HTTPS, which Cloudflare provides automatically).

## Notes

- **Data lives only on this device.** Since it uses `localStorage`, your library won't sync
  between your phone and laptop unless you visit the same URL and manually re-add books, or
  later swap in a small synced backend.
- **Barcode scanning** requires a browser that supports the `BarcodeDetector` API (Chrome/Edge
  on Android, and recent Safari versions). If it's unsupported, the app tells you and you can
  just type the ISBN or title instead.
- **Costs:** $0. Google Books API is free for this volume of use, and Cloudflare's free plan covers
  static hosting with no request limit for static files.
- **Years:** the Read shelf groups books by the year you finished them, and Reading Stats has a pill
  for every year — nothing resets on 1 January. Fix a book's finish date in its detail view.
- Want changes (colors, adding a "notes" field per book, export/import, etc.)? Just edit `app.js`
  and `index.html` directly — it's plain HTML/CSS/JS, no build step.
