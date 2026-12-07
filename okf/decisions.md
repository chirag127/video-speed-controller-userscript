---
type: Reference
description: Design decisions evident in the userscript code.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---
# Decisions

- **Replace the Chrome extension.** The `@description` says it replaces the "Video Speed Controller" extension.
- **Capture-phase key handling.** Keys are caught before page handlers, then `preventDefault` and `stopPropagation` run only for handled keys.
- **Debounced observer.** DOM mutation bursts (infinite-scroll feeds) coalesce into one `apply()` per frame to avoid layout thrash. Source: code comment.
- **Optional-chained GM calls.** `GM_getValue?.()` keeps the script running if a grant is missing.
- **No network.** Only GM storage and menu grants are requested.
