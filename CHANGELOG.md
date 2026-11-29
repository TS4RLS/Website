# Changelog

All notable changes to this repo are documented here. Versioning follows
[Date Versioning](https://datevers.ing) (`YY.MM.DD`), independent of the
Engine's own version.

Since v26.10.23 this project uses [Date Versioning](https://datevers.ing) (`YY.MM.DD`, the UTC release date, with `-1`, `-2`… for later releases the same day); earlier releases used Semantic Versioning.

## v26.11.29-1

### Added

- **A check that the published site is complete and clean**: `python scripts/build-site.py --check` (run in CI) builds the published folder and fails if a page in the sitemap's `PAGES` list, `404.html`, `CNAME`, `robots.txt`, `sitemap.xml`, or any local file a page links to (`href`/`src`, CSS `url()`, the manifest's icons) is missing from it, or if a script, test, Python or Markdown file got in

### Changed

- The `?v=` stamps on every page's assets follow this release

### Fixed

- **The live site no longer publishes the repo's scripts, tests and tooling**: `.github/workflows/pages.yml` uploaded the whole repo, so `commit.sh`/`.bat`, `dev-server.*`, `scripts/`, `tests/`, `README.md`, `CONTRIBUTING.md` and the other Markdown files were all reachable on ts4rls.stuxie.dev. It now uploads `_site`, which `scripts/build-site.py` fills with only the tracked site files: the top-level pages, scripts and stylesheets, `assets/`, `guides/`, `legal/`, `sitemap/`, and `CNAME`, `favicon.ico`, `apple-touch-icon.png`, `site.webmanifest`, `robots.txt` and `sitemap.xml`
- **The Steam artwork guide's link preview image shows again**: its `og:image` and `twitter:image` still pointed at `/assets/steam/wide_cover.png`, which left this site in v1.9.1; they now use the Engine repo's copy, as the `/steam` page does

## v26.11.29

### Added

- **The full icon set, built by one script**: `scripts/make-icons.php` (PHP GD, run by hand) builds `favicon.ico` (16, 32 and 48px), `apple-touch-icon.png` (180px on the site's dark background), and the 32, 192 and maskable 512px PNGs from `assets/icon-512.png`. The new 32px PNG is the tab icon for browsers that prefer a PNG
- **Every page's `<head>` carries the same five icon tags**, written by `scripts/build-head-icons.py` and stamped with `?v=<version>` so browsers fetch new icons after a release: `favicon.ico`, the 32 and 192px PNGs, the Apple touch icon (with its 180x180 size) and the web manifest. The 404 and redirect pages have them too
- **A local copy is never indexed**: `dev-server.py` sends `X-Robots-Tag: noindex, nofollow` on every response, adds `<meta name="robots">` to every page, and serves its own `robots.txt` that allows crawling but has no Sitemap line. The live site (the committed files) carries no noindex and keeps advertising the sitemap
- **`--lan` for the dev server**: `./dev-server.sh --lan` (or `dev-server.bat --lan`) listens on your local network instead of this machine only, and prints the addresses to open on a phone or another device
- `tests/test_environments.py`: the live `robots.txt` allows everything and has the Sitemap line, no listed page carries noindex, and a local copy answers every listed page, `/sitemap`, `/sitemap.xml` and the icon files with 200 and noindex, its `robots.txt` without a sitemap; plus the icon files' sizes. The Node head-tag test checks the five icon tags at the current version
- `--check` modes for `scripts/build-sitemap.py` and `scripts/build-head-icons.py`, run in CI with `tests/version.sh`
- **Branches**: work and releases happen on `test`, which goes to `staging` and then `main` (live) through pull requests. CONTRIBUTING.md's new "Branches and going live" section explains it, and CI runs on all three

### Changed

- **The sitemap page lists the pages in groups** (The site, Guides, About, Boring Legal Stuff, Finding your way), each card showing its address, with a link back home. `sitemap.xml`, the page and `robots.txt` are all built from the one `PAGES` list in `scripts/build-sitemap.py`, which now includes the sitemap itself; a page with uncommitted changes gets today's `<lastmod>`
- **The web manifest opens the site as an app** (`"display": "standalone"`) when it's added to a home screen
- CI runs the Python tests (`tests/test_sitemap.py`, `tests/test_dev_server.py` and the new ones), which it didn't before
- `commit.sh` and `commit.bat` refuse to run on `main` or `staging`, and print the push and pull-request commands for the test -> staging -> main flow
- The `?v=` stamps on every page's assets follow this release

### Fixed

- **The legal pages no longer show a stray "Sitemap" link** above their text: the footer link had also been added next to each page's "Boring Legal Stuff" back link
- **CI's HTML validation passes again**: it rejected the Discord embed's `discord:component-embed` id, which Discord requires; `.htmlvalidate.json` allows ids with a colon (`valid-id` in relaxed mode)

## v26.10.26

### Security

- The unit-test CI job runs on Node.js 24 instead of the end-of-life Node.js 20, which has no fix for the Brotli decoder vulnerability CVE-2026-111497 (the HTML validation job was already on Node.js 22)

## v26.10.23

### Added

- A Discord component embed (`<script id="discord:component-embed">`) in the `<head>` of every page except the 404 and redirect pages, giving link previews a title, description and link buttons; `scripts/build-discord-embeds.py` regenerates them
- A full favicon set: `favicon.ico`, `apple-touch-icon.png` and `site.webmanifest` (with 192, 512 and maskable icons), linked from every page
- `tests/discord-embed.test.js`, which checks the embeds and favicon tags on every page, and a changelog parser test for Date Version headings
- `tests/version.sh`, which checks that `VERSION.md` is a valid Date Version, a real calendar date not in the future, and the same as the newest entry in this changelog

### Changed

- Switched from Semantic Versioning to [Date Versioning](https://datevers.ing): releases are numbered by their UTC release date as `YY.MM.DD`, with `-1`, `-2`… for later releases the same day. This release follows v1.10.2
- `commit.sh` and `commit.bat` refuse a `VERSION.md` that isn't a valid Date Version or is dated in the future (UTC), and warn when it's dated before today
- Cache-busting `?v=` query strings and the sitemap's last-modified dates follow the new version and date
- `README.md` and `CONTRIBUTING.md` describe Date Versioning and the release steps

## [1.10.2] - 2026-10-01

### Changed

- The footer's copyright year is worked out automatically: the start year alone in the first year, then START–CURRENT

## [1.10.1] - 2026-10-01

### Fixed

- The footer's Created-with icons are optically sized, so the heart no longer looks bigger than the code and coffee icons

## [1.10.0] - 2026-10-01

### Added
- The shared Stux site banner (`assets/site-banner.css`, `assets/site-banner.js`, loaded through `assets/site-banners.js`) replaces the old amber "Development Mode" bar. It shows only while `dev-server.sh`/`.bat` runs (when `dev-config.js` defines `window.TS4RLS_DEV`); `?banner=soon,maintenance,site` previews the other variants locally, production never shows one, and it sits above the sticky header without covering it
- `/sitemap` (an HTML page in the site's layout listing every public page) and `sitemap.xml`, committed as static files and regenerated with `python scripts/build-sitemap.py` (`lastmod` comes from each page's last git commit); `robots.txt` points at it and the footer links to it. `tests/test_sitemap.py` checks them
- Footer: the StuxieDev logo (28px, grey until hovered or focused) next to "A StuxieDev Project", a "Created with love / code / coffee by StuxieDev" line and a copyright line with an icon. The site is on GitHub Pages, so there is no Powered by Stuxedo badge

### Changed
- `dev-config.js` (written by `dev-server.py`) no longer reveals a banner element itself; the banner script reads its dev flag instead

### Removed
- The `#dev-banner` element on every page and its `.env-banner` styles

## [1.9.5] - 2026-09-26

### Changed
- Changelog pages now sort each release's `###` sections into a fixed order at render time — Added, Changed, Fixed, Removed, Security, Deprecated, with unknown types (e.g. "Breaking Changes") last — instead of trusting the markdown's order.
- Changelog badges use the shared type palette: Added `#2ecc71`, Changed `#3ba7ff`, Fixed `#ffa64d`, Removed `#ff4d4d`, Security `#b06bff`, Deprecated `#8a8a94` (darker shades of the same hues on the light theme). Deprecated sections get their own badge instead of the generic one.
- `.gitignore` now ignores Python `__pycache__/` directories.

### Security
- `dev-server.py`'s `/dev-sibling/<repo>/...` route now refuses any path that resolves outside the sibling checkout (`..` segments, absolute paths, symlinks pointing out) and answers it with a plain 404, so the local dev server can't be used to read arbitrary files. Covered by the new `tests/test_dev_server.py`.

## [1.9.4] - 2026-09-23

### Fixed
- GitHub Pages was using the legacy branch-deploy build system, which can silently stop auto-deploying with no error recorded anywhere (discovered on SeasonalOverlaysLibrary — its live site served stale content for over an hour with no visible failure). Switched to GitHub Actions-based Pages deployment (`.github/workflows/pages.yml`), making every deploy an ordinary, observable CI run instead.

## [1.9.3] - 2026-09-15

### Fixed
- Every page's footer credit (`README.md` and all 20 site pages, including `/legal/*`) now uses the hosted `https://global.media.stuxie.dev/icon.png` StuxieDev icon instead of the live GitHub avatar shorthand

## [1.9.2] - 2026-09-14

### Fixed
- **The footer's "Steam Artwork" link pointed at `/assets/steam`**
  (the direct .zip-download redirect) **instead of `/steam`** (the actual
  artwork landing/gallery page) — present on every single page, since the
  footer markup is duplicated per-page rather than templated. The header
  nav's own "Steam Artwork" link was already correct; only the footer
  copy had the wrong target. The three legitimate "Download the artwork
  (.zip)" buttons (on `/steam` and `/guides/steam`) still correctly point
  at `/assets/steam`.

## [1.9.1] - 2026-09-14

### Changed
- **`steam.html` no longer stores its own copy of Steam artwork.**
  `assets/steam/` here was a stale, manually-dropped duplicate that
  nothing kept in sync — removed it entirely; the page's preview images
  now hotlink the Engine repo's raw GitHub URLs directly (the single
  source of truth).
- **The preview gallery only showed 2 of the 6 generated assets**
  (grid capsule and hero, each standing in for a pair). Expanded to one
  card per actual file: both grid capsule orientations, the hero, and
  both logo variants, plus the small library icon.

## [1.9.0] - 2026-09-13

### Added
- **`favicon.ico`** at the site root, written by the Engine's
  `create_project_assets.py` alongside the existing `assets/favicon.ico`
  — browsers request `/favicon.ico` directly as a fallback regardless of
  the `<link rel="icon">` tag in `<head>`.

## [1.8.3] - 2026-09-12

### Changed
- Regenerated `assets/favicon.ico`, `assets/icon.png`, `assets/logo.png`,
  and `assets/steam/*` again from the Engine, which fixed the wordmark's
  vertical alignment/canvas cropping, the icon's tile-pattern margins, and
  a wordmark-crop bug in the Steam-art generator that clipped/overlapped
  text in `assets/steam/logo.png` — see the Engine's v5.2.0 changelog for
  details. `assets/steam/*` is now synced automatically by the Engine's
  build script instead of needing a manual copy.
- Bumped the site-wide cache-busting `?v=` query string from `1.8.0` to
  `1.8.3` on every page, so browsers pick up the regenerated assets above.

## [1.8.2] - 2026-09-12

### Changed
- Regenerated `assets/favicon.ico`, `assets/icon.png`, `assets/logo.png`
  from the Engine's `src/build/create_project_assets.py`, which now writes
  these directly instead of requiring a manual copy — kept in sync with
  the app's current branding.

## [1.8.1] - 2026-09-12

### Fixed
- **Cache-busting `?v=` query strings were stuck at `1.3.0`** on every
  page despite `VERSION.md` being at `1.8.0` — bumped every reference to
  `?v=1.8.0`. Added a note to `CONTRIBUTING.md`'s Versioning section so
  this gets bumped alongside `VERSION.md` on every future release instead
  of going stale again.
- `guides/steam.html` used root-absolute asset paths (`/assets/...`,
  `/style.css`) while every sibling page under `guides/` uses relative
  `../` paths — both worked, but it was an inconsistent convention.
  Normalized to match, and moved its one remaining inline
  `style="font-size:1.5rem;"` into a new `.page-title-sm` class (the last
  inline style anywhere outside `steam.html`'s already-fixed images).

## [1.8.0] - 2026-09-12

### Added
- **`guides/install.html`** and **`guides/developer.html`** — deploying a
  copy of this site (GitHub Pages/custom domain/any static host) and
  running it locally (cloning alongside the Engine, `dev-server.py`, dev
  mode), adapted from TIGHC's `INSTALL.md`/`DEV_GUIDE.md` content but as
  guide pages instead of root-level markdown files, matching this site's
  own `guides/` pattern. Linked from `/guides` and from the README's
  "Local preview"/"Deploying" sections.
- **`404.html`** — a custom error page (GitHub Pages serves it
  automatically for any unmatched path in production); `dev-server.py`
  now serves it locally too on a 404, instead of Python's generic error
  page, so it can actually be previewed.

### Changed
- **`guides.html` → `guides/index.html`, `legal.html` → `legal/index.html`**
  — each hub page now lives alongside its own sub-pages instead of
  beside the folder. `steam.html` stays a flat file (it has no
  sub-pages). All internal links were already root-relative
  (`/guides`, `/legal`, ...) so nothing else needed updating; only the
  moved pages' own relative asset/script paths gained a `../`.

### Fixed
- **`dev-server.py` couldn't resolve any of the site's clean URLs for
  flat pages** (`/engine`, `/steam`, `/changelogs`, `/releases` all
  404'd locally despite working in production) — `SimpleHTTPRequestHandler`
  has no extension-optional resolution of its own. Ported the fix
  already in the sibling TWRAR project's `dev-server.py`:
  `translate_path()` now prefers `<path>.html` when it exists.
- README's `Structure` section was badly stale — it still said the Steam
  guide, changelog viewer, and legal hub were "still planned" when all
  three have existed since earlier this session, and even after that fix
  it was still an abbreviated summary rather than every actual file.
  Rewrote it to exhaustively list the current file set, and added
  `Deploying`/`Testing` sections.

## [1.7.0] - 2026-09-12

### Added
- **CI** (`.github/workflows/ci.yml`), ported from the sibling TIGHC
  project's Website: a `node --test` unit-test job and an
  `html-validate` job over every top-level HTML page.
- **`tests/`**: `changelogs.test.js`, `versions.test.js`, and
  `releases.test.js` — unit tests for the pure logic those scripts
  already exported via `module.exports` but nothing previously
  exercised.

### Fixed
- Two inline `style="..."` attributes on `steam.html`'s preview images
  (`no-inline-style` html-validate failures) — moved into a new
  `.card-preview-img` class in `style.css`.

## [1.6.1] - 2026-09-12

### Fixed
- **`/engine` and `/changelogs` were dead links** — every page's nav and
  footer already linked to them, and `versions.js`/`style.css` already
  had the supporting code, but the pages themselves were never created.
  Added `engine.html` (install/usage guide), `changelogs.html` (live
  changelog viewer for both repos, ported from the sibling TWRAR
  project's pattern), `changelog.html` (singular → plural redirect), and
  `changelogs.js` (fetches and renders each repo's `CHANGELOG.md`).

## [1.6.0] - 2026-09-12

### Added
- **`icon.png`** listed on `/guides/steam`'s asset table (256x256, Steam's
  separate "Icon" custom-artwork slot) — matches the Engine's v5.1.0
  addition of `assets/steam/icon.png`.

### Changed
- Refreshed the local `assets/steam/*.png` preview copies (also adding the
  previously-missing `logo_horizontal.png`) to match the Engine's current
  generated set.

## [1.5.0] - 2026-09-13

### Added
- **`/legal`** (`legal.html`) + `legal/{privacy,terms,cookies,imprint,disclaimer,opt-out}.html`:
  the "Boring Legal Stuff" hub, ported from the TWRAR/Website pattern and
  rewritten for TS4RLS's own content (what the Engine actually does/
  collects, GPL-3.0-or-later, the EA/Maxis disclaimer, etc.) — the
  footer's `/legal` link across every existing page finally resolves to
  something instead of 404ing.
- **`/guides`** (`guides.html`) + `guides/{windows,macos,linux}.html`:
  per-platform setup notes (standalone executable, running from source,
  Mods-folder auto-detection/manual lookup including the Proton-prefix
  path on Linux, and platform-specific troubleshooting), same pattern as
  TWRAR/Website. Distinct from the existing `/guides/steam` page, which
  it cross-links.
- A "Guides" nav link and footer link added to every existing page
  (`index.html`, `releases.html`, `steam.html`, `guides/steam.html`).

### Changed
- Nav label reworded from bare "Steam" to "Steam Artwork" site-wide —
  "Steam" on its own read like a platform-availability claim rather than
  a link to the library artwork.

## [1.4.0] - 2026-09-12

### Added
- **`/steam`** (`steam.html`): a landing page for the Steam library
  artwork — a couple of previews, a download button, and a link to the
  full guide. Fixes every existing `/steam` link across the site (nav,
  footer, the homepage's "Steam artwork included" card) that previously
  404'd.
- **`/guides/steam`** (`guides/steam.html`): the full "add TS4RLS to
  Steam" guide — asset list (file/size/slot), the two setup steps, and
  a link to the community screenshot walkthrough.
- **`/assets/steam`** (`assets/steam.html`): redirects straight to the
  latest `TS4RLS_Steam_Assets.zip` (meta-refresh + JS, with a manual
  link as a fallback) — the single place that URL is hardcoded, so
  `/steam`, `/guides/steam`, and the Releases page button all link here
  instead of each repeating it.
- `script.js`: never actually existed in this repo despite every page's
  `<head>` loading it, so the theme toggle and mobile nav button have
  been silently dead site-wide until now. Restored (mobile nav
  open/close + theme toggle), matching the TIGHC/TWRAR sibling sites.
- A "Download Steam artwork (.zip)" button on the Releases page hero,
  linking to `/assets/steam`.

### Changed
- Footer's "Steam guide" link reworded to "Steam Artwork" and now points
  straight at `/assets/steam` (the zip download) instead of a guide page
  — `/guides/steam` is one click away from `/steam` for anyone who wants
  the how-to instead. The homepage card's copy updated to match.

## [1.3.0] - 2026-09-10

### Added
- **`releases.html`/`releases.js`**: lists every TS4RLS/Engine GitHub
  Release, fetched live from the API — platform-labeled asset download
  buttons (Windows/macOS/Linux, plus the Steam assets zip), release notes
  rendered from each release's body, and a standing notice that the
  text-menu CLI was discontinued in Engine v3.0.0 (older releases still
  show their CLI-era asset names for reference, since they predate the
  naming pattern this page otherwise labels).
- `.hero-warning` and `.profiles-hero` styles in `style.css` (the rest of
  the releases-page CSS — `.release-*`, `.page-title` — was already
  carried over from the TIGHC/TWRAR pattern, just unused until now).

## [1.2.2] - 2026-09-10

### Fixed
- `commit.sh`/`dev-server.sh` were committed without the executable bit
  (git tracked them as `100644` instead of `100755`) — found while fixing
  the identical issue in Engine's `build.sh`, which actually broke a
  release there. Not yet CI-invoked here, but worth the same fix.

## [1.2.1] - 2026-09-10

### Fixed
- **Dev Mode banner showed in production.** `.env-banner { display: flex }`
  overrode the `hidden` attribute's default styling (an author-stylesheet
  rule always beats the user-agent stylesheet at equal specificity), so
  the banner was visible on every page load regardless of whether
  `dev-config.js` had actually revealed it. Added `.env-banner[hidden] {
  display: none; }` (present in TIGHC's Website, missing here). Verified
  with a plain static server (no `dev-server.py` involved): banner now
  stays hidden.
- Synced `assets/logo.png` with Engine's updated brand mark again — bold
  weight, not just matching color, is what actually made the subtitle
  read clearly.

## [1.2.0] - 2026-09-10

### Added
- **`versions.js`**: fetches `VERSION.md` from Engine and this repo (from
  GitHub in production, from the dev-sibling proxy in dev mode) and
  populates every `[data-version]` element — the hero badge and footer
  version line were both stuck on placeholder text (`vX.Y.Z`/a stale
  hardcoded `v1.0.0`) with no script to fill them in.

### Changed
- Footer reorganized: "Written & Maintained by StuxieDev" (→ stuxie.dev)
  is now the last link in the "More" column instead of sitting before
  "Boring Legal Stuff"; "A StuxieDev Project" (→ projects.stuxie.dev) is
  now its own link under the "Unaffiliated with EA/Maxis" note, rather
  than being combined into one link.
- Synced `assets/logo.png` with Engine's updated brand mark again — the
  matching-color subtitle from the previous release was still too faint;
  the real fix was the font weight (light → regular), not just the color.

## [1.1.0] - 2026-09-10

### Added
- **Dev Mode banner**: `dev-server.py`/`.sh`/`.bat` for local preview,
  matching TIGHC's Website — `DEV_MODE` is forced on by default, revealing
  a yellow "Development Mode" banner and proxying `/dev-sibling/engine` to
  a sibling `../Engine` checkout for future scripts to read. Pass
  `--no-dev-mode` to preview production behavior instead.

### Changed
- Upgraded vendored Font Awesome Free from 6.7.2 to **7.3.1** (latest).
- Synced `assets/logo.png` with Engine's updated brand mark (darker,
  more visible subtitle text).

## [1.0.0] - 2026-09-10

### Added
- Initial landing page (`index.html`) for ts4rls.stuxie.dev: hero, feature
  grid, how-it-works steps, get-started section, and footer, matching
  Engine v4.1.0 (GUI + headless only, no CLI/CurseForge, single Steam
  artwork set, `TS4RLS.package` output).
- Vendored Font Awesome Free 6.7.2 (`assets/fontawesome/`) for site icons.
- Brand assets (`icon.png`, `logo.png`, `favicon.ico`, `author.png`,
  `steam/`) copied from the Engine repo.
