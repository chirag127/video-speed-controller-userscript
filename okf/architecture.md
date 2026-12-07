---
type: Architecture
description: Structure of the single-file Video Speed Controller userscript.
tags: [userscript, architecture, html5-media]
generated: {by: claude-code, at: 2026-12-07}
---
# Architecture

The whole project is one file: `video-speed-controller.user.js`. It is an IIFE that runs at `document-idle` on every page (`@match *://*/*`).

## Parts

- **State.** `STEP = 0.25`, `SEEK = 5`. Keys, overlay flag and last rate come from `GM_getValue` (`k_slower`, `k_faster`, `k_reset`, `k_rewind`, `k_advance`, `overlay`, `rate`).
- **Target selection.** `target()` returns the hovered `<video>`/`<audio>` if still in the DOM. Else the largest playing media by client area. Else the first media element.
- **Rate.** `setRate()` rounds to 0.01, clamps to 0.1 to 16, saves `rate` with `GM_setValue`, and updates the badge.
- **Badge.** `badgeFor()` adds an absolute div to the media parent (sets the parent to `position: relative` if it was static). Click cycles 1, 1.5, 2, 2.5.
- **Keys.** A capture-phase `keydown` listener. It skips Ctrl/Meta/Alt and focused input, textarea, select or contenteditable.
- **Observer.** A `MutationObserver` on `document.documentElement` schedules `apply()` once per animation frame. `apply()` sets the saved rate (when not 1) and draws badges.
- **Menu.** One `GM_registerMenuCommand` toggles the overlay.

## Gotchas

- The menu label is set once at load. It does not change after a toggle until reload.
- No key remap menu exists in code. Keys change only by editing GM storage values directly. [GUESS: via the userscript manager storage editor]
