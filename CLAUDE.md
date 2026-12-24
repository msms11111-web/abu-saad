# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"أبو سعد" (Abu Saad) — a personal Arabic dashboard PWA: greeting card, wooden clock with Hijri/Gregorian date and live weather, next-prayer countdown, morning/evening adhkar with counters, a Quran khatma (daily ward) planner, Quran reader with audio and tafsir, live TV links, tasbih counter, and a small settings modal (backup / visitor count). There is no tasks app any more — see "Removed features" below. Static site, no build step, no dependencies, no test framework. The UI language is Arabic and the whole document is RTL (`dir="rtl"`).

It is deployed on GitHub Pages at `https://msms11111-web.github.io/abu-saad/` and the owner uses it as an installed iPhone home-screen app.

## Structure

Nearly everything lives in `index.html` (~2,650 lines), in three blocks:

- **CSS** (lines ~27–575): one `<style>` block, organized by section comments (`/* ADHKAR CARD */`, `/* LIVE TV */`, `/* QURAN */`, …).
- **HTML** (lines ~577–955): one card per feature, marked with comments (`<!-- HERO -->`, `<!-- PRAYER -->`, `<!-- QURAN -->`, …). Each card is a `.card` div with an id (`#hero`, `#time`, `#prayer`, `#adhkar`, `#khatma`, `#quran`, `#live`, `#tasbih`, `#about`, `#social-row`).
- **JS** (lines ~957–2635): a single IIFE in one `<script>` block, organized as `init*()`/`render*()` functions per feature (`initQuran`, `initTasbih`, `initPrayerTimes`, `initAdhkar`, `renderKhatma`, `loadWeather`, `initSettings`). A second tiny `<script>` at the end conditionally loads the GoatCounter visitor counter.

Other files:

