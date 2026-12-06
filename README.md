# JSONTurbo

A Chrome extension that turns any JSON page into a fast, collapsible tree — instead of a wall of plain text.

**[Website](https://dongyang.tech/jsonturbo/)** · **[Privacy](https://dongyang.tech/jsonturbo/privacy.html)** · **[Terms](https://dongyang.tech/jsonturbo/terms.html)**

![JSONTurbo](docs/hero.png)

## Why

Chrome renders JSON as plain text. That is fine for a 200 KB response and painful for anything bigger — no folding, no search, and no way to grab one nested value without scrolling through thousands of lines.

JSONTurbo replaces that with a real tree view. Only the rows on screen ever touch the DOM, so scrolling, typing and searching stay responsive.

## What it does

- Collapsible tree with closing braces, readable at depth
- Full-text search across the whole document, including branches you never expanded — matches auto-expand and highlight
- Copy any node as JSON, or copy its path like `$.records[0].revenue`
- Copy or download the formatted document with its **original numeric values** (big integers keep their precision)
- One-click type definitions: TypeScript and Java
- Light and dark themes

![Search](docs/search.png)

![Types](docs/types.png)

## Status

The free release handles documents up to **2 MB**.

Planned for Pro — larger files, Swift and Kotlin type generation, and CSV / TSV / YAML export — is still in development and **not on sale yet**.

## Privacy

No server, no analytics, no telemetry. The extension makes **no network requests** — the only thing it stores is your light/dark preference, in `chrome.storage.local`.

The codebase contains no `fetch`, `XMLHttpRequest`, `WebSocket` or `sendBeacon` calls. Open DevTools and watch the Network tab.

## About this repository

This repository hosts the public website for JSONTurbo. The extension itself is closed source while the Pro tier is being built.

## Support

[Open an issue](https://github.com/lidongyang-Ethan/jsonturbo/issues) or email [dongyangdev@163.com](mailto:dongyangdev@163.com).
