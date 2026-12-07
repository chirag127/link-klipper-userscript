---
type: Reference
description: Design decisions evident in the Link Klipper code and README.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- No hover-to-pick container mode; selection mode covers the need.
- Special URLs (mailto, tel, javascript, hash) are kept by default to match upstream.
- Background-image capture is off because `getComputedStyle` on every element is expensive.
- `GM_download` is preferred to avoid popup blockers; Blob is the fallback.
- Settings are not persisted; toggles reset on reload (no `GM_setValue` grant).
- No network requests or telemetry.
