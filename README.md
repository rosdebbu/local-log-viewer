# LogLens

A fast, mobile-first, **zero-dependency** static log viewer. Drag & drop a
`.log` (or any text file) and read it with **search, log-level filtering, and
virtualized scrolling** — so even a multi-hundred-megabyte log stays smooth.
It's a **viewer** — no accounts, no uploads. Everything runs locally in your
browser.

🔗 **Live:** <https://rosdebbu.github.io/local-log-viewer/> · **Repository:** <https://github.com/rosdebbu/local-log-viewer>

![Zero dependencies](https://img.shields.io/badge/dependencies-none-success) ![No build step](https://img.shields.io/badge/build%20step-none-success) ![License](https://img.shields.io/badge/license-MIT-blue)

> Based on the open-source **[Log Viewer](https://log-viewer.us/)** from the
> **[File Viewer](https://file-viewer.us/) family** — Audio, Cert, Data, DOCX,
> EML, ePUB, HTML, Image, Log, Markdown, PDF, PPTX, PUB, Sheets, and Video each
> have their own dedicated viewer. Use the **☰ menu** in the header to jump
> between them.

## Features

- ⚡ **Virtualized scrolling** — only the visible lines are ever in the DOM, so
  huge logs (millions of lines) scroll smoothly instead of freezing the tab.
- 🎚️ **Level filters** — lines are auto-classified (**ERROR / WARN / INFO /
  DEBUG / other**) and color-coded; tap a chip to show or hide that level, with
  a live count per level.
- 🔎 **Instant search** — type to filter to matching lines, with the matches
  **highlighted** in place.
- #️⃣ **Line numbers** kept from the original file, so a match's position is
  always clear.
- ☰ **Family menu** · 🫥 **auto-hiding header** · 🎨 **pick any background color**.
- 🪶 **Static, no build, no runtime dependencies** — just `index.html`,
  `app.js`, and bundled font assets.
- 📊 **Privacy-friendly analytics** — self-hosted, cookieless
  [Plausible](https://plausible.io/); your logs never leave your device.

## Supported file types

`.log` `.txt` `.out` `.err` `.trace` `.syslog` — and pasted text.

## Quick start

Serve the folder with any static HTTP server (required because `index.html`
loads `/app.js`):

```sh
python3 -m http.server 8080   # then open http://localhost:8080
```

## Development & checks

No build step is needed. `package.json` is only for linting and Playwright tests:

```sh
npm run lint
npm test
```

## Deploy to Cloudflare Pages

Connect the repo (**Workers & Pages → Create → Pages → Connect to Git**),
framework preset **None**, build command blank, output directory `/`. The
[`_headers`](_headers) file applies a strict CSP automatically.

## How it works

The markup and styles live in [`index.html`](index.html) and the logic lives in
[`app.js`](app.js) — **no third-party runtime libraries.** The file is split
into lines once; each line is classified by a level regex; a windowed renderer
keeps only the on-screen rows (plus a small overscan) in the DOM and repositions
them on scroll, so memory and layout stay flat regardless of file size. Search
and level filters rebuild the visible index in a single pass. The viewer's CSP
stays strict (`default-src 'none'`, self-hosted assets, plus optional cookieless
Plausible analytics).

**Note:** rows use a fixed line height for virtualization, so extremely long
lines scroll horizontally rather than wrapping. Level detection is heuristic
(common `ERROR/WARN/INFO/DEBUG` tokens); unrecognized lines are grouped as
"other".

## Credits

Maintained and rebranded as **LogLens** by **Debjit Das** (`rosdebbu`).
Originally created as Log Viewer by Michal Ferber (**TechGuyWithABeard**).
No bundled runtime libraries. Analytics by [Plausible](https://plausible.io/).
Headings use [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono)
(bundled subset, SIL OFL-1.1).

## License

[MIT](LICENSE) © 2026 Michal Ferber, aka **TechGuyWithABeard**.
Modifications and LogLens rebranding © 2026 **Debjit Das** (`rosdebbu`).
