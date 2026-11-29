# ReqSeq-web

The product homepage of [ReqSeq](https://github.com/ThomasBirkmaier/ReqSeq), served at https://thomasbirkmaier.github.io/ReqSeq-web/. The documentation stays in the ReqSeq repository and is served at https://thomasbirkmaier.github.io/ReqSeq/.

## Layout

- `index.html`: the page, plain HTML.
- `impressum.html`, `datenschutz.html`: the legal notice and the privacy policy, linked from the footer of this page and of the ReqSeq documentation.
- `assets/site.css`, `assets/site.js`: its style and the three animations (vanilla JavaScript, no dependencies). With `prefers-reduced-motion` or without JavaScript the page shows each animation's end state.
- `assets/img/`: screenshots of the ReqSeq web UI, light and dark, as WebP.
- `assets/fonts/`: IBM Plex Sans and IBM Plex Mono (latin subset), under the SIL Open Font License 1.1 (`OFL-*.txt`).
- `tools/og.html`: the source of the link preview image `assets/img/og.png`.
- `.github/workflows/pages.yml`: publishes the page to GitHub Pages on every push to `main`.

All links inside the site are relative, so it works under the `/ReqSeq-web/` path and on a custom domain alike. Only the canonical and preview addresses in the head of `index.html` name the full URL; change them with the address.

The page loads nothing from other servers and sets no cookies; keep it that way.

## Preview

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and open http://localhost:8000/.

## Content rules

The page states only what ReqSeq can do in its latest release, each statement backed by the ReqSeq README, docs or specification. Commands and outputs are those of a real run. The page names no prices and no license terms; the footer links to the license in the ReqSeq repository.
