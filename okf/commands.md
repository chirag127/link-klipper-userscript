---
type: Reference
description: Checks and user-facing commands for Link Klipper.
tags: [commands, userscript]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

## Syntax check (verified 2026-12-07)

```sh
node --check link-klipper.user.js && echo SYNTAX_OK
```

Healthy output: `SYNTAX_OK`. No test suite or package.json exists.

## In the browser

- Ctrl/Cmd+Shift+K: downloads the CSV. Healthy toast: `Downloaded 42 links → links_example.com_2026-12-07_10-00-00.csv`.
- Menu "extract all → copy URLs to clipboard". Healthy toast: `Copied 42 URLs to clipboard`.
- Menu "extract from selection → copy URLs". Healthy toast: `Copied 5 URLs from selection`.
- Toggles. Healthy toast: `captureImages = false` or `filterSpecial = true`.
- Devtools: `window.__linkKlipper.collect().length` returns a number.

Browser outputs are from the code's toast strings, not run here.