- `sw.js` — service worker. `manifest.json` — PWA manifest. `assets/` — icons + Quran cover.
- `CHANGELOG.md` — Arabic, user-facing.
- `.github/workflows/pages.yml` — deploys to GitHub Pages on every push to `main` (GitHub's built-in "pages build and deployment" runs alongside it). If a release does not show up on the live site, check the Actions runs for that commit before touching code; the workflow can be re-run with `workflow_dispatch`.
- `game.html`, `gallery.html`, `tasks.html` — a word game, a photo gallery and the full tasks app, all removed from the dashboard but kept as standalone pages for reuse elsewhere. They are not linked from `index.html`; don't delete them, and don't wire them back in unless the owner asks. `tasks.html` is a verbatim copy of the last dashboard version (v5.7.1) plus a minimal page wrapper; it keeps its data under `abusaad_tasks_app_v1`.

### Adhkar and khatma

`ADHKAR` is one list for both sessions (`t` text, `e` evening variant, `n` repetitions, `only` session, `h` title, `l` lead-in, `q` Quranic with `|` between ayahs). The wording is from Hisn al-Muslim and was checked letter by letter against independent datasets: **never edit or add religious text from memory — verify it against a source.** Quranic verses here use plain imla'i spelling on purpose; Uthmani marks lose letters when the Amiri font has not loaded. Progress lives in `abusaad_adhkar_v1`, keyed by session (`YYYY-MM-DD-m|e`; before 3am belongs to the previous evening).

The khatma counts in Madani mushaf pages. `MUSHAF_DELTAS` holds the 604 page starts as ayah-number differences (classic Madani edition; the newest King Fahd edition differs on about 25 pages). `khToday()` fixes the day's ward once per day from what is left ÷ days left, capped at twice the normal pace. State: `abusaad_khatma_v1`.

### Settings modal and removed features

The footer card (`#social-row`) has a "⚙ الإعدادات" chip that opens `#settings-modal` (same look as the what's-new modal). It holds the site-level tools that used to live inside the tasks app's settings page: **backup** (`exportBackup`/`importBackup` — every `abusaad_*` localStorage key in one JSON file), **visitor count** (GoatCounter's public `counter/TOTAL.json`), and the **"don't count my visits"** toggle (`abusaad_skip_count`). All wired in `initSettings()`.

`arNorm()` (strip diacritics, unify digits/alef/yaa/taa-marbuta) is the shared Arabic text normaliser; the Quran surah search uses it.

The tasks app was removed in v5.8.0 at the owner's request, along with the game (v3.4.0) and the gallery (v3.6.0). The owner has asked to *keep the code* each time, so removals go to a standalone page rather than being deleted. The user's task data was deliberately **not** wiped: it stays in localStorage under `abusaad_tasks_app_v1`, is included in backups, and reappears if the tasks app is ever restored.

## Layout system

The page is a CSS grid with named areas defined **three times** for three breakpoints (desktop 4-col, tablet 2-col ≤820px, mobile 1-col ≤520px) near the top of the CSS (`grid-template-areas`, around lines 43–56). Adding, removing, or reordering a card requires updating all three definitions plus the card's `grid-area`.

Grid items default to `min-width:auto`, so a card whose content has a wide min-content (a horizontally scrolling chip row, a long unbreakable string) will stretch its column past the screen. Give any new card with scrolling rows `min-width:0` (the removed tasks card needed it).

## Versioning — always bump on user-visible changes

Three places must stay in sync on every release (v3.3.2 exists solely because one was forgotten):

1. `APP_VERSION` in `index.html` (search for `var APP_VERSION`).
2. `CACHE = "abusaad-vX.Y.Z"` in `sw.js` — a byte change in `sw.js` is what makes installed PWAs notice the release.
3. A new entry at the **top** of the `RELEASES` array in `index.html` (Arabic text, Arabic-numeral date, tags `new`/`imp`/`fix`) — this feeds the in-app "what's new" modal.

Also add a matching section to `CHANGELOG.md` (Arabic, categories **جديد / تحسين / إصلاح**).

### How an installed app gets the update

An iOS home-screen app resumes from memory instead of reloading, so it would sit on an old version for days. The self-update block at the end of the main script handles this: on every return to the app (`visibilitychange`) and hourly it calls `registration.update()`; when the new service worker takes control (`controllerchange`) the page reloads itself and shows "تم التحديث إلى الإصدار …". It never reloads while the user is typing or is playing Quran audio — it shows a "تحديث الآن" button instead and applies on the next return. The service worker fetches the page with `cache: "no-store"` so the reload is not served from the browser's HTTP cache.

## Conventions

- Commit messages, PR titles/bodies, and changelog entries are written in **Arabic**.
- Work lands on `main` via PRs from `claude/*` branches.
- Digits shown to the user are converted to Arabic-Indic numerals via the `toAr()` helper; `pad()` and `fmt()` (local `YYYY-MM-DD`) are the other shared helpers.
- `localStorage` keys are prefixed `abusaad_` and versioned (e.g. `abusaad_tasbih_v1`); bump the suffix when the stored shape changes. The settings backup exports/imports every `abusaad_*` key, so anything stored under that prefix is included automatically.
- All persistence is `localStorage` only — there is no server and no sync. `abusaad_quran_cache_v1_*` (surah text) is the only large, re-downloadable data.
- Anything that depends on "today" (adhkar morning/evening, prayer times, weather) must survive the app staying open across midnight: hook it into `refreshLiveData()` (runs on return to the app and on day change).
- Fonts: Tajawal (UI), Amiri (Quran text), Aref Ruqaa / Cormorant / Space Mono (display), loaded from Google Fonts — the only external origin the service worker will cache.

## External services (all client-side fetch, no keys)

- Prayer times: `api.aladhan.com` (method 4; device location, falling back to Riyadh).
- Weather in the clock: `api.open-meteo.com` (current temperature and humidity; same location).
- Quran text and tafsir: `api.alquran.cloud`. The `quran-uthmani` text prefixes the basmala to ayah 1 of every surah except 1 and 9; `stripBasmala()` removes it because the reader draws its own.
- Quran audio: `download.quranicaudio.com` / `server7.mp3quran.net` (Saud Al-Shuraim).
- Visitor counter: GoatCounter (`abusaad.goatcounter.com`), not loaded when `abusaad_skip_count` is set.

The device location is rounded to two decimals and cached for 12 hours under `abusaad_geo_v1` (`getCoords()`), shared by prayer times and weather.

The service worker deliberately never caches these APIs; HTML is network-first, static assets are stale-while-revalidate. Every feature must degrade gracefully offline (show the last cached value or a dash, never a fabricated number).

## Developing and verifying

No build, lint, or test commands — open `index.html` directly in a browser. The service worker registers only on `https:` and on `localhost`/`127.0.0.1`, so `file://` testing skips caching (what you want for UI work), while `python3 -m http.server` on localhost lets you exercise the service worker and the self-update flow.

Verify visual changes by screenshotting the affected card with headless Chromium/Playwright at a mobile viewport (~390px wide — the owner uses it on a phone) and, where relevant, checking interactive states (the Quran card's collapsed vs. expanded controls, the settings modal, adhkar next/previous). Measure element bounding boxes when a change is about spacing/alignment rather than eyeballing it, and check that nothing is wider than the viewport.

Sandboxed environments usually cannot reach the external APIs or Google Fonts: mock the APIs with Playwright routes, and serve the Google Fonts CSS and font files from a local copy if the screenshot needs the real typefaces.

After deleting a block of CSS or JS, diff the **selector set** and the **function/id lists** against the previous version: blocks are not always as contiguous as their comments suggest (v5.8.0 nearly lost the live-TV card's styles, which sat inside the tasks CSS block with no marker of their own).
