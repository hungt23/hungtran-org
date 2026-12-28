# hungtran.org — Claude Code context

## Stack
- **Hugo** static site generator (v0.152.2+)
- **Theme**: PaperMod (in `themes/PaperMod/`) — used for blog/projects/consulting sub-pages
- **Home page**: Custom React SPA (`layouts/index.html`) — does NOT use PaperMod

## Home page architecture
The home page is a fully standalone React single-page app:

- `layouts/index.html` — complete HTML shell (no Hugo base template)
- `static/js/content.jsx` — all data: projects, blog posts, books, quick facts
- `static/js/components.jsx` — React components (Header, Hero, sections, Footer, hooks)
- `static/js/app.jsx` — App root, TweaksPanel, ReactDOM.createRoot
- `static/css/site.css` — component styles (imports colors_and_type.css)
- `static/css/colors_and_type.css` — design tokens: ocean color palette, typography, spacing

React is loaded via unpkg CDN (UMD build). JSX is compiled in-browser via Babel standalone.
No build step required — `hugo` builds the whole site.

## Design system
Ocean palette: `--midnight` (#0a2540) → `--shore` (#f5f9fb)
Fonts: Fraunces (serif), Inter (sans), JetBrains Mono — loaded via Google Fonts
Accent color is runtime-configurable via the Tweaks panel (amber/coral/kelp/tide)

## Images
All in `static/images/`:
- `profile.jpg` — profile photo
- `ocean_banner.jpeg` — hero banner
- `bathymetric_lines.png` — decorative background (editorial hero mode)
- `logomark.svg` / `logomark_light.svg` — site logo

## Setup and build
PaperMod is a git submodule. On a fresh clone, fetch it first or Hugo fails to find the theme:
```
git submodule update --init --recursive
```
Then:
```
hugo           # dev build
hugo --minify  # production build
hugo server    # local dev server at localhost:1313
```
`public/` and `resources/` are build output and gitignored. There are no tests; check the home page and a PaperMod page in `hugo server` before a commit.

## Rules
- **This repo is public.** Commit nothing private: no personal details or client information that isn't meant for the live site.
- Work on a branch and open a PR; don't push to `main`.
- CDN scripts in `layouts/index.html` are pinned to exact versions with `integrity` (SRI) hashes. If you bump a version, update its hash too.
- Don't edit `themes/PaperMod/`; override PaperMod through `layouts/` and `assets/css/extended/` instead.

## Content to update
- Blog posts and books live in `static/js/content.jsx` (not Hugo markdown)
- Hugo markdown pages (`content/blog/`, `content/projects/`) are separate from the SPA home
- The home page Writing section shows placeholder posts — link to real blog posts when ready
- Resume and CV downloads: put the PDFs in `static/files/` and set `RESUME_FILES` in `static/js/content.jsx`. The button is hidden while a path is `null`
- The flood map loads its layers live from NOAA's public map service (`FLOOD_LAYERS` in `static/js/components.jsx`); there is no data file in this repo. The background map is USGS's public-domain topographic map, which needs no key. If a layer or a source changes, check the text on the project card against it
