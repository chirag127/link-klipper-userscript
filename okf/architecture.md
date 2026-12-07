---
type: Architecture
description: Structure of the single-file Link Klipper userscript.
tags: [userscript, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `link-klipper.user.js`. Grants: `GM_registerMenuCommand`, `GM_setClipboard`, `GM_download`. Runs on `*://*/*` at `document-end`.

- `SETTINGS`: in-memory flags `captureImages` (true), `captureBgImages` (false), `filterSpecial` (false), `dedupe` (true).
- `collectAllLinks(root)`: anchors `a[href]`, then standalone `img[src]` not inside an anchor, then optional CSS background images. Dedupe key is `url|type`.
- `classify`: types `link`, `image-link`, `image`, `mailto`, `tel`, `javascript`, `anchor`.
- `toCSV`: columns `url,text,title,type,hostname`, RFC 4180 quoting.
- `downloadCSV`: `GM_download` with a data URL first; fallback Blob with BOM and a hidden anchor. File name `links_<host>_<timestamp>.csv`.
- `copyText`: `GM_setClipboard`, then `navigator.clipboard`, then `execCommand('copy')`.
- `toast`: fixed bottom overlay for about 2.8 s.
- Hotkey Ctrl/Cmd+Shift+K on a capture-phase keydown listener, skipped in inputs, textareas and contenteditable.
- `window.__linkKlipper` exposes the actions and settings.

Selection mode collects the whole subtree of the selection's common ancestor; it does not test intersection.
