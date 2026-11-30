# Softhood Random Key Generator

<p align="center">
  <img src="docs/banner.png" alt="API Key Generator — offline demo key strings" width="100%">
</p>

<h3 align="center">A single HTML file that generates demo API key strings for mockups and screenshots.</h3>

<p align="center">
  <img alt="HTML" src="https://img.shields.io/badge/HTML-single%20file-E34F26?logo=html5&logoColor=white">
  <img alt="Bootstrap 5" src="https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white">
  <img alt="No build step" src="https://img.shields.io/badge/build-none-success">
  <img alt="Demo only" src="https://img.shields.io/badge/use-demo%20only-f59e0b">
</p>

> **Demo only.** Keys are generated with `Math.random()`. They are not cryptographically secure and must never be used as real credentials. See [Security](#security).

## What it is

A tiny tool for filling an API settings screen with believable-looking keys when you are building a UI:

- **Public key** — UUID-shaped (`xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx`)
- **Private key** — 40-character alphanumeric string

Both are generated on page load, can be regenerated with a button, and copied with one click (a Bootstrap toast confirms the copy).

## Screenshot

![The generator running locally in Chrome, showing two sample keys and their generate and copy controls](docs/screenshots/generator.webp)

The values shown are generated examples, not credentials.

## Usage

Open `index.html` in any browser. No server, no build step, no network — every asset is vendored locally.

```bash
open index.html          # macOS
# or
python3 -m http.server   # then visit http://localhost:8000
```

## How it works

| Piece | Where |
| --- | --- |
| Markup, styles, logic | `index.html` (inline `<script>`) |
| Icons and Bootstrap | `css/`, `js/`, `icons/` (local copies) |
| Key templates | `index.html` — the public-key pattern and the 62-character alphabet |

The private-key length is a single variable:

```js
var length = 40;
```

Change it if you need a different shape; nothing else depends on it.

## Features

- Generates both keys automatically on load
- One-click copy per field with a toast; the browser must allow clipboard access
- Works fully offline and from `file://`
- No dependencies to install; the page uses vanilla JavaScript and bundled Bootstrap assets

## Security

**Do not ship these values as real API keys.** Both generators use `Math.random()`, and the public key is seeded with the clock:

```js
var r = (d + Math.random() * 16) % 16 | 0;
```

For anything real:

```js
crypto.randomUUID();                       // UUID v4
crypto.getRandomValues(new Uint8Array(32)); // 256-bit secret
```

Also note that keys belong on the server, not in a page a user can read.

## Structure

```text
sh-api-key-generator/
├── index.html      # the whole app
├── css/            # Bootstrap 5 + theme
├── js/             # Bootstrap bundle (jQuery copy is unused)
└── icons/          # Bootstrap Icons font
```

## License

No license is declared.
