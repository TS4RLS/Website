<p align="center">
  <img src="assets/logo.png" width="300" alt="TS4RLS — The Sims 4 Random Loading Screen">
</p>

# TS4RLS Website

**Version 1.9.2** — see [CHANGELOG.md](CHANGELOG.md) for release history.

Source for [ts4rls.stuxie.dev](https://ts4rls.stuxie.dev), the landing site
for [TS4RLS](https://github.com/TS4RLS/Engine) (The Sims 4 Random Loading
Screen). Plain HTML/CSS — served directly from this repo via GitHub Pages,
no build step.

Website: https://ts4rls.stuxie.dev  
Repository: https://github.com/TS4RLS/Website  
License: [GPL-3.0-or-later](LICENSE.md)

## Structure

Plain HTML/CSS/JS, no build step, deployed via GitHub Pages (see `CNAME`):

```
index.html               # landing page — what TS4RLS is, features, how it works, get started
engine.html               # install/usage docs for the Engine (GUI tabs, config, the runner exe)
changelogs.html           # tabbed changelog viewer (Engine / Website)
changelogs.js             # fetches and renders CHANGELOG.md from each repo for changelogs.html
changelog.html            # redirect alias for /changelogs (singular → plural)
releases.html             # TS4RLS Engine releases, fetched live from the GitHub Releases API
releases.js               # fetches and renders TS4RLS/Engine's GitHub releases for releases.html
steam.html                # Steam library artwork landing hub (no sub-pages, so no /steam folder)
404.html                  # custom error page, served automatically by GitHub Pages
favicon.ico               # site-root copy browsers fall back to regardless of <link rel="icon">
style.css                 # shared styles
script.js                 # mobile nav toggle and the light/dark theme toggle
versions.js               # fetches VERSION.md from Engine/Website on load, populates version badges
CNAME                     # custom domain (ts4rls.stuxie.dev) for GitHub Pages

legal/index.html          # "Boring Legal Stuff" hub, linking to legal/*.html
legal/privacy.html
legal/terms.html
legal/cookies.html
legal/imprint.html
legal/disclaimer.html
legal/opt-out.html

guides/index.html         # setup guides hub, linking to guides/*.html
guides/windows.html
guides/macos.html
guides/linux.html
guides/steam.html         # full "add TS4RLS to Steam" artwork guide
guides/install.html       # deploying a copy of this site (see Deploying below)
guides/developer.html     # running this site locally (see Local preview below)

assets/icon.png           # copied from the Engine repo's assets/
assets/logo.png
assets/author.png
assets/favicon.ico
assets/steam.html         # /assets/steam — redirects to the Engine's TS4RLS_Steam_Assets.zip
assets/steam/*.png        # generated Steam library artwork (6 files), copied from the
                          # Engine's src/build/steam_asset_builder.py output
assets/fontawesome/       # Font Awesome Free (vendored, self-hosted — see its own LICENSE.txt)

tests/changelogs.test.js  # node:test unit tests for changelogs.js
tests/releases.test.js    # node:test unit tests for releases.js
tests/versions.test.js    # node:test unit tests for versions.js
.github/workflows/ci.yml  # runs the Node and Python tests, the generated-file checks and html-validate on every push/PR

sitemap/index.html        # /sitemap: every public page in groups, as cards (generated)
sitemap.xml               # sitemaps.org sitemap with absolute URLs (generated)
robots.txt                # the live site's: allow all + Sitemap line (generated)
site.webmanifest          # web app manifest: name, colours, 192/512/maskable icons
apple-touch-icon.png      # 180px home-screen icon on the dark background (generated)
assets/icon-512.png       # source of the icon set; icon-32/192/maskable-512.png are generated

scripts/build-discord-embeds.py # writes the Discord link-preview embed into each page's <head>
scripts/build-sitemap.py  # PAGES list -> sitemap.xml, sitemap/index.html, robots.txt
scripts/build-site.py     # copies only the live site's files into _site for pages.yml; --check in CI
scripts/build-head-icons.py # writes the five icon tags (with ?v=<version>) into every page's <head>
scripts/make-icons.php    # builds favicon.ico, apple-touch-icon.png and the PNG icons from icon-512.png
tests/test_environments.py # live robots/no noindex; local copy: pages, sitemap, icons, noindex
.github/workflows/pages.yml # deploys main to GitHub Pages (only what scripts/build-site.py collects)
.htmlvalidate.json        # html-validate config (allows the Discord embed id)

dev-config.js             # written by dev-server.py at startup — gitignored, never deployed
dev-server.py             # local dev server shared by dev-server.sh/.bat (see Local preview below)
dev-server.sh             # Unix wrapper for dev-server.py
dev-server.bat            # Windows wrapper for dev-server.py

CHANGELOG.md / VERSION.md / CONTRIBUTING.md / LICENSE.md
commit.sh / commit.bat    # commit + tag a release, reading the version from VERSION.md
.gitignore
```

## Local preview

See [/guides/developer](https://ts4rls.stuxie.dev/guides/developer) to run
the site locally: `./dev-server.sh` (or `dev-server.bat`), with `--no-dev-mode`
to fetch content from GitHub like production and `--lan` to open it from a
phone or another device on your network. A local copy is never indexed: it
sends `noindex, nofollow` on every response and its `robots.txt` has no
sitemap.

## Deploying

GitHub Pages deploys `main` (`.github/workflows/pages.yml`), which only
changes through pull requests: work and releases happen on `test`, which goes
to `staging` and then `main` (see
[CONTRIBUTING.md](CONTRIBUTING.md#branches-and-going-live)). `staging` has no
hosted copy of its own. The `CNAME` file points the custom domain at GitHub Pages; don't
remove it unless the domain setup is changing too. See
[/guides/install](https://ts4rls.stuxie.dev/guides/install) for
self-hosting elsewhere.

Only the site itself is published: `scripts/build-site.py` copies the pages, their scripts, styles and
assets, and the root files Pages and browsers ask for (`CNAME`, `robots.txt`, `sitemap.xml`, the icons,
`site.webmanifest`) into `_site`, and the workflow uploads that folder. The commit and dev scripts,
`scripts/`, `tests/`, the Markdown docs and the rest of the tooling stay in the repo. CI runs
`python3 scripts/build-site.py --check`, which fails if a page in the sitemap's list or any file a
page links to is missing from the build, or if a tooling file got in.

## Testing

The parsing/formatting logic in `changelogs.js`, `releases.js`, and
`versions.js` (changelog Markdown parsing, release-notes formatting and
asset labeling/sorting, version-string handling) has unit tests under
`tests/`, using Node's built-in test runner — no extra dependencies
required:

```
node --test
python -m unittest discover -s tests -p "test_*.py"
bash tests/version.sh
```

The Python tests check the icon files and tags, the sitemap (page and XML,
from the one `PAGES` list), and each environment: the committed (live)
`robots.txt` advertises the sitemap with no noindex on any listed page, while
a local copy served by `dev-server.py` answers every page with
`noindex, nofollow` and a `robots.txt` without a sitemap.

CI (`.github/workflows/ci.yml`) runs these tests and validates the
top-level HTML pages with [html-validate](https://html-validate.org/) on
every push and pull request.

## Versioning

This project is past its first stable release and uses [Date Versioning](https://datevers.ing): each release is numbered by its UTC release date as `YY.MM.DD` (for example `26.10.23`), with `-1`, `-2`… for later releases the same day. See [CHANGELOG.md](CHANGELOG.md) for what changed in each release.

## License

See [LICENSE.md](LICENSE.md).

---

*Written & Maintained by <img src="https://global.media.stuxie.dev/icon.png" height="14" alt="StuxieDev" valign="middle"> [StuxieDev](https://stuxie.dev).*

*[A StuxieDev Project](https://projects.stuxie.dev)*
