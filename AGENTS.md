# link-klipper

Single-file userscript that extracts every link and image URL on a page.
It exports them as a CSV download or copies the URLs to the clipboard.
It replaces the "Link Klipper" Chrome extension. GitHub repo:
`chirag127/link-klipper-userscript`, MIT. It is a child repo of the
`userscripts` collection (`scripts/link-klipper/`).

## Files

- `link-klipper.user.js`: the whole userscript (one IIFE, version in `@version`).
- `README.md`: install, hotkey, menu commands, CSV format, differences from upstream.
- `okf/index.md`: knowledge bundle (architecture, commands, decisions).
- `LICENSE`: MIT.

## Commands

There is no package.json, build step, test suite or CI.

Syntax check (the only automated check):

```sh
node --check link-klipper.user.js && echo SYNTAX_OK
```

Healthy output:

```text
SYNTAX_OK
```

The parent collection validates metadata and builds the catalog. Run these
from `repos/own/public/userscripts`: `pnpm run validate`, `pnpm test`,
`pnpm run build`, `pnpm run lint`.

Manual check: install in Tampermonkey, Violentmonkey or ScriptCat, open a
page and press Ctrl/Cmd+Shift+K. Healthy toast:
`Downloaded 42 links → links_example.com_<timestamp>.csv`.

## Constraints

- Keep it a single file with no dependencies, no network requests and no telemetry.
- Keep the grants to `GM_registerMenuCommand`, `GM_setClipboard` and `GM_download`.
- Bump `@version` on every user-visible change; `@updateURL` and
  `@downloadURL` point at `main` on GitHub.
- No floating launchers or unsolicited panels. Actions run only from the
  userscript manager menu or the hotkey. The toast is the only on-page UI.
- Keep existing menu commands, the hotkey, the CSV columns
  (`url,text,title,type,hostname`) and `window.__linkKlipper`.
- Commit and push here first, then update the gitlink in the parent collection.
- Commit identity: `76880977+chirag127@users.noreply.github.com`. The repo
  is public: no private paths, emails or hosts in commits.

## Knowledge

Read `okf/index.md` before changing behavior. Record new decisions and
gotchas there (OKF v0.3, no `log.md`).
