# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Spine is a personal book tracker: a static, no-build, client-only Progressive Web App. Search or scan a book,
then track it on one of three shelves (To Read / Reading / Read). Data lives in `localStorage` by default,
with an optional Firebase-backed sync layer (see "Sync & backup" below) — there's still no traditional
backend, account system, or server-side code of our own.

## Project memory

`docs/` is the persistent working memory for this project across sessions — read `docs/README.md` first,
then skim `docs/backlog.md` and `docs/decisions.md` before making changes. Update `docs/changelog.md`,
`docs/backlog.md`, and (if a non-obvious call was made) `docs/decisions.md` when you finish a change.

## PWA update model

This app is installed as a PWA on a phone. `sw.js` uses a **network-first** strategy for the shell
(`app.js`, `index.html`, `manifest.json`, icons): it always tries the network first and only falls back to
the cache when offline. This means **shell changes reach the installed app automatically on the next load —
no version bump or cache-name change is required for correctness.** `CACHE_NAME` in `sw.js` is a fixed
string now, not a counter; only change it if you deliberately want to force-evict old cache entries.

`APP_VERSION` in `app.js` (the on-screen badge, top-right) is purely a manual, optional label for visually
confirming a deploy — bump it only when you want the number to change, not on every commit. Tapping the
badge calls `forceRefresh()`, which does a full unregister + cache wipe + cache-busted reload; use it as a
manual escape hatch if something ever looks stale, but it generally shouldn't be needed given network-first.

## Sync & backup

Settings panel (gear icon in the header) has two independent features — see `docs/architecture.md` for
full detail:
- **Export/Import**: always works, no setup, merges by book id (never deletes on import).
- **Firebase sync**: opt-in, linked by a manually-entered sync code (no login). `FIREBASE_CONFIG` in
  `app.js` points at a real project (`spine-aec50`) and sync has been confirmed working end-to-end.

## Commands

There is no build step, package manager, or test suite. To develop:

- Open `index.html` directly in a browser, or serve the folder with any static file server (a real HTTP
  origin is required for the service worker and camera/`BarcodeDetector` access to work, e.g.
  `npx serve .` or `python -m http.server`).
- Deployment is Cloudflare Workers static assets (`wrangler.jsonc`, no Worker script, no build): the
  repo root is the assets directory, `.assetsignore` keeps `docs/`, `CLAUDE.md`, `README.md` and config
  unpublished — **add any new non-app file there**. `_headers` sets no-cache on the shell. The dashboard's
  Git integration deploys on push to `main`; `npx wrangler dev` serves it locally. Files stay at the
  root so the older GitHub Pages copy keeps working during the move (see README.md).

## Architecture

- `index.html` — single HTML shell containing all CSS (custom properties for the color theme) and a single
  `<div id="app">` mount point. Loads `app.js` as a plain script (no modules/bundler).
- `app.js` — the entire application: state, rendering, and event wiring, structured as a simple
  hand-rolled render loop rather than a framework:
  - A single global `state` object holds the active tab, the in-memory `library` array, search results, and
    UI flags (searching/scanning/detail overlay).
  - `render()` re-generates the full `#app` innerHTML from `state` on every change, then `attachEvents()`
    re-binds DOM listeners (via `data-*` attributes) since the DOM is fully replaced each render — there is
    no diffing.
  - `state.library` is persisted to `localStorage` (`spine.library`) via `loadLibrary()`/`saveLibrary()` and
    is the single source of truth for shelf contents; `shelves()` derives the three shelf arrays from it by
    filtering on `status`.
  - Book lookup (`lookupBooks`) calls the Google Books API directly from the client using an inline API key
    (`GOOGLE_BOOKS_API_KEY`); ISBN-looking queries are searched as `isbn:...`, otherwise as free text.
  - Barcode scanning (`startScanner`/`stopScanner`) uses `navigator.mediaDevices.getUserMedia` plus the
    browser `BarcodeDetector` API where available, falling back to a message telling the user to type the
    ISBN when unsupported.
  - Export/Import and Firebase sync live in the Settings overlay (`renderSettings()`) — see "Sync & backup"
    above and `docs/architecture.md` for the full design.
  - The three shelf tabs render books as an actual bookshelf (`renderShelfItem()`) — face-out covers with a
    horizontal title/author caption, wrapping into rows on a CSS-drawn wood ledge — not a flat list. See
    `docs/architecture.md` → "Bookshelf view".
  - Tapping a book (search result or shelf item) opens a full-screen detail view (`renderDetail()`) with
    the untruncated description and extra Google Books metadata (publisher, categories, rating, etc.) — see
    `docs/architecture.md` → "Book detail view".
  - `shelves()` sorts all three shelves by author surname, then keeps each series together in number
    order (`compareBooks()`), rather than insertion order. Series come from `detectSeries()` (parsed from
    the stored title/subtitle) or a manual `series`/`seriesNumber` set in the detail view. Sorting is
    applied to the derived copy, never to `state.library`. See `docs/architecture.md` → "Shelf ordering".
  - Community ratings show on the shelf caption, search results and the detail view (`ratingOf()` /
    `starGlyphs()`). `backfillRatings()` tops up books Google has no rating for from Open Library, once
    per book, in the background, and `enrichResultsWithRatings()` does the same for search results and
    barcode scans as they come back. Settings → "Ratings" reports what the backfill is doing and why
    it failed, since it is otherwise invisible on a phone. Because no free API carries Goodreads-scale
    ratings, `renderGoodreadsLink()` also puts a small outward-arrow link by the title (and in the
    search card's pill row) that opens a Google search for the book. See `docs/architecture.md` →
    "Ratings".
  - Settings → "My library" picks a library system (`LIBRARY_SYSTEMS`); each book then gets a button
    (`renderLibraryLink()`) that opens that library's catalogue and copies the title + author to paste
    (not the ISBN — libraries stock whichever edition they bought).
    Link-out only — Spine can't query a catalogue (no CORS) and deliberately never handles a library
    card; prefilled search URLs were tried and are refused by the catalogue's bot check. See
    `docs/architecture.md` → "Library catalogue links".
  - Each book can carry an optional ownership mark (`owned`: own / library / buy), set from a "Where is
    it?" row in the detail view and shown as a small colored badge on the shelf cover — a shopping aid,
    independent of `status`. See `docs/architecture.md` → "Ownership marks".
  - Settings → "View reading stats" opens `renderStats()`: books read / pages / top genres / longest book,
    for any single year (one pill per year with finished books) or All Time, computed on demand from
    `state.library` via `computeStats()`. Relies on `finishedAt` (stamped when a book's status becomes
    "read", editable in the detail view) — see `docs/architecture.md` → "Reading stats".
  - The Read shelf groups books under a heading per year finished (`finishYear()`) once they span more
    than one year, so it stays browsable over many years.
- `sw.js` — service worker implementing a network-first strategy for the app shell files listed in
  `SHELL_FILES` (network first, cache as offline fallback only — see "PWA update model" above) and network
  passthrough for everything else (Google Books API calls, fonts).
- `manifest.json` — PWA manifest (icons, theme colors, standalone display) referenced from `index.html`.

Because there's no build step, changes to colors, fields, or behavior are made by editing `app.js` and
`index.html` directly.
